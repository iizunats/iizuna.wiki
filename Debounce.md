This decorator is meant for methods of a component. What debouncing is, can be read in [this post](https://levelup.gitconnected.com/debounce-in-javascript-improve-your-applications-performance-5b01855e086).

This decorator takes as the first (and only) argument, the delay, which is used for the debounce function.

It can also be used in combination with the [EventListener](https://github.com/Nano1237/iizuna/wiki/EventListener) or [GlobalEventListener](https://github.com/Nano1237/iizuna/wiki/GlobalEventListener) Decorator, as long as it is declared first:

```typescript
class MyComponent extends AbstractComponent {

	@Debounce(1000)//must be declared before the EventListener
	@EventListener()
	public click() {
		console.log('will just be triggered, when the user stops clicking for one second');
	}
}

```