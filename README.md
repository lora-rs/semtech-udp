# Semtech UDP

Release 0.12.2 is maintained in the [LoRa Rust fork](https://github.com/lora-rs/semtech-udp)
of [helium/semtech-udp](https://github.com/helium/semtech-udp). It fixes dependency
resolution on fresh builds and handles closed server event channels during shutdown.
Servers can use `UdpRuntime::new_with_disconnect_timeout(addr, duration)` to
customize the gateway keepalive timeout. `UdpRuntime::new` still uses 60 seconds.

Semtech UDP provides serialization and deserialization of packets complying 
with the Semtech GWMP over UDP protocol.

The `server` feature provides a Tokio-based runtime which handles the UDP and
Semtech GWMP UDP protocol details, such as ACKs and keeping track of client
addresses. It exposes an async API for receiving all messages for the client
and an asynchronous send function which returns only when the transmit ack
(tx_ack) is received

The `client` feature provides a Tokio-based runtime which handles the UDP and
Semtech UDP protocol details, such as periodically sending PULL_DATA frames.
Client is responsible for ACKing downlinks.

## Usage

Please see the examples for usage. This library is used in [gateway-rs](https://github.com/helium/gateway-rs)
and [gwmp-mux](https://github.com/helium/gwmp-mux).
