RIFE2 web applications can be fully tested outside a servlet container. This
offers much more flexibility and makes it possible to assert conditions based
on the site structure, routing and the templates that have been used.
To provide HTML parsing and DOM manipulation, RIFE2 relies on [jsoup](https://jsoup.org).

In order to use all the RIFE2 testing features, you might want to add jsoup as
a test dependency to your project:

```kotlin
dependencies {
    // ...
    testImplementation("org.jsoup:jsoup:1.15.3")
    testImplementation("org.junit.jupiter:junit-jupiter:5.8.2")
    // ...
}
```

To test your web application, you need to have an instance of a `Site` that
contains the routes that you want to test. Typically, this will be exactly the
same site as the one that is set up for your real web application. All you need
to do is to pass it into a `MockConversation`.

Let's test our first Hello World [example](Getting-Started) with JUnit 5:

```java
class HelloTest {
    @Test void verifyHelloWorld() {
        var m = new MockConversation(new App());
        assertEquals("Hello World", m.doRequest("/hello").getText());
    }
}
```

As another example, let's test our earlier [type-safe links](Site) site:

```java
class HelloTest {
    @Test void verifyHelloLink() {
        var m = new MockConversation(new App());
        assertEquals("Hello World", m.doRequest("/link")
            .getParsedHtml().getLinkWithText("Hello")
            .follow().getText());
    }
}
```

Finally, if you're using RIFE2's [templates](Bidirectional-Templates), it might
not even be necessary to parse HTML because you can directly check the
printed template's values, structure and content.

Let's test the behavior of the first template example from the
[next section](Bidirectional-Templates):

```java
class HelloTest {
    @Test void verifyHelloLink() {
        var m = new MockConversation(new App());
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

*Next learn more about [Bidirectional Templates](Bidirectional-Templates)*