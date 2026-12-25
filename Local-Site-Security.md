A site that you run on your own computer or home network often has no login,
since only you can reach it. Your browser can reach it too, though, and that
browser also opens pages from everywhere else. Those pages can send requests to
your site, and without any protection some of them can even read the answers.

RIFE2 has three elements for this, which are in `rife.engine.elements`. You add
them in front of your routes, together with
[`CsrfProtected`](CSRF-Protection):

```java
public class MySite extends Site {
    public void setup() {
        before(new SecurityHeaders().isolated(),
               AllowedHosts.local(),
               new SameOrigin(),
               new CsrfProtected());

        get("/", Home.class);
        post("/add", Add.class);
    }
}
```

The headers come first, so that a request that another element refuses gets them
too.

They're just as useful for a public site, with other settings.

> **NOTE:** these elements are available as of RIFE2 v1.11.

## Who can reach your site

`Server` listens on your whole network by default. When only your own computer
needs the site, say so:

```java
new Server().host("localhost").start(new MySite());
```

The elements below protect you against the pages in a browser. They don't
replace a login, since any other program that can reach your site can send
whatever it wants.

## The host name

Somebody can point their own name, like `evil.example`, at the address of your
computer. A browser that has a page of `evil.example` open then believes that
your site is a part of it, and lets the page read everything. This is called DNS
rebinding. A CSRF token doesn't help, since the page can read that as well.

`AllowedHosts` stops this by refusing every request for a name that isn't yours:

```java
AllowedHosts.local()                // localhost and IP addresses
AllowedHosts.local("studio.local")  // the same, and this name
```

`local()` allows `localhost`, the names that end in `.localhost`, and every IP
address, so you can open the site from your phone with the address of your
computer. IP addresses are safe, since DNS rebinding only works with a name.

For a public site, you list its names. Nothing else is allowed then, not even an
IP address:

```java
new AllowedHosts("example.com", "www.example.com")
```

This also keeps a name that somebody made up out of the links that your site
creates, for instance in an email.

Behind a proxy, the name is the one that the proxy sends. The nginx configuration
in [Hosting](Hosting) passes on the right one with
`proxy_set_header Host $host`. Without that line, nginx sends the name or the
address of the backend instead. A list of names then refuses everything, while
`local()` can allow everything, since `127.0.0.1` is an IP address.

The names that are refused are written to the log, up to a hundred different
ones, so that you can find one that you forgot.

In your [tests](Out-of-container-Testing), a `MockConversation` has the name
`localhost`. Call `serverName("example.com")` on it when your site only allows its
own names.

## Requests of other sites

A page of another site can load an address of yours as an image or a script, or
post a form to it. It can't read the answer, but your route does run, and how
long it takes can already say something. `CsrfProtected` only verifies the
requests that change something, while `SameOrigin` looks at all of them:

```java
new SameOrigin()
```

It uses what the browser says about each request, in the `Sec-Fetch-Site` and
`Origin` headers. For a browser, another port or another subdomain is a different
origin too, so a page of `localhost:3000` can't use your site at
`localhost:8080`.

Other sites can still link to yours. A page can also open such a link by itself,
though, so you can name the routes that other sites may link to:

```java
public class MySite extends Site {
    Route home = get("/", Home.class);
    Route search = get("/search", Search.class);

    public void setup() {
        before(new SameOrigin().links(home));
    }
}
```

With `links(false)`, not a single route can be linked to.

When you have another site whose pages need to send requests to this one, add its
origin:

```java
new SameOrigin().origins("https://app.example.com")
```

This is for scripts and for forms that post. A link, an image or a script tag
doesn't say which origin it's from, so those are treated like the ones of any
other site. It also doesn't add the CORS headers that the other page needs to read
the answers.

### Routes that another site posts to

Somebody who returns from a payment, or from a login somewhere else, can arrive
with a `POST` of that other site. Such a route has to stay outside `SameOrigin`
and `CsrfProtected`. A group can only be stricter than what's around it, so put
the protected routes in a group instead:

```java
public void setup() {
    before(new SecurityHeaders(), new AllowedHosts("example.com"));
    post("/payment/done", PaymentDone.class);

    group(new Router() {
        public void setup() {
            before(new SameOrigin(), new CsrfProtected());
            get("/", Home.class);
            post("/add", Add.class);
        }
    });
}
```

Verify in that route that the request really comes from the other site, for
instance with the signature that it sends.

### What it can't see

Browsers only send `Sec-Fetch-Site` over https and to their own computer, like
`localhost`. At an address
like `http://192.168.1.20:8080`, and in the web view of an
[app](Site-Runner), only `Origin` is left. A `GET` of another site usually
doesn't have that, so it can't be recognized there and is allowed. In the web
view of an Apple app, that's also the case for a `POST` that a script of another
site's frame sends without asking for the answer. This is why you should always
use `CsrfProtected` as well.

In those same places, a page with `Referrer-Policy: no-referrer` sends its own
forms with the origin `null`, which is refused. Use `same-origin` instead, like
`isolated()` below does. A `<meta name="referrer">` tag in your page overrides the
header, so look there too when your own forms are refused.

## The headers

`SecurityHeaders` adds the headers that make browsers more careful with your
pages:

| Header | Default | With `isolated()` |
|---|---|---|
| `X-Content-Type-Options` | `nosniff` | `nosniff` |
| `Content-Security-Policy` | `frame-ancestors 'self'` | `frame-ancestors 'none'` |
| `Cross-Origin-Resource-Policy` | | `same-origin` |
| `Cross-Origin-Opener-Policy` | | `same-origin` |
| `Referrer-Policy` | | `same-origin` |

By default, a browser doesn't guess the type of a file, and no other site can show
your pages in a frame.

`isolated()` is for a site that has nothing to do with other sites, which is
usually the case for one that you run yourself. No site can show the
images that your routes answer, a window that another site opens isn't connected to
it, and your own pages can't be in a frame either. A public site whose images are
used elsewhere, or that logs its users in through a window of another site,
shouldn't use it.

You can change a header, add one, or leave one out with `null`:

```java
new SecurityHeaders()
    .set("Content-Security-Policy", "default-src 'self'; frame-ancestors 'self'")
    .set("X-Content-Type-Options", null)
```

A policy that limits scripts, like this one, also stops the script that `bld dev`
adds to your pages to [reload](Hot-Reload) them.

A group can have its own `SecurityHeaders`, which replaces the headers that it has
and keeps the others of the site. It starts with the default headers too, so repeat
`isolated()` when your site has it:

```java
new SecurityHeaders().isolated().set("Cross-Origin-Resource-Policy", "cross-origin")
```

A route can set a header itself, which then replaces the one of the element. For
`Content-Security-Policy` you can use `c.addHeader` to keep both.

## What isn't covered

Elements run in front of routes. The static files of your site and the pages for
addresses that don't exist are answered without them, so private data should
come from a route.

A form is also read before the elements run, up to the
[upload limits](Elements#file-uploads) that you set.

## Refusing in your own way

`AllowedHosts` and `SameOrigin` answer with `403 Forbidden` and a short message.
Like with `CsrfProtected`, you can override their `refused` method to answer with
something else:

```java
before(new SameOrigin() {
    protected void refused(Context c) {
        c.setStatus(Context.SC_FORBIDDEN);
        c.print(c.template("refused"));
    }
});
```

---

*Next learn more about [Protected Routes](Protected-Routes)*
