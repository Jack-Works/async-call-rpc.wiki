## <a id="0"></a> Error 0: Cannot find a running iterator with the given ID.

AsyncCallGenerator receives a request to execute `next()`, `return()` or `throw()` on the given iterator instance, but that instance was not found.

If the iterator is returned `{done: true}`, it will removed from the memory. Further request on this instance will throw this error.

## <a id="1"></a> Error 1: Only string can be the RPC method name

Symbols cannot be transferred to the remote side so you cannot use a symbol as your RPC method name.

```js
AsyncCall({
    [Symbol.for("Don't do this")]() {}
}, { channel })
```

If you get this error accidentally, please check if [well-known symbols](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol#Static_properties) are called on the AsyncCall instance.

## <a id="2"></a> Error 2: Do not call methods started with "rpc." directly.

[According to the specification of JSON RPC](https://www.jsonrpc.org/specification#extensions), methods started with "rpc." are used internally.

## <a id="3"></a> Error 3: "then" method is called on the AsyncCall instance, please explicitly set `thenable` to `true` or `false` in the option.

Consider this code:
```ts
async function getRPC() {
    return AsyncCall(...)
}
```

According to the JS semantics, it will invoke the "then" method immediately on the returning instance which is unwanted in most scenarios.