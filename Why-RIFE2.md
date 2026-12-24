A frequently asked question is: "Why choose RIFE2 over other popular frameworks"?

The short answer is that *RIFE2 is different*, it's designed to create web
applications quickly with small teams. It has challenged and will always
challenge the status-quo. It's not meant to replace enterprise-level frameworks
like Spring or JEE, though I've used it for enterprise applications. RIFE2
leverages the power of the Java platform for web applications that you'd usually
write with scripting languages. Productivity and maintainability is key, and
you'll find that you get 90% of the work done for 10% of the effort, and can
still integrate with other Java libraries and frameworks where you need it.

RIFE2 has features that after 20 years still can't be found elsewhere:  
[web continuations](Continuations), [bidirectional template engine](Bidirectional-Templates),
[bean-centric metadata system](Constraints), [full-stack](Home) without
dependencies, metadata-driven [SQL query builders](Query-Builders), 
[content management framework](Content-Management-Framework),
[full localization support](Filtered-Template-Tags), [resource abstraction](Resource-Abstraction),
persisted cron-like [scheduler](Scheduler), continuations-based
[workflow engine](Work-Coordination). They have stood the test of time, and
RIFE2 has learned from decades of experience and improves on them in many ways.

RIFE2 also has features that have been adopted by others, but that usually lack
the convenience of the tight integration throughout a full-stack.

For instance: [out-of-container tests](Out-of-container-Testing) can analyze the
structure of the resulting templates without having to parse HTML, the
[authentication](Protected-Routes) system is built from all the other pieces of
the full-stack and seamlessly integrates into your web application,
[URLs are generated](Site) from the configuration you created without the risk
of becoming stale, the logic-less templates are really purely content driven and
can generate [any text-based format](Template-Types) (JSON, XML, HTML, SVG,
SQL), ... and much more.

The newer parts of the framework follow the same pattern.
[Server-sent events](Server-Sent-Events) are bridged into the
[generic query manager](Generic-Query-Manager) and the
[workflow engine](Work-Coordination), so saving a bean anywhere in the
application updates the list in every connected browser, and
[CSRF protection](CSRF-Protection) reuses the route tags that already generate
your form inputs, so an existing form carries the token without a template
change.

RIFE2 keeps pace with modern Java too. On Java 21 and later, the embedded Jetty
server runs every request on its own virtual thread with no configuration, so
ordinary blocking code can scale to many concurrent I/O-bound requests, and
[continuations](Continuations) and the [workflow engine](Work-Coordination)
extend that same sequential model across requests. Because everything is plain,
type-safe Java with no hidden XML, YAML or reflection, the compiler and an AI
coding assistant both read your application's structure straight from the
source, and [bld](https://rife2.com/bld) can expose your build commands to
agents over the [Model Context Protocol](https://modelcontextprotocol.io).

*RIFE2 is the red pill*, ready to show you how deep the rabbit hole can go, if
you're up for it!

---

*Next learn more about [What does RIFE stand for?](RIFE-Acronym)*