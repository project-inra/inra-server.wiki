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

### Middleware

Middlewares are simple classes which defines 4 methods, executes in the same order as follows:

- For Express.js
  1. `create(application);`
  2. `before(req, res, ...rest);`
  3. `handle(req, res, ...rest);`
  4. `after(req, res, ...rest);`

- For Koa.js
  1. `async create(application);`
  2. `async before(ctx, next, ...rest);`
  3. `async handle(ctx, next, ...rest);`
  4. `async after(ctx, next, ...rest);`

Consider the following middleware for Koa.js:

```javascript
export default class AclMiddleware {
  constructor(app) {
    this.models = app.models;
  }
  
  async before(ctx) {
    if (!ctx.state.user) {
      ctx.throw(401, "Not allowed");
    }
  }
  
  async handle(ctx, next, permissions) {
    if (ctx.state.user.hasPermissions(permissions) {
      return next();
    }
  }
}
```

You can import it to your app for further usage using `.import(path)` method. The middleware will be automatically initialised and populated with necessary data.

```javascript
const hasPermission = app.import("./AclMiddleware");
const {Acl} = app.middlewares;

// hasPermission === Acl
// Note that middleware names are based on class name. During the initialisation, "Middleware" suffix is deleted.

router.delete("/user", hasPermission(["isAdmin"]), …);
router.delete("/post", hasPermission(["isModerator"]), …);
```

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