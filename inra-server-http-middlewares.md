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