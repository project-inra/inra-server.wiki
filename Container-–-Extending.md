You can create your own containers and integrate them with **Inra** modules as long as they implement the [`ContainerInterface`](https://github.com/project-inra/inra-server/blob/master/packages/inra-server-container/src/lib/ContainerInterface.js), or just extend the default `Container` class:

```javascript
class MyContainer extends Container implements ContainerInterface {
  cache: new Cache();

  set(key: string, value: any): any {
    return this.cache.set(key);
  }

  get(key: string, defaultValue: any): any {
    return this.cache.get(key) || defaultValue;
  }
}
```