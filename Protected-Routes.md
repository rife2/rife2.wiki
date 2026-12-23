RIFE2 offers a collection of [elements](Elements) that provide typical user
login, authentication, identification and logout features. Programs that call
your site can authenticate with [tokens](#tokens-for-programs) instead.

## AuthConfig

In order to configure which authentication managers these elements should use 
and how they should work together, you need to create an instance of
`AuthConfig` and provide it with the appropriate information.

Here are some of the methods that can be used:

```java
sessionValidator(SessionValidator validator); // Sets session validator for config
loginRoute(Route route);                      // Sets route for user login
landingRoute(Route route);                    // Sets landing route after login
authCookieName(String name);                  // Sets cookie name for authentication ID
rememberCookieName(String name);              // Sets cookie name for remember ID
allowRemember(boolean allowRemember);         // Sets whether remembering sessions is allowed
credentialsClass(Class credentialsClass);     // Sets credentials class for Login element.
role(String role);                            // Sets user role that is required 
staticAuthData(String authData);              // Set auth data to isolate this config from another
```

## Authentication example

Let's create a route that should be protected by authentication, for instance:

```java
public class HelloAuthentication extends Site {
    public void setup() {
        get("/authentication", c -> {
            c.print("Hello");
        });
    }

    public static void main(String[] args) {
        new Server().start(new HelloAuthentication());
    }
}
```

The first thing to do, is to create a `SessionValidator` and an `AuthConfig`
that will use it:

```java
public class HelloAuthentication extends Site {
    final MemorySessionValidator validator = new MemorySessionValidator();
    final AuthConfig config = new AuthConfig(validator);

    // ...
}
```

Now, we'll move that route into a group that we can protect and tell the
`AuthConfig` that this route should be the landing page after a successful
login:

```java
public class HelloAuthentication extends Site {
    // ... validator and config
    Route landing;
    public void setup() {
        group(new Router() {
            public void setup() {
                landing = get("/authentication", c -> {
                    c.print("Hello");
                });
            }
        });
        config.landingRoute(landing);
    }
    // ... main
}
```

Next, we'll create `login` and `logout` routes, and protect the group we just
created. The `Login` element takes the instance of a template with a form that
contains the parameters that needs to be submitted with the
[credentials](Credentials). These will be used to populate a bean instance and
[validate](Validation) it. The `Logout` element also takes a template instance,
which merely will be used to display the logout confirmation.

> **NOTE:** These template instances are blueprints. The `Login` and `Logout`
> elements will instantiate new blank instances with the same resource bundles.

```java
public class HelloAuthentication extends Site {
    // ... validator and config
    Route login, landing, logout;
    
    public void setup() {
        login = getPost("/login", new Login(config, TemplateFactory.HTML.get("HelloLogin")));
        group(new Router() {
            public void setup() {
                before(new Authenticated(config));
                // ... landing
                logout = post("/logout", new Logout(config, TemplateFactory.HTML.get("HelloLogout")));
            }
        });

        config.loginRoute(login).landingRoute(landing);
    }
    // ... main
}
```

The login template holds the form and the place for its errors:

```html
<html lang="en">
<body>
<!--v errors:*--><!--/v-->
<!--b errors:*-->The login or the password isn't right.<br><!--/b-->
<form name="credentials" action="{{v route:action:/}}" method="post">
  <!--v route:inputs:/-->
  <input name="login" value="{{v param:login}}{{/v}}" type="text" />
  <input name="password" type="password" />
  <input type="submit" value="Login" />
</form>
</body>
</html>
```

* `errors:*` is where the errors show, and its block says that the login was
  refused, once, however many fields were wrong. Without that block, a page
  shows the name of each error instead, like `invalid:credentials` for a wrong
  password or `mandatory:login` for an empty field.
  [Error Reporting](Error-Reporting) describes how to write a message for each
  error, but a message per field tells a visitor which part was wrong
  and what the length rules are.
* `route:action:` and `route:inputs:` make the form post back to the login
  route, with the inputs it needs, like the CSRF token when the site uses
  one.
* The names of the inputs are the properties of the credentials, `login` and
  `password`.

Logging out is a POST, so that a link on another site can't log your users
out, and [CSRF Protection](CSRF-Protection) in front of it also stops a form on
another site. The landing page logs out with a form:

```html
<form action="{{v route:action:.logout/}}" method="post">
  <!--v route:inputs:.logout/-->
  <button type="submit">Log out</button>
</form>
```

> **NOTE:** The `landing` and `logout` fields belong to the site, even though
> their routes are registered in the group. A `route:` tag in a template that
> these routes print is looked up in the group router, so refer to the fields
> with an absolute path, like `route:action:.logout`. A tag that can't be
> resolved renders as itself, see [Filtered Template Tags](Filtered-Template-Tags).

Finally, we need to add a few users that can log in and indicate that only one
with the `admin` role is able to pass authentication:

```java
public class HelloAuthentication extends Site {
    // ... validator, config and fields
    public void setup() {
        // routes
        config.loginRoute(login).landingRoute(landing)
            .role("admin");

        validator.getCredentialsManager()
            .addRole("admin")
            .addRole("editor")
            .addUser("testUser1", new RoleUserAttributes()
                .password("PBKDF2:600000:roZlScz9Pr5yssl1IeiGTg==:FRo1/be77KSeJqoLf6Cs/yNUyZG0Z6zCu+I1NyGr3c4=")) // testPassword1
            .addUser("testUser2", new RoleUserAttributes()
                .password("PBKDF2:600000:1x1WByoObjzPN2ir6nHZbA==:fPwHM4gzoDy+xsyEW65LAiMiPELWrpc9tFkzek5cH0E=")  // testPassword2
                .roles("admin", "editor"))
            .setPasswordEncryptor(StringEncryptor.PBKDF2);
    }
    // ... main
}
```

The passwords are stored as PBKDF2 hashes, which
[Credentials](Credentials#password-encryption) explains how to create.

That's it, you now have a functional authenticated site section with a fully
customizable login and logout experience.

> **NOTE:** RIFE2's authentication keeps its sessions itself and doesn't use the
> servlet session, so `Logout` leaves `c.session()` alone. If you keep data of
> the user there, end it when they log out:
>
> ```java
> new Logout(config, TemplateFactory.HTML.get("HelloLogout")) {
>     protected void initializeLogout(Context c) {
>         var session = c.session(false);
>         if (session != null) {
>             session.invalidate();
>         }
>     }
> }
> ```

> **NOTE:** the database managers are shared per datasource:
> `DatabaseSessionValidatorFactory.instance(datasource)` returns the same
> validator each time, with the same users, sessions and remember managers.
> Changing their settings, like the session duration or the password
> encryptor, changes them for every site that uses that datasource.

You can find the [full example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloAuthentication.java)
in the RIFE2 repository.

## Keeping logins across restarts

`MemorySessionValidator` keeps everything in memory, so every restart logs
everybody out. While you develop with [hot reload](Hot-Reload), that's every
time you save a Java file. To keep the logins, keep the sessions in a database,
while the users can stay in memory:

```java
public class HelloAuthentication extends Site {
    final Datasource datasource = new Datasource("org.h2.Driver", "jdbc:h2:./embedded_dbs/h2/hello", "sa", "", 5);
    final BasicSessionValidator<MemoryUsers, DatabaseSessions, DatabaseRemember> validator = new BasicSessionValidator<>();
    final AuthConfig config = new AuthConfig(validator);

    public void setup() {
        var sessions = DatabaseSessionsFactory.instance(datasource);
        sessions.install();
        var remember = DatabaseRememberFactory.instance(datasource);
        remember.install();

        validator.setCredentialsManager(new MemoryUsers());
        validator.setSessionManager(sessions);
        validator.setRememberManager(remember);
        // ... routes and users
    }
}
```

`install()` creates the tables, and leaves them alone when they're already
there. With the users in a database too,
`DatabaseSessionValidatorFactory.instance(datasource)` sets all three up for
you.

The stored sessions and remembered logins only keep the id of their user, and
memory users are numbered in the order they're added. Give each user a fixed
id, so that adding or removing one doesn't hand a stored login to somebody
else:

```java
validator.getCredentialsManager()
    .addUser("testUser1", new RoleUserAttributes()
        .userId(1)
        .password("PBKDF2:600000:roZlScz9Pr5yssl1IeiGTg==:FRo1/be77KSeJqoLf6Cs/yNUyZG0Z6zCu+I1NyGr3c4="))
    .addUser("testUser2", new RoleUserAttributes()
        .userId(2)
        .password("PBKDF2:600000:1x1WByoObjzPN2ir6nHZbA==:fPwHM4gzoDy+xsyEW65LAiMiPELWrpc9tFkzek5cH0E=")
        .roles("admin", "editor"));
```

`MemorySessionValidator` remembers the logins of users who ask for it with a
`MemoryRemember`, which also only lasts until the next restart.

> **NOTE:** `MemoryRemember` is available as of RIFE2 v1.11.

## How long a login lasts

A login ends after 20 minutes without a request, so a form that somebody takes
longer over is lost when it's submitted, and has to be filled in again after
logging in. A login is also tied to the address of the browser, so a phone that
changes networks is logged out. You can change both on the session manager:

```java
var sessions = validator.getSessionManager();
sessions.setSessionDuration(1000L * 60 * 60 * 8);   // 8 hours
sessions.setRestrictAuthData(false);                // keep the login across networks
```

A stored login only holds the id of its user, so changing a password doesn't
end the logins that were made with the old one. End them yourself when a
password changes, with `eraseUserSessions(userId)` on the session manager and
`eraseUserRememberIds(userId)` on the remember manager, or with
`eraseAllSessions()` and `eraseAllRememberIds()` for everybody:

```java
validator.getSessionManager().eraseUserSessions(userId);
validator.getRememberManager().eraseUserRememberIds(userId);
```

Do the same when you remove a user. The id of a removed user can be given to
the next one that's added, and a login that's still stored would then work for
that user. After removing all the users, use `eraseAllSessions()` and
`eraseAllRememberIds()`.

## Logging in another way

When a user is checked in another way than with the login form, like by
signing in with another service, `startSession` on the `AuthConfig` starts
the login and sets its cookie the same way `Login` does. The cookie is only
sent with the next request, so redirect afterwards:

```java
if (config.startSession(c, userId, false) != null) {
    c.redirect(config.landingRoute());
}
```

It returns `null` when your session validator refuses the user, or when the user
doesn't have the role of the `AuthConfig`. An earlier login of the browser then
stays as it is.

Pass `true` instead of `false` to remember the login with a cookie of its
own, which needs a remember manager.

A user that's added with a login that isn't accepted, for instance one longer
than the 40 characters that `RifeConfig.authentication().getLoginMaximumLength()`
allows, is refused with an `AddUserErrorException` whose message says which
check failed.

## Tokens for programs

A program that calls your site, like a script or an
[MCP client](MCP-Server), can't fill in a login form. It sends a token with each
request instead, in a header:

```
Authorization: Bearer rife2_...
```

A token belongs to a user, and lets the program do what that user can do on the
routes that accept tokens. `DatabaseTokens` keeps them in your database:

```java
public class ShopSite extends Site {
    final Datasource datasource = new Datasource( /* ... */ );
    final DatabaseSessionValidator validator = DatabaseSessionValidatorFactory.instance(datasource);
    final DatabaseTokens tokens = DatabaseTokensFactory.instance(datasource);
    final AuthConfig auth = new AuthConfig(validator);

    public void setup() {
        group("/api", new Router() {
            public void setup() {
                before(new TokenAuthenticated(auth, tokens));
                get("/orders", c -> {
                    var user = auth.identityAttribute(c);
                    c.setContentType("application/json");
                    c.print(Json.toString(orders.of(user.getLogin())));
                });
            }
        });
        group(new Router() {
            public void setup() {
                before(new Authenticated(auth));
                getPost("/tokens", () -> new Tokens(auth, tokens));
                // ... the other pages
            }
        });
    }
}
```

Create its table once with `tokens.install()`, like the tables of your users.

`TokenAuthenticated.token(c)` gives the token that a request arrived with, for
instance to note its id and its name with what was changed. An API that reads the body of a
request can limit it with `c.request().getBodyAsBytes(1_000_000)`, which returns
`null` when there's more.

A request without a valid token gets status 401, and one whose user doesn't
have the role of the `AuthConfig` gets 403. It's never redirected to a login
page, and the cookie of the pages isn't accepted. Keep these routes outside the
routers that have `Authenticated` or [`CsrfProtected`](CSRF-Protection) in
front, or [leave them out](CSRF-Protection#leaving-out-a-route).

A user needs a page to create tokens and to erase them. A token is only known
at the moment that it's created, because the database just stores a hash of it,
so this page shows it once:

```java
public class Tokens implements Element {
    final AuthConfig auth;
    final TokenManager tokens;

    public Tokens(AuthConfig auth, TokenManager tokens) {
        this.auth = auth;
        this.tokens = tokens;
    }

    public void process(Context c) {
        c.preventCaching();
        var t = c.template("tokens");
        var user = auth.identityAttribute(c);
        var userId = user.getAttributes().getUserId();

        if (c.method() == RequestMethod.POST) {
            if (c.hasParameterValue("erase")) {
                tokens.eraseToken(userId, c.parameter("erase"));
            } else {
                var name = c.parameter("name", "").trim();
                if (name.isEmpty() || name.length() > TokenManager.MAX_NAME_LENGTH) {
                    t.setBlock("message", "wrongName");
                } else {
                    t.setValueEncoded("token", tokens.createToken(user, name, Duration.ofDays(90)));
                    t.setBlock("message", "created");
                }
            }
        }

        tokens.listTokens(userId, token -> {
            t.setValueEncoded("id", token.id());
            t.setValueEncoded("name", token.name());
            t.setValueEncoded("expires", token.expires() == null ? "never" : token.expires().toString());
            t.setValueEncoded("used", token.lastUsed() == null ? "never" : token.lastUsed().toString());
            t.appendBlock("tokens", "token");
            return true;
        });
        c.print(t);
    }
}
```

This is its template, `tokens.html`:

```html
<!--v message--><!--/v-->
<!--b created--><p>Copy your token now, it isn't shown again: <code><!--v token/--></code></p><!--/b-->
<!--b wrongName--><p>A name has 1 to 100 characters.</p><!--/b-->

<ul>
<!--v tokens--><!--/v-->
<!--b token-->
  <li>
    <!--v name/-->, expires <!--v expires/-->, last used <!--v used/-->
    <form name="erase" action="{{v route:action:/}}" method="post">
      <!--v route:inputs:/-->
      <button name="erase" value="{{v id/}}">Erase</button>
    </form>
  </li>
<!--/b-->
</ul>

<form name="create" action="{{v route:action:/}}" method="post">
  <!--v route:inputs:/-->
  <input name="name" maxlength="100" placeholder="What it's for">
  <button>Create a token</button>
</form>
```

Leave the duration `null` for a token that never expires. The moment that a token
was last used is stored once an hour, so it can be that much too early.

When you remove a user, erase their logins and their tokens afterwards, and do
the same when a password is changed because somebody else may know it. Logging
out or changing a password doesn't affect tokens by itself:

```java
validator.getSessionManager().eraseUserSessions(userId);
validator.getRememberManager().eraseUserRememberIds(userId);
tokens.eraseUserTokens(userId);
```

The id of a removed user can be given to a new one, so also remove or change
what your own tables have for it.

## Refusing some users

A user who's blocked, or who hasn't confirmed their address, has to be refused
by the [session validator](Authentication-Sessions#session-validation). It has a
method for logins and one for tokens:

```java
public class ShopValidator extends BasicSessionValidator<DatabaseUsers, DatabaseSessions, DatabaseRemember> {
    public ShopValidator(Datasource datasource) {
        setCredentialsManager(DatabaseUsersFactory.instance(datasource));
        setSessionManager(DatabaseSessionsFactory.instance(datasource));
        setRememberManager(DatabaseRememberFactory.instance(datasource));
    }

    public int validateSession(String authId, String authData, SessionAttributes attributes)
    throws SessionValidatorException {
        var result = super.validateSession(authId, authData, attributes);
        if (isAccessAuthorized(result) && isBlocked(getSessionManager().getSessionUserId(authId))) {
            return SESSION_INVALID;
        }
        return result;
    }

    public boolean isUserAuthorized(long userId, String role) {
        return !isBlocked(userId) && super.isUserAuthorized(userId, role);
    }

    private boolean isBlocked(long userId) {
        // ... look it up in your own table
    }
}
```

Both are asked for each request, so blocking somebody works at once.
`TokenAuthenticated` refuses to start with a validator of your own that doesn't
have `isUserAuthorized`.

Such a user can still fill in the login form with the right password, and then
gets it back with an error. Override `sessionCreationError` in your login
element to add your own.

> **NOTE:** tokens are available as of RIFE2 v1.11.

---

*Next learn more about [Workflow Continuations](Workflow-Continuations)*