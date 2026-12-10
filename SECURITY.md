# Security policy

## Reporting a vulnerability

Please **do not** open a public issue for a security problem. Report it privately through GitHub's *Report a vulnerability* button on this repository's **Security** tab (private vulnerability reporting), or email <info@seelantech.com>. Include what you found, how to reproduce it and the impact you expect. You can expect an acknowledgement within a few days and a fix or a decision within a reasonable time after that.

## Supported versions

Only the latest release receives security fixes.

## Scope

This library is a **testing tool**: it starts throwaway emulators for tests, on a machine and a Docker daemon you trust.

- The image it builds installs AWS's RPM only after checking its GPG signature against a pinned key fingerprint. An image you name yourself is used as it is.
- With a local Docker daemon the emulator's port is published on `127.0.0.1` only. With a remote daemon it is published as Docker does by default, so protect that host's network.
- Each start has new credentials and a new certificate. `getTrustManagers()` and `getTrustStore()` trust that certificate only.
- `withAuthDisabled()` makes the emulator accept any credentials, by design.
- `withConsole` sends the run's credentials and certificate to the console, and accepts only a console on this machine.

In scope: anything that bypasses these protections, that exposes an emulator or its credentials beyond what is described here, or that is a flaw in how the library builds the image or talks to Docker or the console.

The AWS Emulator is a separate AWS project; report problems with it to AWS (see its repository). Report problems with [Emulator Console](https://github.com/Seelan-Tech/emulator-console) in its own repository.
