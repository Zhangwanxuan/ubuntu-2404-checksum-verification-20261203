# Official Ubuntu checksum verification

This temporary public repository runs one manual verification of Canonical's signed Ubuntu Server 24.04 LTS amd64 checksums. It downloads only Canonical's public documentation, keyring and signed checksum files; no ISO is downloaded.

The job uses a standard GitHub-hosted ubuntu-24.04 runner, a five-minute timeout and empty workflow permissions. No checkout, third-party actions, secrets, cache or uploaded artifacts are used. Only run number 1, attempt 1 can execute the verification job. The workflow is disabled after its single invocation.

The full signing-key fingerprint is compared with Canonical's official verification documentation before gpgv verifies SHA256SUMS.gpg. The highest 24.04 server amd64 point release in the authenticated checksum file is reported. Local ISO verification is a separate operation.

GitHub policy: https://docs.github.com/en/actions/concepts/billing-and-usage
Canonical procedure: https://ubuntu.com/tutorials/how-to-verify-ubuntu
