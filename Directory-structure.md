We strongly encourage you to follow the directory structure described below:

## Project structure

```
├── storage/
│   ├── uploads/
│   ├── shared/
│   ├── logs/
│   └── docs/
├── source/
│   ├── bootstrap.js
│   └── api/
│       ├── middlewares/
│       ├── services/
│       ├── models/
│       ├── routes/
│       ├── errors/
│       ├── auths/
│       └── utils/
└── server.js
```

## The actual app

- `bootstrap.js` loads and initialises components;
- `server.js` is the main entry point;