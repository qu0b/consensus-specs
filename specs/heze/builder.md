# Heze -- Honest Builder

*Note*: This document is a work-in-progress for researchers and implementers.

<!-- mdformat-toc start --slug=github --no-anchors --maxlevel=6 --minlevel=2 -->

- [Introduction](#introduction)
- [Builder activities](#builder-activities)
  - [Constructing the `SignedExecutionPayloadBid`](#constructing-the-signedexecutionpayloadbid)

<!-- mdformat-toc end -->

## Introduction

This document represents the changes to be made in the code of an "honest
builder" to implement Heze.

## Builder activities

### Constructing the `SignedExecutionPayloadBid`

*Note*: The only change made to `SignedExecutionPayloadBid` is to set
`bid.inclusion_list_bits` based on the builder's inclusion list view, which
comprises all valid and non-equivocating inclusion lists they have observed.

1. If `is_inclusion_list_enforcement_slot(bid.slot)`, set
   `bid.inclusion_list_bits` to
   `get_inclusion_list_bits(get_inclusion_list_store(), state, get_inclusion_list_source_slot(bid.slot), only_timely=False)`.
   Otherwise set `bid.inclusion_list_bits` to all zero.
