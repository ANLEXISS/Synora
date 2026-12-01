# Contributing

Keep changes bounded to one architecture or runtime concern. Before opening a
change:

1. read `docs/ARCHITECTURE.md` and `docs/VALIDATION_REPORT.md`;
2. run the smallest deterministic tests covering the change;
3. record missing models or hardware as blocked, never as passed;
4. update contracts and documentation in the same change;
5. exclude credentials, recordings, model weights and runtime state.

The central harness currently depends on absent cognitive bundles. Use the
component checks described in `docs/GETTING_STARTED.md`; do not weaken a test to
make an unavailable qualification appear green.
