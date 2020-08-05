# Player Join Event
### <div><a align="left" href="https://github.com/The-HyperZone/Beacon/wiki/Setup">Previous (Setup)</a> <a align="right" href="">Next (N/A)</a></div>

The PlayerJoinEvent is a listening event that activates when a Player join's the server. <br>
To register an event, instantiate the event class, and register it through BeaconEventManager like so: <br>
<pre><code>PlayerJoinedEvent playerJoinedEvent = new PlayerJoinedEvent();
BeaconEventManager.registerListener(playerJoinedEvent);</code></pre>
<br>
In this code example, PlayerJoinedEvent implements BeaconEventListener and uses @BeaconEventHandler annotation to feed code into the Event. To say a message on Player join, consider the following example: 
<pre><code>public class PlayerJoinedEvent implements BeaconEventListener {

    @BeaconEventHandler(value = BeaconPlayerJoinEvent.class)
    public static void PlayerJoinEvent(ClientConnection clientConnection, ServerPlayerEntity playerEntity, CallbackInfo callbackInfo) {
        LiteralText text = new LiteralText("Welcome " + playerEntity.getName() + " to the server!").formatted(Formatting.AQUA);
        playerEntity.sendMessage(text, false);
    }
}</code></pre>

See ya in the next tutorial 👍!