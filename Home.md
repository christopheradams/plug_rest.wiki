## Why PlugRest?

> The key abstraction of information in REST is a resource. <br/>
> —Roy Fielding

[Plug](https://github.com/elixir-lang/plug) forms the foundation of
most web apps we write in Elixir, by letting us specify a pipeline of
composable modules that transform HTTP requests and responses to
define our application's behavior.

### Plug Router

Out of the box, the original Plug Router gives us a DSL in the form of
macros which generate routes:

```elixir
get "/hello" do
  send_resp(conn, 200, "world")
end
```

The router is a plug which can match on an HTTP verb and a URL path,
and dispatches the request to a function body operating on the
connection.

### Phoenix Router

A Phoenix router works similarly: it generates routes that match verbs
and paths, which dispatch to a controller "action".

```elixir
get "/hello", HelloController, :show
```

Phoenix has a few extra features that help us craft an API, such as
the `resources` macro that generates eight different verb and path
pairs, and an `accepts` plug that assists with content negotiation.

### The Problem

Plug and Phoenix ask us for a single function in which to formulate a
semantically correct HTTP response, including explicitly returning an
appropriate status code if something goes wrong (or right).

For example, if a resource does not exist, we have to implement a `404
Not Found` response in every single action pertaining to that resource.

Some types of responses are nearly closed off. For example, what happens
when we `POST` a request to the above routes? Plug Router crashes and
sends a `500 Internal Server Error`. Phoenix shrugs and says `404 Not
Found`. The correct reply, of course, is `405 Method Not Allowed`
along with a list of supported methods in the header.

In the final analysis, Plug and Phoenix help us route requests, but
it's not enough for a well-behaved API. In order words, the **rest**
is up to us. :smirk:

### The Solution

Instead of having to redefine HTTP semantics for every web application
and route, we prefer to describe our resources in a declarative way,
and let PlugRest encapsulate all of the decisions, while providing
sane defaults when the resource's behavior is undefined.

Let's see how PlugRest handles the above scenario. First we tell the
router about our resource:

```elixir
resource "/hello", HelloResource
```

And that's it! By default our resource supports `HEAD`, `GET`, and
`OPTIONS` methods. If we want to support `POST`, we implement an
`allowed_methods/2` function in our resource:

```elixir
def allowed_methods(conn, state) do
  {["HEAD", "GET", "OPTIONS", "POST"], conn, state}
end
```

The [docs](https://hexdocs.pm/plug_rest/PlugRest.Resource.html)
for `PlugRest.Resource` list all of the supported REST callbacks and
their default values.
