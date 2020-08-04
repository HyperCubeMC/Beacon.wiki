# Player Join Event
### <div align="left"><a href="https://github.com/The-HyperZone/Beacon/wiki/_new/Setup">Previous (Setup)</a></div> <div align="right"><a href="">Next (N/A)</a></div>

The PlayerJoinEvent is a listening event that activates when a Player join's the server. <br>
To register an event, instantiate the event class, and register it through BeaconEventManager like so: <br>
<pre><code>PlayerJoinedEvent playerJoinedEvent = new PlayerJoinedEvent();
BeaconEventManager.registerListener(playerJoinedEvent);</code></pre>
<br>
In this code example, PlayerJoinedEvent implements BeaconEventListener and uses @BeaconEventHandler annotation to feed code into the Event. To say a message on Player join, consider the following example: 
<pre><code>public class PlayerJoinedEvent implements BeaconEventListener {

    @BeaconEventHandler(value = BeaconPlayerJoinEvent.class)
    public static void PlayerJoinEvent(ClientConnection clientConnection, ServerPlayerEntity playerEntity, CallbackInfo callbackInfo) {
        playerEntity.sendMessage(playerEntity.getName(), false);
    }
}</code></pre>

Remember that playerEntity.getName() returns a Text object instead of a String!