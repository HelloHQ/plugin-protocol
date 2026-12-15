# Capital notice extraction

The host calls the plugin's `run` function with an input of
`{"function":"extract","args":{...}}`. The args and result schemas describe
this plugin's payloads inside the existing Tier 1 envelope.

- Pages are selected by the host and have distinct, one-based numbers. The
  host and plugin each enforce a limit of 40 pages and 60,000 UTF-16 code units
  across their texts. Evidence lines are one-based and split on LF, CRLF or CR.
- A supported source returns one notice kind and suggested fields. A field
  with an unresolved reason has no suggestion. A null kind with
  `multiple_obligations`, `unrecognized_notice` or `conflicting_values` on
  `kind` asks the host to start manual review.
- Dates are absolute ISO calendar dates without a time. Amounts are
  non-negative decimal strings. Each suggestion carries its raw source
  text and page and line. The host verifies the source and requires user
  review before any approved record, reminder or payment link.

The shared examples in [`extraction-v1.fixtures.json`](extraction-v1.fixtures.json)
are synthetic. The app and SDK test against copies of this fixture so their
tests work offline and can land in either order.
