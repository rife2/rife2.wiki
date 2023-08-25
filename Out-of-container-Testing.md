RIFE2 web applications can be fully tested outside a servlet container. This
offers much more flexibility and makes it possible to assert conditions based
on the site structure, routing and the templates that have been used.
To provide HTML parsing and DOM manipulation, RIFE2 relies on [jsoup](https://jsoup.org).

## Update your Gradle or [bld](https://rife2.com/bld) project for testing

In order to use all the RIFE2 testing features, you might want to add jsoup as
a test dependency to your project.

### Gradle

- Edit `app/build.gradle.kts` and add the jsoup dependency:


```kotlin
dependencies {
    // ...
    testImplementation("org.jsoup:jsoup:1.16.1")
    // ...
}
```

### bld

- Edit `src/bld/java/hello/AppBuild.java` and add the jsoup dependency:

```java
scope(provided)
    .include(dependency("org.jsoup", "jsoup", version(1,16,1)))

```

To test your web application, you need to have an instance of a `Site` that
contains the routes that you want to test. Typically, this will be exactly the
same site as the one that is set up for your real web application. All you need
to do is to pass it into a `MockConversation`.

Let's test our first Hello World [example](Getting-Started) with JUnit 5.

Edit `src/test/java/hello/AppTest.java` and replace it with:

```java
package hello;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

import rife.test.MockConversation;

class HelloTest {
    @Test void verifyHelloWorld() {
        var m = new MockConversation(new AppSite());
        assertEquals("Hello Wold", m.doRequest("/hello").getText());
    }
}
```

Now run the test with Gradle:

`./gradlew clean test`

or bld:

`./bld clean test`

You'll see something like:

```
> Task :app:test FAILED

HelloTest > verifyHelloWorld() FAILED
    org.opentest4j.AssertionFailedError at AppTest.java:11

1 test completed, 1 failed

FAILURE: Build failed with an exception.
```

It turns out we had a typo in the test assertion, let's fix that:

```java
        // ...
        assertEquals("Hello World", m.doRequest("/hello").getText());
        // ...
```

Now when you run your testsuite again:

`./gradlew clean test`

or

`./bld clean test`

You'll see something like:

```
BUILD SUCCESSFUL
```

Hurray!!!

## Parse HTML during testing

Thanks to jsoup, it's possible to parse the response text and navigate its
structure. This allows for browser-like interaction including following links,
filling out and submitting forms, uploading files, and much more.

As an example, let's test our earlier [type-safe links](Site) site:

```java
class HelloTest {
    @Test void verifyHelloLink() {
        var m = new MockConversation(new AppSite());
        assertEquals("Hello World", m.doRequest("/link")
            .getParsedHtml().getLinkWithText("Hello")
            .follow().getText());
    }
}
```

## Leverage RIFE2's templates for testing

Finally, if you're using RIFE2's [templates](Bidirectional-Templates), it might
not even be necessary to parse HTML because you can directly check the
printed template's values, structure and content.

Let's test the behavior of the first template example from the
[next section](Bidirectional-Templates):

```java
class HelloTest {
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

---

*Next learn more about [Hierarchical Properties](Hierarchical-Properties)*