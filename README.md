# Bare-Metal Bot

A dependency-minimal Discord bot written in C, implementing HTTP, WebSocket, JSON, and Discord's Gateway from scratch.
The purpose of this project is to explore low level networking and protocol implementation instead of relying on existing high level libraries.

## Progress
- [ ] TCP socket communication
- [ ] TLS integration
- [ ] HTTP/1.1 client
- [ ] JSON parser and serializer
- [ ] WebSocket client
- [ ] Discord Gateway
- [ ] Discord REST API
- [ ] Event and command handling
- [ ] Rate limiting and reconnection
- [ ] Testing and documentation

## Dependencies
OpenSSL for TLS and cryptographic operations. Everything else is implemented using C and native operating system APIs.

## License
Licensed under the [MIT License](LICENSE).
