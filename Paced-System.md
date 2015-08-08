### PacedProcessingSystem

Optimally spread out entity operations but still ensure a fixed interval between calls.

### Details

Drop in replacement for `EntityProcessingSystem`.

Iteration speed increases/decreases based on the number of entities.

### Example

```java
public class MyPacedSystem extends PacedProcessingSystem {
	public MyPacedSystem(Aspect.Builder aspect) {
		super(aspect, 1/60f); // Ensures each entity is trigged at least once every 60 frames.
	}
	@Override
	protected void process(Entity e) {
		doAction(e); 
	}
}
```