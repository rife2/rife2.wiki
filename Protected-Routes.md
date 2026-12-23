RIFE2 offers a collection of [elements](Elements) that provide typical user
login, authentication, identification and logout features.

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

---

*Next learn more about [Workflow Continuations](Workflow-Continuations)*