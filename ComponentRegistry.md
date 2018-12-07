Any component that is being created registers itself automatically in this registry and can then be retrieved on runtime via selector and identifier.

## Class Members
A brief list of all class members with purposes.

### public registerComponent(selector: string, individualComponent: [AbstractComponent](https://github.com/Nano1237/iizuna/wiki/AbstractComponent)): void 
Register the component in the local componentRegister object. This method is automatically called by the [ComponentFactory](https://github.com/Nano1237/iizuna/wiki/ComponentFactory) when components get initialized.

### public getComponentsBySelector(selector: string): [AbstractComponent](https://github.com/Nano1237/iizuna/wiki/AbstractComponent)[]
Returns all component objects, created for the given selector.

### public getComponentsBySelectorAndIdentifier(selector: string, identifier: string): [AbstractComponent](https://github.com/Nano1237/iizuna/wiki/AbstractComponent)[]
Returns all component objects found for the given selector with the given identifier (the value of the component selectors attribute)