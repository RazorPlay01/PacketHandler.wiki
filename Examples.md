# Examples

This section provides practical examples of using the Minecraft Networking API.

## Creating a Custom Packet
Create a `NotificationPacket` to send a message from the server to the client.

```java
import com.github.razorplay.packet_handler.network.IPacket;
import com.github.razorplay.packet_handler.exceptions.PacketSerializationException;
import com.github.razorplay.packet_handler.network.network_util.PacketDataSerializer;

public class NotificationPacket implements IPacket {
    private String message;

    public NotificationPacket() {}
    public NotificationPacket(String message) { this.message = message; }

    @Override
    public void read(PacketDataSerializer serializer) throws PacketSerializationException {
        this.message = serializer.readString();
    }

    @Override
    public void write(PacketDataSerializer serializer) throws PacketSerializationException {
        serializer.writeString(message);
    }

    @Override
    public String getPacketId() {
        return "NotificationPacket";
    }

    public String getMessage() { return message; }
}
```

## Use Case: Sending a Notification

### Server (Paper)
Register and send the packet:
```java
PacketTCP.registerPackets(NotificationPacket.class);
PacketSender.sendPacketToClient(player, new NotificationPacket("Welcome to the server!"));
```

### Client (Fabric)
Handle the incoming packet:
```java
ClientPlayNetworking.registerGlobalReceiver(FabricCustomPayload.CUSTOM_PAYLOAD_ID, (payload, context) -> {
    if (payload.packet() instanceof NotificationPacket packet) {
        context.client().execute(() -> {
            System.out.println("Notification: " + packet.getMessage());
        });
    }
});
```

## Complex Packet Example
A packet with a list of scores:
```java
public class ScorePacket implements IPacket {
    private Map<String, Integer> scores;

    public ScorePacket() {}
    public ScorePacket(Map<String, Integer> scores) { this.scores = scores; }

    @Override
    public void read(PacketDataSerializer serializer) throws PacketSerializationException {
        this.scores = serializer.readMap(PacketDataSerializer::readString, PacketDataSerializer::readInt);
    }

    @Override
    public void write(PacketDataSerializer serializer) throws PacketSerializationException {
        serializer.writeMap(scores, PacketDataSerializer::writeString, PacketDataSerializer::writeInt);
    }

    @Override
    public String getPacketId() {
        return "ScorePacket";
    }
}
```

## Next Steps
- Review [Best Practices](best-practices.md) for error handling and optimization.
- Explore [Fabric Integration](fabric-integration.md) or [Paper Integration](paper-integration.md) for setup details.