RIFE2 web applications can be fully tested outside a servlet container. This
offers much more flexibility and makes it possible to assert conditions based
on the site structure, routing and the templates that have been used.
To provide HTML parsing and DOM manipulation, RIFE2 relies on [jsoup](https://jsoup.org).

## Update your [bld](https://rife2.com/bld) or Gradle project for testing

In order to use all the RIFE2 testing features, you might want to add jsoup as
a test dependency to your project.

### Bld

A project created with `bld create-rife2` already has jsoup in its test scope.
For an older project:

- Edit `src/bld/java/hello/AppBuild.java` and add the jsoup dependency:

```java
scope(test)
    .include(dependency("org.jsoup", "jsoup", version(1,23,2)))

```

### Gradle

- Edit `app/build.gradle.kts` and add the jsoup dependency:

```kotlin
dependencies {
    // ...
    testImplementation("org.jsoup:jsoup:1.23.2")
    // ...
}
```

To test your web application, you need to have an instance of a `Site` that
contains the routes that you want to test. Typically, this will be exactly the
same site as the one that is set up for your real web application. All you need
to do is to pass it into a `MockConversation`.

Let's test our first Hello World [example](Getting-Started) with JUnit.

Edit `src/test/java/hello/AppTest.java` and replace it with:

```java
package hello;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

import rife.test.MockConversation;

class AppTest {
    @Test void verifyHelloWorld() {
        var m = new MockConversation(new AppSite());
        assertEquals("Hello Wold", m.doRequest("/hello").getText());
    }
}
```

> **TIP** : You can find many more [testing examples](https://github.com/rife2/rife2/blob/main/examples/test/java/rife/examples/HelloTest.java) in the RIFE2 GitHub repository.

Now run the test with `bld`:

`./bld clean test`

or gradle:

`./gradlew clean test`

You'll see something like:

```
Test plan execution started. Number of static tests: 1
╷
├─ JUnit Jupiter
│  ├─ AppTest
│  │  ├─ verifyHelloWorld()
│  │  │       tags: []
│  │  │   uniqueId: [engine:junit-jupiter]/[class:hello.AppTest]/[method:verifyHelloWorld()]
│  │  │     parent: [engine:junit-jupiter]/[class:hello.AppTest]
│  │  │     source: MethodSource [className = 'hello.AppTest', methodName = 'verifyHelloWorld', methodParameterTypes = '']
│  │  │     caught: org.opentest4j.AssertionFailedError: expected: <Hello Wold> but was: <Hello World>
│  │  │                 at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
│  │  │                 at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
│  │  │                 at org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
│  │  │                 at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
│  │  │                 at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
│  │  │                 at org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1141)
│  │  │                 at hello.AppTest.verifyHelloWorld(AppTest.java:11)
│  │  │                 at java.base/java.lang.reflect.Method.invoke(Method.java:580)
│  │  │                 at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
│  │  │                 at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
│  │  │   duration: 33 ms
│  │  │     status: ✘ FAILED
│  └─ AppTest finished after 42 ms.
└─ JUnit Jupiter finished after 51 ms.
Test plan execution finished. Number of all tests: 1

Test run finished after 64 ms
[         2 containers found      ]
[         0 containers skipped    ]
[         2 containers started    ]
[         0 containers aborted    ]
[         2 containers successful ]
[         0 containers failed     ]
[         1 tests found           ]
[         0 tests skipped         ]
[         1 tests started         ]
[         0 tests aborted         ]
[         0 tests successful      ]
[         1 tests failed          ]
```

It turns out we had a typo in the test assertion, let's fix that:

```java
        // ...
        assertEquals("Hello World", m.doRequest("/hello").getText());
        // ...
```

Now when you run your testsuite again:

`./bld clean test`

or

`./gradlew clean test`

You'll see something like:

```
Test plan execution started. Number of static tests: 1
╷
├─ JUnit Jupiter
│  ├─ AppTest
│  │  ├─ verifyHelloWorld()
│  │  │       tags: []
│  │  │   uniqueId: [engine:junit-jupiter]/[class:hello.AppTest]/[method:verifyHelloWorld()]
│  │  │     parent: [engine:junit-jupiter]/[class:hello.AppTest]
│  │  │     source: MethodSource [className = 'hello.AppTest', methodName = 'verifyHelloWorld', methodParameterTypes = '']
│  │  │   duration: 29 ms
│  │  │     status: ✔ SUCCESSFUL
│  └─ AppTest finished after 38 ms.
└─ JUnit Jupiter finished after 46 ms.
Test plan execution finished. Number of all tests: 1

Test run finished after 60 ms
[         2 containers found      ]
[         0 containers skipped    ]
[         2 containers started    ]
[         0 containers aborted    ]
[         2 containers successful ]
[         0 containers failed     ]
[         1 tests found           ]
[         0 tests skipped         ]
[         1 tests started         ]
[         0 tests aborted         ]
[         1 tests successful      ]
[         0 tests failed          ]
```

Hurray!!!

## Parse HTML during testing

Thanks to jsoup, it's possible to parse the response text and navigate its
structure. This allows for browser-like interaction including following links,
filling out and submitting forms, uploading files, and much more.

As an example, let's test our earlier [type-safe links](Site) site:

```java
class AppTest {
    @Test void verifyHelloLink() {
        var m = new MockConversation(new AppSite());
        assertEquals("Hello World", m.doRequest("/link")
            .getParsedHtml().getLinkWithText("Hello")
            .follow().getText());
    }
}
```

## Cookies in tests

`MockConversation` keeps the cookies that its responses set, and sends them
with the next requests, like a browser does. When one response sets the same
cookie twice, a servlet container sends two `Set-Cookie` headers and the
browser keeps the last one, while `MockResponse.getNewCookies()` only holds
the last one. So a test can't tell that a request set a cookie twice.

## Leverage RIFE2's templates for testing

Finally, if you're using RIFE2's [templates](Bidirectional-Templates), it might
not even be necessary to parse HTML because you can directly check the
printed template's values, structure and content.

Let's test the behavior of the first template example from the
[Bidirectional Templates](Bidirectional-Templates) section:

```java
class AppTest {
    @Test void verifyHelloLink() {
        var m = new MockConversation(new AppSite());
        var t = m.doRequest("/link").getTemplate();
        var link = t.getValue("route:hello");
        assertEquals("Hello World", m.doRequest(link).getText());
    }
}
```

Since RIFE2's templates can be used for [other text content](Template-Types),
like JSON and XML, being able to access the template instance directly in a
test, can make it very easy to test REST service APIs.

## Setting up with properties

A conversation sets up its site as soon as it's created, so values added
to `properties()` afterwards aren't visible when `setup()` runs. A site that
configures itself from [properties](Hierarchical-Properties) in `setup()`
can be given them when the conversation is created instead:

```java
class AppTest {
    @Test void verifyProxy() {
        var properties = new HierarchicalProperties()
            .put("app.proxyRootUrl", "https://example.com");
        var m = new MockConversation(new AppSite(), properties);
        // ...
    }
}
```

RIFE2 will use these properties as they are. Since they have no parent here,
the Java system properties and environment variables aren't visible to the
site, which keeps the test independent of how the JVM was started. You can add
`.parent(HierarchicalProperties.createSystemInstance())` to include them.

> **NOTE:** This constructor is available as of RIFE2 v1.11.

## Restoring the configuration

`RifeConfig` is one configuration for the whole JVM. When a test changes it,
or runs a site whose `setup()` does, like with
`RifeConfig.engine().setProxyRootUrl()`, the change stays in place for the
tests that run after it. Save the configuration first, and it's restored when
the try-with-resources block ends, also when the test fails:

```java
class AppTest {
    @Test void verifyProxy() {
        try (var saved = RifeConfig.instance().save()) {
            RifeConfig.engine().setProxyRootUrl("https://example.com");
            var m = new MockConversation(new AppSite());
            // ...
        }
    }
}
```

`RifeConfig.instance().withSaved(() -> ...)` does the same for the code in a
lambda. For every test of a class, call `save()` in a `@BeforeEach` method and
`close()` on the result in an `@AfterEach` method.

Only the settings are restored, not what was already built from them, like
templates that were compiled. Tests that run in parallel in the same JVM still
share the configuration, so keep the tests that change it sequential.

> **NOTE:** Saving the configuration is available as of RIFE2 v1.11.

## Tearing down the site

When your site holds on to resources, like a [scheduler](Scheduler), an
executor or an [SSE broadcaster](Server-Sent-Events), you release them in
the `destroy()` method of your router, which RIFE2 calls when the web
application shuts down. A conversation can do that too, which releases
those resources between tests, and also lets you test the shutdown itself:

```java
class AppTest {
    @Test void verifyClock() {
        try (var m = new MockConversation(new ClockSite())) {
            assertTrue(m.doRequest("/").getText().contains("<svg"));
        }
    }
}
```

`MockConversation` is `AutoCloseable`, so a try-with-resources block will
call `destroy()` on the site and on all its grouped routers when it ends,
and you can also call `destroy()` yourself. Destroying a conversation more
than once won't do anything more.

The active `Datasource` and `Scheduler` instances are deliberately not
closed and stopped, unlike when a web application shuts down in a servlet
container, since they're shared by the whole JVM and other tests can still
be using them.

---

*Next learn more about [Site Runner](Site-Runner)*