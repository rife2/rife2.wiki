Cross-site request forgery makes the browser of one of your users perform
a request on your site while they visit another one. The browser sends
their cookies along, so the request arrives authenticated, even though
your user never intended to perform it.

RIFE2 protects against this by verifying that requests which change state
provide a token that only your own pages hand out. The protection is
opt-in: nothing is verified until you add the `CsrfProtected` element.

> **NOTE:** CSRF protection is available as of RIFE2 v1.10.

## Protecting routes

`CsrfProtected` is added before the routes that should be verified, like
any other element:

```java
public class MySite extends Site {
    Route transfer = post("/transfer", c -> { ... });

    public void setup() {
        before(new CsrfProtected());
    }
}
```

The state-changing methods `POST`, `PUT`, `PATCH` and `DELETE` are
verified, and fail when the token is absent or doesn't belong to the
browser that performs it. The methods that only read establish the token
instead of being verified.

The constructor takes the methods that are verified, so a different set
can be protected. To also verify `GET`, for instance:

```java
before(new CsrfProtected(EnumSet.of(RequestMethod.GET, RequestMethod.POST)));
```

## Providing the token

Forms include the token automatically. The `route:inputs:`
[filtered tag](Filtered-Template-Tags) already generates the hidden inputs
a form needs to submit to a route, and once a token is active for the
request the CSRF token is added as one of them:

```html
<form action="{{v route:action:save/}}" method="post">
    <!--v route:inputs:save/-->
    <input type="text" name="name">
    <input type="submit">
</form>
```

Nothing about the token appears in the template, so an existing form that
uses `route:inputs:` carries the token the moment `CsrfProtected` guards
the page: the element establishes the token, and every form on the page
then includes it. A spare token on a form that doesn't need it is
harmless: only the `CsrfProtected` element enforces it, and only where
it's added.

For the requests that JavaScript performs, the token is available on its
own through the `context:csrfToken` template value, alongside the other
`context:` values, which is what a header needs:

```html
<body hx-headers='{"X-CSRF-Token": "{{v context:csrfToken/}}"}'>
```

The token is also available from the element context with
`c.csrfToken()`.

## How the token works

The first time a browser needs a token, RIFE2 generates 32 random bytes
and stores them in a cookie that is `HttpOnly`, `SameSite=Lax`, and
`Secure` over https, which includes an https [proxy root URL](Hosting). Your pages hand the same token to the browser in
their forms and scripts, and a verified request has to provide it back,
either in the `csrfToken` parameter or in the `X-CSRF-Token` header. The
two are compared in constant time.

Another site can make a browser send a request, but it can't read your
pages, so it can't provide the token. The cookie names, the parameter
name and the header name are configured through `RifeConfig.engine()`.

## Handling refusals

A request that doesn't provide a valid token is refused by the element
itself, the protected route never runs. By default the response is
`403 Forbidden` with a short message, so nothing else is needed to get a
correct refusal.

To tailor that response, for instance to render a template, redirect to a
page that reloads or log the attempt, override the `refused` hook where you
add the element:

```java
before(new CsrfProtected() {
    protected void refused(Context c, CsrfTokenException e) {
        c.setStatus(Context.SC_FORBIDDEN);
        c.print("Please reload the page and try again.");
    }
});
```

The `e` argument is a `CsrfTokenMissingException` or a
`CsrfTokenInvalidException`, so the hook can distinguish a browser that
never held a token from one that provided the wrong one. The element
stops the processing after the hook returns; a hook that redirects or
responds on its own is equally fine.

## Cookies and `SameSite`

The token is a defense that works even when a browser sends your cookies
with cross-site requests. The other half is to keep those cookies away from
such requests in the first place, which is done with the `SameSite` attribute
of a cookie:

```java
c.addCookie(new CookieBuilder("preference", value)
    .path("/")
    .httpOnly(true)
    .sameSite(SameSite.LAX));
```

The [authentication](Authentication-Sessions) cookies use
`SameSite=Lax` by default, which can be changed with
`AuthConfig.cookieSameSite()`.

## What isn't verified

Streams of [server-sent events](Server-Sent-Events) are `GET` requests
and aren't verified, since `EventSource` can't provide headers and a
stream doesn't change state. Cross-origin access to them is a matter of
the CORS headers instead.

[Continuations](Continuations) resume through an unguessable continuation
ID, but that ID travels in URLs, so it isn't treated as a substitute for
the token: a continuation that resumes through a request which changes
state is verified like any other.

---

*Next learn more about [Protected Routes](Protected-Routes)*
