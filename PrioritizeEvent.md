## Prioritizing event handling

### Set priority on listener

`@Subscribe` annotations are called from high to low priority.

```java
@Subscribe(priority=1000) 
public void iHavePriority( MyEvent event ) { .. }

@Subscribe(priority=-1000) 
public void imCalledAfter( MyEvent event ) { .. }
```