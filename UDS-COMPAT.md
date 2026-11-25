# Kubernetes Unix-socket compatibility

This maintenance branch starts at upstream `v0.4.21`
(`d1a9b403a6fc180c47e720274ad8f819d5187716`) and replays the server authority
compatibility patch and tests from `uds-authority-compat-0.4.20`.

Kubelet pluginwatcher registration can send a Unix-socket path as HTTP/2
`:authority`. The patch discards invalid authorities with the existing UDS
shapes, allowing the request path to reach the gRPC server. Other malformed
authorities still produce `PROTOCOL_ERROR`; valid authorities remain intact.

`recv_uds_authority` covers empty, absolute, percent-encoded (both cases), and
relative socket paths. It fails with `PROTOCOL_ERROR` against unmodified
v0.4.21. The existing
`recv_invalid_authority` test continues to check rejection of other malformed
values.

Run upstream's suites separately:

```sh
cargo fmt --all --check
cargo test -p h2
cargo test -p h2-tests
cargo clippy --lib -- -D warnings
```

Separate commands keep the integration harness's extra features from carrying
over into the library unit tests.

For future updates, create a new branch from the chosen upstream release,
replay the compatibility patch and regression coverage, and validate real
kubelet registration and DRA prepare/unprepare on the consumer's supported
Kubernetes versions before adopting the new immutable snapshot tag. Keep the
previous branch and tag for reproducibility. Remove the override only
after an upstream h2 or kubelet release resolves pluginwatcher registration.
