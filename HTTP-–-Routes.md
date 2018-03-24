```javascript
import compose from "koa-compose";
import {head, options, get, post, put, patch, del, all} from "inra-server-http";

class SomeRouter {
  constructor({models, logger, middlewares}) {
      this.models = models;
      this.logger = logger;
  }

  @post("/some/route", function() {
    return compose([
      this.middlewareA(),
      this.middlewareV()
    ]);
  })
  create(ctx, next) {
      // …
  }

  @get("/some/route/:id", function() {
    return compose([
      this.middlewareA(),
      this.middlewareV()
    ]);
  }))
  read(ctx, next) {
      // …
  }

  @patch("/some/route/:id")
  update(ctx, next) {
      // …
  }

  @del("/some/route/:id")
  delete(ctx, next) {
      // …
  }
}
```