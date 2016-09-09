## Why PlugRest?

> The key abstraction of information in REST is a resource. <br/>
> —Roy Fielding

[Plug](https://github.com/elixir-lang/plug) forms the foundation of
most web apps we write in Elixir, by letting us specify a pipeline of
composable modules that transform HTTP requests and responses to
define our application's behavior.

### Plug and Phoenix

If we want to route our incoming requests, we can use either Plug
Router or Phoenix. Plug Router matches an HTTP verb with a path, and
executes a block of code that operates on the connection and sends a
response:

```elixir
get "/hello", do: send_resp(conn, 200, "world")
```

Similarly, Phoenix's router matches a verb with a path, and dispatches
to another plug (normally, a Controller):

```elixir
get "/hello", HelloController, :show
```

### The Problem

Neither Plug Router nor Phoenix fully capture the concept of a
"resource" as it is known in REST and HTTP semantics.

For example, clients should be able to query the resource using
`OPTIONS` to find out what methods are allowed. In Phoenix, we would
have to define an `options` route for every single path, and send the
correct response manually.

If a client accesses a resource using a method that is not allowed,
the web application should let it know about the error and list which
methods are allowed. However, since Phoenix considers a route to be a
verb plus a path, the Router will fail to find a match and reply `404
Not Found`.

If we want better API behavior, we have to look up and explicitly
return the appropriate status codes if something goes wrong (or
right), and we have to do it for every single Controller action. This
is both fragile and error-prone.

### The Solution

Instead of having to redefine HTTP semantics for every web application
and route, we prefer to describe our resources in a declarative way,
and let PlugRest encapsulate all of the decisions, while providing
sane defaults when the resource's behavior is undefined.

PlugRest knows how to respond to `OPTIONS` requests automatically, out
of the box, for every resource. It uses the same information to handle
unsupported HTTP methods by sending a `405 Method Not Allowed` error
along with the list of correct methods in the header.

PlugRest can deal with many other potential resource statuses, and get
it right every single time.