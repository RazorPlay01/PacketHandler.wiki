# Minecraft Networking API Wiki

The **Minecraft Networking API** is a powerful library designed to simplify network communication between Minecraft servers and clients (versions 1.20.5+). It supports cross-platform setups, such as Paper servers with Fabric clients, enabling modders and plugin developers to create custom features like events, data sync, or client-side effects.

## Key Features
- **Custom Packets**: Define packets with unique IDs for specific tasks.
- **Rich Serialization**: Supports primitives, collections, maps, UUIDs, Optionals, and custom objects.
- **Compression**: Optional GZIP compression for efficient data transfer.
- **Error Handling**: Comprehensive exceptions for debugging.
- **Cross-Platform**: Works with Fabric, Paper, or mixed environments.

## Getting Started
To use the API, follow these steps:
1. **Add the Dependency**: Import the API via JitPack (see [Setup](#setup)).
2. **Register Packets**: Define and register custom packets.
3. **Send/Receive Packets**: Use the API to communicate between server and client.

## Wiki Contents
- [Setup](setup.md): Configure your project and add the API.
- [Core Components](core-components.md): Understand `IPacket`, `PacketDataSerializer`, and more.
- [Fabric Integration](fabric-integration.md): Use the API with Fabric clients.
- [Paper Integration](paper-integration.md): Use the API with Paper servers.
- [Examples](examples.md): Practical examples for creating and using packets.
- [Best Practices](best-practices.md): Error handling and troubleshooting.
- [Contributing](contributing.md): How to contribute to the API.