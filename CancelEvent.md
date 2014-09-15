## Cancelling events

### Make cancellable event

Implement Cancellable interface.

```java
public class CancellableEvent implements Event, Cancellable {
    private boolean cancelled;
    public boolean isCancelled() { return cancelled; }
    public void setCancelled(boolean value) { cancelled = value; }
}
```


### Cancel events

Toggle cancelled on event.

```java
@Subscribe
public void handleMyEvent( CancellableEvent event ) {
   event.setCancelled(true); 
}
```

### Ignore cancelled events

```java
/** Will not be called by cancelled event. */
@Subscribe(ignoreCancelledEvents=true)
public void handleMyEvent( CancellableEvent event ) { .. }
```
