## API

`new Server(config)`

#### `.setEngine(framework)`

Listens on a given port.

#### `.setRouter(framework)`

Listens on a given port.

#### `.run(port, callback)`

Listens on a given port.

#### `.import(path)`

Imports, initialises and saves a given resource. Each resource is handled by it individual handler. Resources are recognized based on their name, so a `*Middleware` will be interpreted as a middleware and a `*Router` will be interpreted as a router.

## Examples



You can import it to your app for further usage using `.import(path)` method. The router will be automatically initialised and added to your application.

```javascript
app.setEngine(new Koa());
app.setRouter(new Router());

app.import("./UserRoutes");
app.import("./BlogRoutes");

app.run();
```