## Contrib-eventbus

This module allows inter system communication to artemis-odb via an event bus. Provides drop-in and go event functionality to artemis-odb.

**Outline:**
* annotation based event subscription [[@Subscribe|EventListener]]
* automatic listener registration on systems and managers
* listeners outside artemis-odb supported.
* Provide your own dispatching and listener resolutions.
* Built in event cancellation, listener priority.
* Default dispatcher is synchronous

### Getting started

* Register `EventSystem` with artemis-odb `config.setSystem(EventSystem.class)`
* Declare [[Listeners|EventListener]] in your classes.
* Start [[dispatching|DispatchEvent]]!

### See also

  - [[Event]]
  - [[Subscribing|EventListener]]
  - [[Dispatching|DispatchEvent]]
  - [[Cancelling|CancelEvent]]
  - [[Prioritizing|PrioritizeEvent]]
  - [[Custom Event Handling|EventStrategy]]