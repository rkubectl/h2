# Kubernetes Unix-socket compatibility

This maintenance branch starts at upstream `v0.4.20`
(`b0e890842ac16d3c76836fd4fcc06421acb15fa7`) and replays the server authority
compatibility patch from `852915ba20501b2a0d39bd54ab4521cde8ee54c9`.
The original `uds-authority-compat` branch remains available.

Kubelet pluginwatcher registration can send a Unix-socket path as HTTP/2
`:authority`. The patch discards invalid authorities with the existing UDS
shapes, allowing the request path to reach the gRPC server. Other malformed
authorities still produce `PROTOCOL_ERROR`; valid authorities remain intact.

`recv_uds_authority` covers empty, absolute, percent-encoded (both cases), and
relative socket paths. It fails against unmodified v0.4.20. The existing
`recv_invalid_authority` test continues to check rejection of other malformed
values.

Run upstream's suites separately:

```sh
cargo fmt --all --check
cargo test -p h2
cargo test -p h2-tests
cargo clippy --lib -- -D warnings
```

Combining both packages in one `cargo test` enables the integration harness's
extra features on the library unit tests. On both pristine v0.4.20 and this
fork, that configuration fails `clear_recv_buffer_caps_capacity_before_overflow`
at the stream-store destructor assertion. The separate upstream CI commands
pass. This branch does not change that unrelated test.

For future updates, create a new branch from the chosen upstream release,
replay the compatibility patch and regression coverage, and validate real
kubelet registration and DRA prepare/unprepare on the consumer's supported
Kubernetes versions before replacing its exact Git revision pin. Keep the
previous branch and revision for reproducibility. Remove the override only
after an upstream h2 or kubelet release resolves pluginwatcher registration.
