## Why PlugRest?

> The key abstraction of information in REST is a resource. <br/>
> —Roy Fielding

In the REST architectural style, one of the uniform interface
constraints is the identification of resources. Using
[Plug](https://github.com/elixir-lang/plug), we can satisfy this
requirement by routing requests based on a URL path.

### Routes

Plug and Phoenix have DSLs to generate routes, which accept an HTTP
method as the first argument of the match. In Phoenix, we have to
identify the same resource for each allowed HTTP method:

```elixir
# Phoenix route: verb, path, plug (controller), options (action)
get  "/hello", HelloController, :index
post "/hello", HelloController, :create
```

In contrast, PlugRest's router only has to name the resource once:

```elixir
# PlugRest route: path, plug, options
resource "/hello", HelloResource, []
```

This lets each resource define which methods it allows, rather than
the router.

### Resources

Neither Plug Router nor Phoenix fully capture the concept of a
"resource" as it is understood in REST and HTTP semantics.

In Phoenix, the definition of a single resource is spread across
multiple independent functions in one or more controllers. Correct
HTTP behavior must be coded for each route, by managing response
headers and status codes explicitly for all but the most common
scenarios. This is a fragile and error-prone process.

Instead of having to redefine HTTP semantics for every web application
and route, PlugRest lets us describe our resources in a declarative
way (by implementing callbacks), and generates correct behavior from
those facts.
