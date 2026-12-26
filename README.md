# @c9up/comet

Agnostic **JSON-RPC 2.0** protocol + an **isomorphic, transport-injectable client**
for the [Ream](https://github.com/C9up) framework. Zero framework, zero transport,
zero dependency — the browser binding (`@c9up/aurora`) and the server binding
(`@c9up/ream`'s `RpcRouter`) both build on this core instead of hand-rolling the
envelope and error codes.

## Client

The client owns the JSON-RPC logic (single + batch, id matching, error mapping)
and delegates the actual bytes to an injected `transport` — so the same client
runs in the browser or in Node:

```ts
import { createRpcClient } from "@c9up/comet";

const rpc = createRpcClient({
  url: "/rpc",
  transport: (url, body, { signal }) =>
    fetch(url, {
      method: "POST",
      headers: { "content-type": "application/json" },
      body: JSON.stringify(body),
      signal,
    }).then((r) => (r.status === 204 ? null : r.json())),
});

const out = await rpc.call("task.validate", { id: 7 });          // unknown: narrow it
const user = await rpc.call("user.find", { id }, { parse: toUser }); // typed by parse
await rpc.call("slow.op", p, { signal: ac.signal });             // abortable
const results = await rpc.batch([{ method: "a" }, { method: "b" }]); // settled per call
await rpc.notify("audit.log", { event: "login" });              // no id, no answer
await rpc.batch([{ method: "a" }, { method: "log", notify: true }]); // mixed batch
```

The transport sends `content-type: application/json` (a server may refuse any
other type — Ream's `RpcRouter` answers 415) and resolves an empty reply: the
204 a server answers a notification, or an all-notification batch, with. A
notification's entry in a batch result is `{ ok: true, value: undefined }`.

> In the browser, prefer `createRpcClient` from `@c9up/aurora/rpc` — it wires aurora's
> `HttpClient` (base URL, auth headers, timeouts) as the transport and pairs with
> `command()`.

## Over a WebSocket

```ts
import { createRpcClient, createWebSocketTransport } from "@c9up/comet";

const socket = createWebSocketTransport();
const rpc = createRpcClient({ url: "wss://app.example/rpc", transport: socket });
await rpc.call("task.validate", { id: 7 });
socket.close();
```

One socket per endpoint URL, opened on the first call, on the platform
`WebSocket` (browser, or Node 24+). The transport puts its own id on each
request and gives the caller's back, so responses are matched to their callers
however many clients share it. Every call has a timeout (30 s), a dropped socket
fails what waits on it and the next call reconnects, a peer that breaks the
protocol loses the socket, and messages are bounded both ways (1 MiB, 4 MiB of
send buffer). Failures are `RpcTransportError`s with an `E_COMET_*` code;
`createSocket` replaces the platform constructor (Node's `headers`, tests).

## Protocol

The `@c9up/comet/protocol` surface exposes the spec primitives a server binding
needs: `parseRequest`, `isNotification`, `isReservedMethodName` (the `rpc.`
prefix §4 reserves), `buildRequest`/`buildNotification`/`buildSuccess`/`buildError`,
`RpcError`/`toRpcError`/`isRpcShapedError`, and the reserved `RpcErrorCode`.

`parseRequest` enforces the envelope MUSTs — the version, the method, an `id`
that is a String/Number/Null, and a `params` that is a Structured value (§4.2:
an Array or an Object, never a scalar). A handler raises a domain error by
throwing `RpcError`; `isRpcShapedError` also accepts a plain object whose `code`
is a **negative integer**, the space the spec gives errors, so the numeric
`code` an aborted `fetch` or a gRPC status happens to carry is not mistaken for
one.

Every error the client raises is an `RpcRemoteError` (a subclass of
`RpcError`): the error a server answered with, or a response the client could
not accept. `isRpcShapedError` does not recognise it, so a server handler that
calls another JSON-RPC service and lets the failure through answers its own
caller "Internal error" in production, not the other service's message and
data. To forward one on purpose, throw `new RpcError(e.code, e.message)`.
