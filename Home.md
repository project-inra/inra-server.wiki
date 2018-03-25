**Inra Server** is a set of JavaScript libraries for creating back-end solutions on a higher level of abstraction. This project is very experimental, as it brings to life patterns very rarely seen in Node.js such as _inversion of control_, _dependency injectors_, _autoloaders_.

## Installation

**Inra Server** is written using _ES2015 modules_. Create a custom bundle using [Rollup](https://rollupjs.org/guide/en), [Webpack](https://webpack.js.org/), or your preferred bundler. To import Inra into your ES2015 application, just import Inra modules that you need:

```javascript
import Server from "inra-server-http";
import Socket from "inra-server-socket";
import Container from "inra-server-container";
```

## A small taste of Inra

### Bootstrap

```javascript
const app = new Server({
  host: process.env.SERVER_HOST,
  port: process.env.SERVER_PORT,
});

// Use Koa.js as core engine (server is adaptive):
app.setEngine(new Koa());
app.setRouter(new Router());

// Set default handlers for Middleware and Routers:
app.addHandler("Middleware", Server.middlewareHandler);
app.addHandler("Router", Server.routerHandler);

// Register some global middlewares:
app.use(body());
app.use(logs());
app.use(cors({origin: "*"}));

// App can be used as a dependency injector:
app.models = models;
app.logger = logger;

// Load all the components automatically:
try {
  load(resolve(__dirname, "api/middlewares"), src => app.import(src));
  load(resolve(__dirname, "api/routes"), src => app.import(src));
  load(resolve(__dirname, "api/stuff"), src => app.import(src));
} catch (error) {
  logger.error(error);
}
```

### Router

```javascript
class FooRouter {
  // Server automatically populates imported Routers with dependencies
  constructor({models, logger}) {
    this.models = models;
    this.logger = logger;
  }

  @post("some/path")
  async create(ctx, next) {
    // …
  }

  @get("some/path/:id?")
  async read(ctx, next) {
    // …
  }

  @patch("some/path")
  async update(ctx, next) {
    // …
  }

  @del("some/path/:id?")
  async delete(ctx, next) {
    // …
  }
}
```

### Middleware

```javascript
class FooMiddleware {
  // Server automatically populates imported Middlewares with dependencies
  constructor({models, logger}) {
    this.models = models;
    this.logger = logger;
  }

  async before(ctx, next, ...params) {
    // …
  }

  async handle(ctx, next, ...params) {
    // …
  }

  async after(ctx, next, ...params) {
    // …
  }
}
```