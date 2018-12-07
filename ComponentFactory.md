The component factory registers the components, which in turn triggers the bootstrap process of the individuell components. Once a component has been registered using the factory, the DOM is searched for matching elements to create individuell components.


## Class Members
A brief list of all class members with purposes.

### public static registerComponents(components: any[], element: any = document): void
Registers the passed components (the class must be passed, not the object of a component!) Within the optionally passed element.

### public static onComponentClassInitialized(callback: (componentObject?: [AbstractComponent](https://github.com/Nano1237/iizuna/wiki/AbstractComponent)) => void, individualComponent: [AbstractComponent](https://github.com/Nano1237/iizuna/wiki/AbstractComponent)): void
You can register a listener, which gets called if the passed component gets initialized.
Normally used by Decorators to add features to components. For more details take a look at a working decorator [like the EventListener decorator](https://github.com/Nano1237/iizuna/blob/master/src/decorators/event-listener.decorator.ts).

### public static createComponentWithElement(element: HTMLElement, componentClass: [AbstractComponent](https://github.com/Nano1237/iizuna/wiki/AbstractComponent)): [AbstractComponent](https://github.com/Nano1237/iizuna/wiki/AbstractComponent)
This method skips the process of finding an element for the component using the selector. instead, it simply uses the element that is passed as first argument. Useful if elements are generated dynamically, and functionalities should be placed on these elements before they are in the DOM.