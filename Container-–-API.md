## API

```javascript
import Container from "inra-server-container";
```

The container is a component that implements Service Location of services and it's itself a container for them. Since the server is highly decoupled, it is essential to integrate different components. The developer can also use this component to inject dependencies and manage global instances of the different classes used in the application.

Basically, this component implements the ["Inversion of Control"](https://en.wikipedia.org/wiki/Inversion_of_control) pattern: the objects do not receive their dependencies using setters or constructors, but requesting something similar to "service dependency injector". This reduces the overall complexity since there is only one way to get the required dependencies within a component. Additionally, this pattern increases testability in the code, thus making it less prone to errors.

---

`new Container()`

#### `.set(key, value)`

Sets the value for the key in the Container object. Returns the Map object.

#### `.get(key [, defaultValue])`

Returns the value associated to the key, or `defaultValue` if there is none.

#### `.has(key)`

Returns a boolean asserting whether a value has been associated to the key in the Container object or not.

#### `.delete(key)`

Removes any value associated to the key and returns `true` if it was deleted successfully, or `false` otherwise.

#### `.clear()`

Removes all key/value pairs from the Map object.

#### `.size`

Returns the number of key/value pairs in the Map object.