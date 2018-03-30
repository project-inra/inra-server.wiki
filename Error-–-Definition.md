```javascript
defineError({
  instance: CustomError
});
```

Additionally, you can override properties from `CustomError` directly in handler definition:

```javascript
defineError({
  instance: CustomError,
  errorCode: 1000,
  httpStatus: 400,
  userMessage: "…"
});
```