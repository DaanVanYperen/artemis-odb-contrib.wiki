## Basic Dispatching

Dispatching events is fairly easy. Dispatched [[events|event]] are sent synchronously to all registered [[event handlers|EventListener]] one by one.

```java
eventManager.dispatch(new MyEvent());
```

eventManager.dispatch() will block until all of the events have been called. There currently is no mechanic to avoid loops or stack overflows, so take care!

## Dispatching from Systems or Managers

You can use artemis-odb's lightweight DI functionality [@Wire](https://github.com/junkdog/artemis-odb/wiki/@Wire) to easily dispatch events from systems and managers.

```java
@Wire
public static class DispatchSystem extends VoidEntitySystem {

    EventManager em;

    @Override
    protected void processSystem() {
        em.dispatch(new MyEvent());
    }
}
```

**Customized Dispatching**

You can override the dispatching functionality by providing your own [[EventDispatchStrategy]].