# enclave-gateway

> WireGuard VPN gateway for Enclave: the only door into the enclave network, with device approval and strict forwarding.

**Status:** planned. Design is specified; implementation has not started yet.

## What it is

The VPN gateway. It terminates the WireGuard tunnels of approved client devices and forwards traffic only to the terminal server and the update service (admins additionally reach the console). It can run as an Enclave system or sit behind an existing firewall.

enclave-gateway is one component of **[Enclave](https://github.com/enclave-system)**, a high-security operating system ecosystem
in which sensitive data never leaves a sealed network. All Enclave systems are built on
[enclave-base](https://github.com/enclave-system/enclave-base): a hardened Linux kernel, Secure Boot with own keys,
a signed unified kernel image, a dm-verity protected read-only `/usr` and TPM-bound, integrity-protected encrypted state.

## Principles

- Data never leaves the enclave network.
- Everything is encrypted, at rest and in transit.
- No package manager, no login shell, no writable system on production devices.
- Fail closed: any integrity or policy violation powers the system off.
- User interfaces are multilingual (English and German first) and support dark and light mode.

## Branches

- `main`: stable, released state.
- `dev`: integration branch; feature branches merge here first.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

Apache License 2.0, see [LICENSE](LICENSE). Derivative works must keep the [NOTICE](NOTICE) file and credit Enclave as their origin.
