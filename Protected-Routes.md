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
                logout = get("/logout", new Logout(config, TemplateFactory.HTML.get("HelloLogout")));
            }
        });

        config.loginRoute(login).landingRoute(landing);
    }
    // ... main
}
```

> **NOTE:** The `landing` and `logout` fields belong to the site, even though
> their routes are registered in the group. A `route:` tag in a template that
> these routes print is looked up in the group router, so refer to the fields
> with an absolute path, like `<a href="{{v route:.logout/}}">`. A tag that can't be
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
                .password("SHA:HN1CttNGdVN90QMCSJLYWCgNfCM=")) // testPassword1
            .addUser("testUser2", new RoleUserAttributes()
                .password("SHA:urlTD8iRgLJuY6il1vRTXDdhSIo=")  // testPassword2
                .roles("admin", "editor"))
            .setPasswordEncryptor(StringEncryptor.SHA);
    }
    // ... main
}
```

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

---

*Next learn more about [Workflow Continuations](Workflow-Continuations)*