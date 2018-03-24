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

### Routes

Consider the following middleware for Koa.js:

```javascript
import {head, options, get, post, put, patch, del, all} from "inra-server-http";

export class NamespaceMiddleware {
  constructor(app) {
      // this.models = app.models;
      // this.middlewares = app.middlewares;
  }

  @post("/namespace", middlewareA, middlewareB)
  create(ctx, next) {
      // …
  }

  @get("/namespace/:id", middlewareA, middlewareB)
  read(ctx, next) {
      // …
  }

  @patch("/namespace/:id", middlewareA, middlewareB)
  update(ctx, next) {
      // …
  }

  @del("/namespace/:id", middlewareA, middlewareB)
  delete(ctx, next) {
      // …
  }
}
```

You can import it to your app for further usage using `.import(path)` method. The router will be automatically initialised and added to your application.

```javascript
app.setEngine(new Koa());
app.setRouter(new Router());

app.import("./UserRoutes");
app.import("./BlogRoutes");

app.run();
```