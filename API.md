Currently, HubMagic only provides a single API, which is a plugin message facility running on the HubMagic channel.

# ConnectHub

`ConnectHub` instructs HubMagic to reconnect this player to the hub, according to the default balancer. It is a player-specific message (will only connect the targeted player).

## Sample code

```java
ByteArrayDataOutput out = ByteStreams.newDataOutput();
out.writeUTF("ConnectHub");
player.sendPluginMessage(MyPlugin.getPlugin(), "HubMagic", out.toByteArray());
```