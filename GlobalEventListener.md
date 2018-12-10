The GlobalEventListener decorator works in the same way as the [EventListener](https://github.com/Nano1237/iizuna/wiki/EventListener) Decorator, except that this decorator does not attach the event listener on the element of the component or child element but on the `window.document`.
For this reason, this decorator has only one parameter, since no child selection is possible.

This is quite handy in combination with the [EventHelper](https://github.com/Nano1237/iizuna/wiki/EventHelper), which triggers global [CustomEvents](https://github.com/Nano1237/iizuna/wiki/CustomEvent).
This allows components to communicate with each other and trigger certain actions.

An example is the following using the [`key.escape` CustomEvent](https://github.com/Nano1237/iizuna/wiki/key.escape):

```typescript
@Component({
	selector: 'my-component'
})
class MyComponent extends AbstractComponent {

	@GlobalEventListener('key.escape')
	public someMethodName() {
		console.log('do something on key escape!');
	}
}
```

Like for the [EventListener](https://github.com/iizunats/iizuna/wiki) decorator it is possible to attach to multiple events at once:

```typescript
@Component({
	selector: 'my-component'
})
class MyComponent extends AbstractComponent {

	@GlobalEventListener('key.escape key.custom')
	public someMethodName() {
		console.log('do something on key escape or some custom key event!');
	}
}
```