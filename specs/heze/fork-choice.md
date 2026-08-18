# Heze -- Fork Choice

*Note*: This document is a work-in-progress for researchers and implementers.

<!-- mdformat-toc start --slug=github --no-anchors --maxlevel=6 --minlevel=2 -->

- [Introduction](#introduction)
- [Configuration](#configuration)
  - [Time parameters](#time-parameters)
- [Constants](#constants)
- [Protocols](#protocols)
  - [`ExecutionEngine`](#executionengine)
    - [New `is_inclusion_list_satisfied`](#new-is_inclusion_list_satisfied)
    - [Modified `notify_forkchoice_updated`](#modified-notify_forkchoice_updated)
- [Helpers](#helpers)
  - [Modified `PayloadAttributes`](#modified-payloadattributes)
  - [Modified `Store`](#modified-store)
  - [Modified `get_forkchoice_store`](#modified-get_forkchoice_store)
  - [New `record_payload_inclusion_list_satisfaction`](#new-record_payload_inclusion_list_satisfaction)
  - [New `is_payload_inclusion_list_satisfied`](#new-is_payload_inclusion_list_satisfied)
  - [New `payload_inclusion_list_unsatisfied`](#new-payload_inclusion_list_unsatisfied)
  - [Modified `should_extend_payload`](#modified-should_extend_payload)
  - [New `get_inclusion_list_due_ms`](#new-get_inclusion_list_due_ms)
- [Handlers](#handlers)
  - [New `on_inclusion_list`](#new-on_inclusion_list)
  - [Modified `on_block`](#modified-on_block)
  - [Modified `on_payload_attestation_message`](#modified-on_payload_attestation_message)
  - [Modified `on_execution_payload_envelope`](#modified-on_execution_payload_envelope)

<!-- mdformat-toc end -->

## Introduction

This is the modification of the fork choice accompanying the Heze upgrade.

## Configuration

### Time parameters

| Name                     | Value          | Duration                   |
| ------------------------ | -------------- | -------------------------- |
| `INCLUSION_LIST_DUE_BPS` | `Uint64(6667)` | ~67% of `SLOT_DURATION_MS` |

## Constants

| Name                                   | Value                           |
| -------------------------------------- | ------------------------------- |
| `INCLUSION_LIST_UNSATISFIED_THRESHOLD` | `Uint64(PTC_SIZE // 2)` (= 256) |

## Protocols

### `ExecutionEngine`

*Note*: The `is_inclusion_list_satisfied` function is added to the
`ExecutionEngine` protocol to instantiate the inclusion list constraints
validation.

The body of this function is implementation dependent. The Engine API may be
used to implement it with an external execution engine.

*Note*: A disagreement between execution engines on this predicate does **not**
surface as an invalid payload. The payload remains `VALID` and only fork choice
diverges, silently and without an error status. This makes the predicate the
only consensus-critical execution-layer computation in Heze whose divergence is
not self-announcing. It therefore MUST be defined normatively rather than left
to implementer discretion.

The normative definition belongs in
[execution-specs](https://github.com/ethereum/execution-specs) and its transport
in [execution-apis](https://github.com/ethereum/execution-apis); both are
prerequisites for this specification. The requirements below are stated here so
that consensus-layer implementers can see the full surface, and so that the open
questions are tracked in one place.

Let `B` be `execution_payload`, let `S` be the post-state of `B`, and let
`gas_left = B.gas_limit - B.gas_used`. `B` satisfies the inclusion list
constraints if and only if, for **every** transaction `T` in
`inclusion_list_transactions`, at least one of the following holds:

1. `T` appears in `B.transactions`.
2. `T.gas_limit > gas_left`.
3. `T` is not valid when evaluated as the sole transaction of a hypothetical
   block extending `B`, using only the checks enumerated below.

The validity checks in (3) are exhaustive. An execution engine MUST NOT apply
any check not listed, and MUST apply every check listed:

- `T` decodes as a transaction type accepted at the fork of `B`.
- The sender recovers from `T`'s signature.
- `S[sender].nonce == T.nonce`.
- `S[sender]` has no code, or its code is an EIP-7702 delegation designator.
- `S[sender].balance >= T.value + T.gas_limit * T.max_fee_per_gas`, plus
  `T.max_fee_per_blob_gas * blob_gas(T)` for blob transactions.
- `T.max_fee_per_gas >= B.base_fee_per_gas` and, for blob transactions,
  `T.max_fee_per_blob_gas >= blob_base_fee(B)`.
- `intrinsic_gas(T) <= T.gas_limit`.
- For blob transactions, `B.blob_gas_used + blob_gas(T) <= max_blob_gas(B)`.

The following are deliberately pinned because they are the points at which
independent implementations are most likely to diverge:

- `gas_left` accounts for execution gas only. Blob gas is tracked separately and
  MUST NOT be netted against `gas_left`.
- The EIP-7702 authorization list of `T` MUST NOT be applied when evaluating
  `T`'s validity. Authorizations take effect during execution, and `T` is never
  executed here.
- A sender whose nonce in `S` has advanced past `T.nonce` renders `T` invalid.
  This is what makes deferred enforcement sound: a transaction included in an
  earlier block of the enforcement period is excused automatically, with no
  cross-block bookkeeping.
- `S` is the post-state of `B` including withdrawals and all system contract
  updates for the slot.

The following are **open questions** that this document does not yet resolve and
that must be settled before the predicate is stable:

- Whether a `T` whose sender is a delegated EOA with a pending authorization in
  `B` is treated as valid.
- Whether `intrinsic_gas` is evaluated under the calldata cost schedule active
  at `B` or at the slot of the inclusion list.
- Behaviour when `inclusion_list_transactions` contains two transactions from
  the same sender with consecutive nonces, only the first of which fits in
  `gas_left`.

Non-normative reference algorithm, `O(n)` in the number of inclusion list
transactions:

```py
def reference_inclusion_list_satisfied(payload, il_transactions) -> bool:
    S = post_state(payload)
    gas_left = payload.gas_limit - payload.gas_used
    included = {tx_hash(t) for t in payload.transactions}
    for T in il_transactions:
        if tx_hash(T) in included:
            continue
        if T.gas_limit > gas_left:
            continue
        if not is_appendable(T, S, payload):
            continue
        return False
    return True
```

#### New `is_inclusion_list_satisfied`

```python
def is_inclusion_list_satisfied(
    self: ExecutionEngine,
    execution_payload: ExecutionPayload,
    inclusion_list_transactions: Sequence[Transaction],
) -> bool:
    """
    Return ``True`` if and only if ``execution_payload`` satisfies the inclusion
    list constraints with respect to ``inclusion_list_transactions``.
    """
```

#### Modified `notify_forkchoice_updated`

*Note*: The only change made is to the `PayloadAttributes` container through the
addition of `inclusion_list_transactions`. Otherwise,
`notify_forkchoice_updated` inherits all prior functionality.

*Note*: If the `inclusion_list_transactions` field of `payload_attributes` is
not empty, the payload build process MUST produce an execution payload that
satisfies the inclusion list constraints with respect to
`inclusion_list_transactions`.

```python
def notify_forkchoice_updated(
    self: ExecutionEngine,
    head_block_hash: Hash32,
    safe_block_hash: Hash32,
    finalized_block_hash: Hash32,
    payload_attributes: Optional[PayloadAttributes],
) -> Optional[PayloadId]: ...
```

## Helpers

### Modified `PayloadAttributes`

`PayloadAttributes` is extended with the `inclusion_list_transactions` field.

```python
@dataclass
class PayloadAttributes:
    timestamp: Uint64
    prev_randao: Bytes32
    suggested_fee_recipient: ExecutionAddress
    withdrawals: Sequence[Withdrawal]
    parent_beacon_block_root: Root
    slot_number: Uint64
    target_gas_limit: Uint64
    # [New in Heze:EIP7805]
    inclusion_list_transactions: Sequence[Transaction]
```

### Modified `Store`

*Note*: `Store` is modified to track whether the execution payloads satisfy the
inclusion list constraints.

```python
@dataclass
class Store:
    time: Uint64
    genesis_time: Uint64
    justified_checkpoint: Checkpoint
    finalized_checkpoint: Checkpoint
    unrealized_justified_checkpoint: Checkpoint
    unrealized_finalized_checkpoint: Checkpoint
    proposer_boost_root: Root
    equivocating_indices: Set[ValidatorIndex]
    blocks: Dict[Root, BeaconBlock]
    block_states: Dict[Root, BeaconState]
    block_timeliness: Dict[Root, list[Boolean]]
    checkpoint_states: Dict[Checkpoint, BeaconState]
    latest_messages: Dict[ValidatorIndex, LatestMessage]
    unrealized_justifications: Dict[Root, Checkpoint]
    payloads: Dict[Root, ExecutionPayloadEnvelope]
    payload_timeliness_vote: Dict[Root, list[Optional[Boolean]]]
    payload_data_availability_vote: Dict[Root, list[Optional[Boolean]]]
    # [New in Heze:EIP7805]
    payload_inclusion_list_satisfaction: Dict[Root, Boolean]
    # [New in Heze:EIP7805]
    payload_inclusion_list_unsatisfied_vote: Dict[Root, list[Optional[Boolean]]]
```

### Modified `get_forkchoice_store`

```python
def get_forkchoice_store(anchor_state: BeaconState, anchor_block: BeaconBlock) -> Store:
    assert anchor_block.state_root == hash_tree_root(anchor_state)
    anchor_root = hash_tree_root(anchor_block)
    anchor_epoch = get_current_epoch(anchor_state)
    justified_checkpoint = Checkpoint(epoch=anchor_epoch, root=anchor_root)
    finalized_checkpoint = Checkpoint(epoch=anchor_epoch, root=anchor_root)
    proposer_boost_root = Root()
    return Store(
        time=Uint64(anchor_state.genesis_time + SLOT_DURATION_MS * anchor_state.slot // 1000),
        genesis_time=anchor_state.genesis_time,
        justified_checkpoint=justified_checkpoint,
        finalized_checkpoint=finalized_checkpoint,
        unrealized_justified_checkpoint=justified_checkpoint,
        unrealized_finalized_checkpoint=finalized_checkpoint,
        proposer_boost_root=proposer_boost_root,
        equivocating_indices=set(),
        blocks={anchor_root: copy(anchor_block)},
        block_states={anchor_root: copy(anchor_state)},
        block_timeliness={anchor_root: [True, True]},
        checkpoint_states={justified_checkpoint: copy(anchor_state)},
        latest_messages={},
        unrealized_justifications={anchor_root: justified_checkpoint},
        payloads={},
        payload_timeliness_vote={},
        payload_data_availability_vote={},
        # [New in Heze:EIP7805]
        payload_inclusion_list_satisfaction={},
        # [New in Heze:EIP7805]
        payload_inclusion_list_unsatisfied_vote={},
    )
```

### New `record_payload_inclusion_list_satisfaction`

*Note*: Payloads declared `VALID` by an execution engine and recorded as
satisfying the inclusion list constraints SHOULD NOT be marked as unsatisfied
even if their associated `InclusionList`s have subsequently been pruned.

*Note*: A `NOT_VALIDATED` payload is optimistically recorded as satisfying the
inclusion list constraints. When the `NOT_VALIDATED` payload transitions to
`VALID`, whether the payload satisfies the inclusion list constraints MUST be
recorded according to the
[Optimistic sync](./optimistic-sync.md#new-how-to-track-inclusion-list-satisfaction)
specification.

*Note*: Whether a payload satisfies the inclusion list constraints MUST NOT
affect payload validation. A valid payload that fails to satisfy those
constraints remains valid, but fork choice does not extend it.

*Note*: This is the node's **local** determination. It is what a PTC member
signs over in `PayloadAttestationData.inclusion_list_unsatisfied`. Fork choice
does not consult it directly; see `payload_inclusion_list_unsatisfied`.

*Note*: A payload whose slot is not an enforcement slot is unconstrained and is
recorded as satisfying the constraints.

```python
def record_payload_inclusion_list_satisfaction(
    store: Store,
    state: BeaconState,
    root: Root,
    payload: ExecutionPayload,
    execution_engine: ExecutionEngine,
) -> None:
    # [New in Heze:EIP7805]
    # Payloads outside an enforcement slot are unconstrained
    if not is_inclusion_list_enforcement_slot(state.slot):
        store.payload_inclusion_list_satisfaction[root] = True
        return

    inclusion_list_transactions = get_inclusion_list_transactions(
        get_inclusion_list_store(),
        state,
        get_inclusion_list_source_slot(state.slot),
        only_timely=True,
    )
    is_inclusion_list_satisfied = execution_engine.is_inclusion_list_satisfied(
        payload, inclusion_list_transactions
    )
    store.payload_inclusion_list_satisfaction[root] = is_inclusion_list_satisfied
```

### New `is_payload_inclusion_list_satisfied`

*Note*: This is the node's local determination, used by PTC members when
constructing `PayloadAttestationData`. Fork choice consults
`payload_inclusion_list_unsatisfied` instead.

```python
def is_payload_inclusion_list_satisfied(store: Store, root: Root) -> bool:
    """
    Return whether the execution payload for the beacon block with root ``root``
    satisfied the inclusion list constraints, and was locally determined to be available.
    """
    # The beacon block root must be known
    assert root in store.payload_inclusion_list_satisfaction

    # If the payload is not locally available, the payload
    # is not considered to satisfy the inclusion list constraints
    if not is_payload_verified(store, root):
        return False

    return store.payload_inclusion_list_satisfaction[root]
```

### New `payload_inclusion_list_unsatisfied`

*Note*: Inclusion list satisfaction is a subjective judgement: it depends on
which inclusion lists a node received before the view freeze deadline, and on an
execution-layer predicate evaluated against a hypothetical extension of the
payload. Every other subjective judgement in Gloas fork choice -- payload
timeliness and blob data availability -- is aggregated across the PTC and
thresholded. This function does the same for inclusion list satisfaction, so
that a boundary-timing disagreement or a single client's differing evaluation of
`is_inclusion_list_satisfied` produces a minority vote rather than a fork choice
split.

*Note*: Fork choice declines to extend a payload only when a threshold of the
PTC affirmatively reports the constraints unsatisfied. It does **not** require a
positive quorum to extend. This is fail-open with respect to PTC participation:
suppressing PTC votes lets an unsatisfying payload be extended. That is the
deliberate trade. Requiring a positive quorum would make every inclusion list
enforcement slot fail closed on low PTC participation, converting a
censorship-resistance mechanism into a liveness dependency -- which is the
failure mode this change exists to remove. Suppressing a PTC majority already
defeats payload timeliness and data availability, so vote *suppression* is not a
new capability.

*Note*: Vote *fabrication*, however, **is** a new capability and must be stated
plainly. The inclusion list veto is an unconditional early return: unlike the
timeliness and data availability votes, which only clear the first disjunct of
`should_extend_payload` and are rescued by the proposer boost fallbacks, a
successful accusation withholds the payload outright. That unconditionality is
inherited from the mechanism as originally specified and is deliberate -- it is
what makes the enforcement fork-choice enforced rather than advisory, and
folding it into the first disjunct would let a censoring builder colluding with
the next proposer bypass the mechanism entirely. But moving the judgement from a
node-local computation to a signed vote means a colluding subset of the PTC can
now reach for that veto, which it previously could not.

*Note*: **The value of `INCLUSION_LIST_UNSATISFIED_THRESHOLD` is an open
question, and no value is good at both of the things it controls.** Raising it
hardens the mechanism against a fabricated veto. Lowering it hardens the
mechanism against censorship when honest members disagree. The same parameter
governs both, and they pull in opposite directions.

The second effect is the more dangerous one, and it is specific to aggregation.
This document's premise is that honest members *do* diverge -- on which
inclusion lists arrived before the freeze deadline, and on the counterfactual
`is_inclusion_list_satisfied` predicate. Members that never received the payload
envelope vote `False` per the honest validator guide, which counts toward
exoneration rather than abstention. So under genuine censorship with material
honest divergence, accusations can fall below the threshold, and then **every**
node extends the censoring payload unanimously. In that regime aggregation is
strictly weaker than the node-local rule it replaces, under which the divergent
honest minority at least withheld locally. Aggregation trades a guaranteed
partial enforcement for an all-or-nothing one; that is the real cost of this
change and it must not be papered over.

The value is therefore set to `PTC_SIZE // 2`, matching
`PAYLOAD_TIMELY_THRESHOLD` and `DATA_AVAILABILITY_TIMELY_THRESHOLD`, on the
grounds that parity with the votes this mechanism is modelled on is the only
defensible default absent measurements. An earlier revision of this document
used a supermajority and justified it by asserting that under genuine censorship
every honest member accuses. That argument is circular -- it assumes away the
divergence that motivates aggregation in the first place -- and is withdrawn.

Note also that the enforcement-slot gate below is inert at the shipped default
`INCLUSION_LIST_PERIOD_SLOTS = 1`, where every slot past genesis is an
enforcement slot. It bounds the veto only for `k > 1`.

One candidate resolution, not adopted here: give the vote a third state by
adding an explicit "judged" bit, so that members which could not form a
judgement abstain rather than counting toward exoneration, and threshold
accusations against the number of judging members. This removes the dilution
effect, but makes the denominator adversary-influenceable, which may simply move
the problem. It needs analysis before it is worth specifying.

```python
def payload_inclusion_list_unsatisfied(store: Store, root: Root) -> bool:
    """
    Return whether a threshold of the PTC affirmatively reported that the
    execution payload for the beacon block with root ``root`` failed the
    inclusion list constraints.
    """
    # The beacon block root must be known
    assert root in store.payload_inclusion_list_unsatisfied_vote

    # A payload outside an enforcement slot is unconstrained and cannot be vetoed
    if not is_inclusion_list_enforcement_slot(store.blocks[root].slot):
        return False

    # If the payload is not locally available, it cannot be extended
    if not is_payload_verified(store, root):
        return True

    votes = store.payload_inclusion_list_unsatisfied_vote[root]
    return sum(bool(vote) for vote in votes) > INCLUSION_LIST_UNSATISFIED_THRESHOLD
```

### Modified `should_extend_payload`

*Note*: `should_extend_payload` is modified to not extend a payload that the PTC
reports as failing the inclusion list constraints.

```python
def should_extend_payload(store: Store, root: Root) -> bool:
    assert store.blocks[root].slot + 1 == get_current_slot(store)
    if not is_payload_verified(store, root):
        return False
    # [New in Heze:EIP7805]
    if payload_inclusion_list_unsatisfied(store, root):
        return False
    proposer_root = store.proposer_boost_root
    payload_is_timely = payload_timeliness(store, root, timely=True)
    payload_data_is_available = payload_data_availability(store, root, available=True)
    return (
        (payload_is_timely and payload_data_is_available)
        or proposer_root == Root()
        or store.blocks[proposer_root].parent_root != root
        or is_parent_node_full(store, store.blocks[proposer_root])
    )
```

### New `get_inclusion_list_due_ms`

```python
def get_inclusion_list_due_ms() -> Uint64:
    return get_slot_component_duration_ms(INCLUSION_LIST_DUE_BPS)
```

## Handlers

### New `on_inclusion_list`

*Note*: A new handler `on_inclusion_list` is called whenever an inclusion list
is received. Any call to this handler that triggers an unhandled exception
(e.g., a failed assert or an out-of-range list access) is considered invalid and
MUST NOT modify `store`.

```python
def on_inclusion_list(store: Store, signed_inclusion_list: SignedInclusionList) -> None:
    """
    Run ``on_inclusion_list`` upon receiving a new inclusion list.
    """
    inclusion_list = signed_inclusion_list.message
    current_slot = get_current_slot(store)

    # The transactions must not exceed the maximum size
    transactions_size = sum(len(transaction) for transaction in inclusion_list.transactions)
    assert transactions_size <= MAX_TRANSACTIONS_BYTES_PER_INCLUSION_LIST

    # The slot must be within the retention window
    assert inclusion_list.slot <= current_slot
    assert inclusion_list.slot + get_inclusion_list_retention_slots() >= current_slot

    # The dependent block must be known
    assert inclusion_list.dependent_root in store.block_states

    # Verify the validator is in the inclusion list committee
    dependent_state = copy(store.block_states[inclusion_list.dependent_root])
    if dependent_state.slot < inclusion_list.slot:
        process_slots(dependent_state, inclusion_list.slot)
    committee = get_inclusion_list_committee(dependent_state, inclusion_list.slot)
    assert inclusion_list.validator_index in committee

    # Verify the signature
    assert is_valid_inclusion_list_signature(dependent_state, signed_inclusion_list)

    # The inclusion list is timely if it arrives in its slot before the deadline
    seconds_since_genesis = store.time - store.genesis_time
    time_into_slot_ms = seconds_to_milliseconds(seconds_since_genesis) % SLOT_DURATION_MS
    is_current_slot = inclusion_list.slot == current_slot
    is_timely = is_current_slot and time_into_slot_ms < get_inclusion_list_due_ms()

    # Process the inclusion list
    process_inclusion_list(
        get_inclusion_list_store(),
        signed_inclusion_list,
        hash_tree_root(committee),
        is_timely,
    )
```

### Modified `on_block`

*Note*: `on_block` is modified only to initialise the PTC vote array for
inclusion list satisfaction alongside the existing PTC vote arrays.

```python
def on_block(store: Store, signed_block: SignedBeaconBlock) -> None:
    """
    Run ``on_block`` upon receiving a new block.
    """
    block = signed_block.message
    block_root = hash_tree_root(block)

    # Return early if the block is already known
    if block_root in store.blocks:
        return

    # Parent block must be known
    assert block.parent_root in store.block_states

    # If this block builds on the parent's full payload, that payload must
    # have been verified by on_execution_payload_envelope
    if is_parent_node_full(store, block):
        assert is_payload_verified(store, block.parent_root)

    # Blocks cannot be in the future. If they are, their consideration must be delayed until they are in the past.
    current_slot = get_current_slot(store)
    assert current_slot >= block.slot

    # Check that block is later than the finalized epoch slot (optimization to reduce calls to get_ancestor)
    finalized_slot = compute_start_slot_at_epoch(store.finalized_checkpoint.epoch)
    assert block.slot > finalized_slot
    # Check block is a descendant of the finalized block at the checkpoint finalized slot
    finalized_checkpoint_block = get_checkpoint_block(
        store,
        block.parent_root,
        store.finalized_checkpoint.epoch,
    )
    assert store.finalized_checkpoint.root == finalized_checkpoint_block

    # Make a copy of the state to avoid mutability issues
    state = copy(store.block_states[block.parent_root])

    # Check the block is valid and compute the post-state
    state_transition(state, signed_block, validate_result=True)

    # Compute head before applying the block
    head = get_head(store)
    # Add new block to the store
    store.blocks[block_root] = block
    # Add new state for this block to the store
    store.block_states[block_root] = state
    # Add a new PTC voting for this block to the store
    store.payload_timeliness_vote[block_root] = [None] * PTC_SIZE
    store.payload_data_availability_vote[block_root] = [None] * PTC_SIZE
    # [New in Heze:EIP7805]
    store.payload_inclusion_list_unsatisfied_vote[block_root] = [None] * PTC_SIZE

    # Notify the store about the payload_attestations in the block
    notify_ptc_messages(store, state, block.body.payload_attestations)

    record_block_timeliness(store, block_root)
    update_proposer_boost_root(store, head.root, block_root)

    # Update checkpoints in store if necessary
    update_checkpoints(store, state.current_justified_checkpoint, state.finalized_checkpoint)

    # Eagerly compute unrealized justification and finality.
    compute_pulled_up_tip(store, block_root)
```

### Modified `on_payload_attestation_message`

*Note*: `on_payload_attestation_message` is modified only to record the PTC's
vote on inclusion list satisfaction alongside its existing votes.

```python
def on_payload_attestation_message(
    store: Store, ptc_message: PayloadAttestationMessage, is_from_block: bool = False
) -> None:
    """
    Run ``on_payload_attestation_message`` upon receiving a new payload attestation message
    from either within a block or directly on the wire.
    """
    data = ptc_message.data

    # PTC attestation must be for a known block. If block is unknown, delay consideration until the block is found
    assert data.beacon_block_root in store.block_states
    state = store.block_states[data.beacon_block_root]

    # PTC votes can only change the vote for their assigned beacon block, return early otherwise
    if data.slot != state.slot:
        return

    # Get all positions of the attester in the PTC
    ptc_indices = []
    ptc = get_ptc(state, data.slot)
    for ptc_index, validator_index in enumerate(ptc):
        if validator_index == ptc_message.validator_index:
            ptc_indices.append(ptc_index)

    # Check that the attester is from the PTC
    assert len(ptc_indices) > 0

    # Verify the signature and check that its for the current slot if it is coming from the wire
    if not is_from_block:
        # Check that the attestation is for the current slot
        assert data.slot == get_current_slot(store)
        # Verify the signature
        assert is_valid_indexed_payload_attestation(
            state,
            IndexedPayloadAttestation(
                attesting_indices=[ptc_message.validator_index],
                data=data,
                signature=ptc_message.signature,
            ),
        )

    # Update the votes for the block
    payload_timeliness_vote = store.payload_timeliness_vote[data.beacon_block_root]
    payload_data_availability_vote = store.payload_data_availability_vote[data.beacon_block_root]
    # [New in Heze:EIP7805]
    inclusion_list_vote = store.payload_inclusion_list_unsatisfied_vote[data.beacon_block_root]
    for ptc_index in ptc_indices:
        payload_timeliness_vote[ptc_index] = data.payload_present
        payload_data_availability_vote[ptc_index] = data.blob_data_available
        # [New in Heze:EIP7805]
        inclusion_list_vote[ptc_index] = data.inclusion_list_unsatisfied
```

### Modified `on_execution_payload_envelope`

```python
def on_execution_payload_envelope(
    store: Store, signed_envelope: SignedExecutionPayloadEnvelope
) -> None:
    """
    Run ``on_execution_payload_envelope`` upon receiving a new execution payload envelope.
    """
    envelope = signed_envelope.message
    # The corresponding beacon block root needs to be known
    assert envelope.beacon_block_root in store.block_states

    # Check if blob data is available
    # If not, this payload MAY be queued and subsequently considered when blob data becomes available
    assert is_data_available(envelope.beacon_block_root)

    state = store.block_states[envelope.beacon_block_root]

    # Verify the execution payload envelope
    verify_execution_payload_envelope(state, signed_envelope, EXECUTION_ENGINE)

    # [New in Heze:EIP7805]
    # Check if this payload satisfies the inclusion list constraints
    # If not, add this payload to the store as inclusion list constraints unsatisfied
    record_payload_inclusion_list_satisfaction(
        store, state, envelope.beacon_block_root, envelope.payload, EXECUTION_ENGINE
    )

    # Add execution payload envelope to the store
    store.payloads[envelope.beacon_block_root] = envelope
```
