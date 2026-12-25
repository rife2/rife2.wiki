Cross-site request forgery makes the browser of one of your users perform
a request on your site while they visit another one. The browser sends
their cookies along, so the request arrives authenticated, even though
your user never intended to perform it.

RIFE2 protects against this by verifying that requests which change state
provide a token that only your own pages know about. This protection is
opt-in, so nothing will be verified until you add the `CsrfProtected`
element, which is in `rife.engine.elements`.

> **NOTE:** CSRF protection is available as of RIFE2 v1.10.

## Protecting routes

You add `CsrfProtected` before the routes that should be verified, like
any other element:

```java
public class MySite extends Site {
    Route transfer = post("/transfer", c -> { ... });

    public void setup() {
        before(new CsrfProtected());
    }
}
```

The `POST`, `PUT`, `PATCH` and `DELETE` methods change state, so they're
verified and will fail when the token is missing or doesn't belong to the
browser that sends the request. The methods that only read will instead
establish the token.

You can protect another set of methods by giving them to the constructor.
For instance, to also verify `GET`:

```java
before(new CsrfProtected(EnumSet.of(RequestMethod.GET, RequestMethod.POST)));
```

## Leaving out a route

A route for programs, like an [MCP server](MCP-Server) or an API with
[tokens](Protected-Routes#tokens-for-programs), can't provide a CSRF token and
doesn't need one, since it never accepts the cookies of a browser. Place it in
another router than the one that has `CsrfProtected`. When that's in front of
your whole site, let it skip the route instead:

```java
public class MySite extends Site {
    Route mcp;

    public void setup() {
        before(new CsrfProtected() {
            public void process(Context c) {
                if (c.route() != mcp) {
                    super.process(c);
                }
            }
        });
        group(new Router() {
            public void setup() {
                before(new TokenAuthenticated(auth, tokens));
                mcp = route("/mcp", new McpElement(server));
            }
        });
        // ... the pages
    }
}
```

Only do this for routes that don't look at cookies.

## Providing the token

Forms include the token automatically. The `route:inputs:`
[filtered tag](Filtered-Template-Tags) already generates the hidden inputs
that a form needs to submit to a route, and once a token is active for the
request, the CSRF token is added as one of them:

```html
<form action="{{v route:action:save/}}" method="post">
    <!--v route:inputs:save/-->
    <input type="text" name="name">
    <input type="submit">
</form>
```

Nothing about the token appears in the template, so your existing forms
that use `route:inputs:` will carry the token as soon as `CsrfProtected`
guards the page. The element establishes the token, and every form on the
page then includes it. Having a token in a form that doesn't need it is
harmless, since only the `CsrfProtected` element checks it, and only where
you added it.

For the requests that your JavaScript performs, you can get the token by
itself through the `context:csrfToken` template value, for instance to put
it in a header:

```html
<body hx-headers='{"X-CSRF-Token": "{{v context:csrfToken/}}"}'>
```

You can also get the token in your element with `c.csrfToken()`.

## Testing

In an [out-of-container test](Out-of-container-Testing), you get the form from
the page, fill it in and submit it, like a browser would. The token is one of
its inputs, so there's nothing to do for it:

```java
var m = new MockConversation(new MySite());
var form = m.doRequest("/add").getParsedHtml().getForms().get(0);
form.setParameter("name", "Ada");
assertEquals(200, form.submit().getStatus());
```

## How the token works

The first time a browser needs a token, RIFE2 generates 32 random bytes
and stores them in a cookie that is `HttpOnly`, `SameSite=Lax`, and
`Secure` over https, which includes an https [proxy root URL](Hosting) as of
RIFE2 v1.11.
Your pages also put the same token in their forms and scripts, and a
verified request has to send it back, either in the `csrfToken` parameter
or in the `X-CSRF-Token` header. The two are then compared in constant
time.

Another site can make a browser send a request, but it can't read your
pages, so it has no way of providing the token. You can configure the
cookie name, the parameter name and the header name through
`RifeConfig.engine()`.

## Binding the token to your users

A site that can write cookies for your domain, like a compromised
subdomain, could plant a token of its own in the browser and then submit
that same token. When your users log in with RIFE2's
[authentication](Authentication-Sessions), you can prevent that by giving
the `CsrfProtected` element your `AuthConfig` and by setting a secret:

```java
RifeConfig.engine().setSecret(System.getenv("MYAPP_SECRET"));

before(new CsrfProtected(config));
```

The token of a user that's logged in will then be signed for that user
with the secret, and a token that isn't signed for the current user is
refused. The browser also gets a new token when the user logs in or out.
Since that new token is given out when a page is loaded, a page that was
loaded before logging in can't submit its forms anymore, so you should load
a page after logging in, for instance by redirecting. Pages where nobody is
logged in, like your login form, keep using a plain token.

The secret has to be at least 32 bytes long and you should keep it out of
your sources. All the instances of your application need the same secret,
and it has to stay the same when your application restarts, otherwise the
pages that your users had open can't submit their forms anymore. Without a
secret, the token works like before, even when you provide the
`AuthConfig`.

> **NOTE:** binding the token to your users is available as of RIFE2 v1.11.

## Handling refusals

A request that doesn't provide a valid token is refused by the element
itself, and the protected route will never run. By default, the response
is `403 Forbidden` with a short message, so you don't need to do anything
else to get a correct refusal.

If you want to tailor that response, for instance to render a template,
to redirect to a page that reloads or to log the attempt, you can override
the `refused` hook where you add the element:

```java
before(new CsrfProtected() {
    protected void refused(Context c, CsrfTokenException e) {
        c.setStatus(Context.SC_FORBIDDEN);
        c.print("Please reload the page and try again.");
    }
});
```

The `e` argument is a `CsrfTokenMissingException` or a
`CsrfTokenInvalidException`, so that you can tell a request that came
without a token (no cookie, or neither the parameter nor the header) apart
from one that provided the wrong one. The element stops
the processing after the hook returns, and it's equally fine for your hook
to redirect or to respond in its own way.

## Cookies and `SameSite`

The token protects you even when a browser sends your cookies along with
cross-site requests. The other half of the defense is to keep those cookies
away from such requests in the first place, which you can do with the
`SameSite` attribute of a cookie:

```java
c.addCookie(new CookieBuilder("preference", value)
    .path("/")
    .httpOnly(true)
    .sameSite(SameSite.LAX));
```

The [authentication](Authentication-Sessions) cookies use
`SameSite=Lax` by default, which you can change with
`AuthConfig.cookieSameSite()`.

## What isn't verified

Requests that only read aren't verified, so a page of another site can still make
your routes run. [`SameOrigin`](Local-Site-Security#requests-of-other-sites)
refuses those, and [`AllowedHosts`](Local-Site-Security#the-host-name) stops a
page that pretends to be yours and could read the token.

Streams of [server-sent events](Server-Sent-Events) are `GET` requests
and aren't verified, since `EventSource` can't send headers and a stream
doesn't change state. Cross-origin access to them is controlled by the
CORS headers instead.

[Continuations](Continuations) resume through a continuation ID that can't
be guessed, but that ID travels in URLs, so it can't replace the token. A
continuation that resumes through a request which changes state will be
verified like any other.

---

*Next learn more about [Local Site Security](Local-Site-Security)*
