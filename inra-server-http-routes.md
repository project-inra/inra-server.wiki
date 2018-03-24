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