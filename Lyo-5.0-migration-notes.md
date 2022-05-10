**Why did Lyo drop Jena 3.x support?**

Becase Jena published an RDF/XML related CVE was published for Jena that we deem quite relevant for Lyo users. Andrew from Eclipse Lyo engaged with Jena developers to help backporting the CVE patch from 4.x to 3.17.0 to produce 3.17.1 but Jena developers decided that they don't have time to focus on maintaining two branches of Jena.

**Why did Lyo drop JDK 8?**

Because Jena dropped JDK 8 support. They did this for 2 reasons mainly:

1. Use the new JSON-LD library that adds JSON-LD 1.1 support, which is written from scratch in Java 11.
2. Switch from Apache HttpClient to the [new java.net.HTTP client](https://www.baeldung.com/java-9-http-client). **Lyo 5.x does not change the underlying implementation in the Lyo client compared to 4.x. We still rely on the JAX-RS 2.0 client interface and in most cases it will use Apache HttpClient 4.x behind the scenes.**

**Why did Lyo update Jersey?**

- Because the old Jersey has a CVE (XML-related, which may impact RDF/XML processing in Lyo).
- Because the old Swagger/OpenAPI libraries have a CVE and the fix is in the version that is incompatible with the old version of Jersey.

**Why should I upgrade to the new versions of Lyo?**

1. **Lyo 5.0 addresses ⚠️ [CVE-2021-41042](https://nvd.nist.gov/vuln/detail/CVE-2021-41042)** as well as CVEs in Jena (RDF/XML-related) and Jersey.
2. Lyo 4.1 added oslc-ui library for easier support of OSLC Delegated UIs.
3. Lyo 4.0 allows you to migrate from Apache Wink to any JAX-RS 2.0 compatible framework, e.g. Jersey 2.x. Wink is abandoned since 2015. *There was no Lyo 3.0 release because of (a) abandoning a 3.0.0-SNAPSHOT "branch" and (b) to avoid confusion with OSLC 3 spec effort.*
4. Lyo 2.4 added JSON-LD support for content negotiation.
5. Lyo 2.3 added Lyo Validation that supports OSLC Constraints (Shapes) and SHACL Shapes.
6. Lyo 2.2 added Lyo Store, an Object-Graph Mapper allowing you to easily persist Lyo POJOs in a SPARQL-accessible triplestore. It also includes most features added in 3.0.0-SNAPSHOT except anything that would break OSLC 2 compatibility (back in the day when OSLC 3 spec draft had incompatible changes, OSLC 3.0 OASIS Standard is backwards compatible with OSLC 2).
7. Lyo 2.1.2 was the first stable build produced by the new Lyo leadership in 2016 after the project was mostly dormant since 2013. It also includes conservative bugfixes from 3.0.0-SNAPSHOT.

**Do you support Tomcat 10 and/or Jakarta EE?**

No, [Tomcat 10 removes support for JavaEE](https://tomcat.apache.org/whichversion.html) / JakartaEE 8 and JAX-RS 2.0 and adds support for JakartaEE 9 and JAX-RS 3.0. Ubuntu 22.04 LTS does not seem to pick Tomcat 10 up in the default repositories and we will keep releasing JavaEE based libraries until JakartaEE 9+ support becomes necessary (which will most likely be coupled to the Jersey 3.x migration when 2.x becomes EOL).

Also see [JavaEE / JakartaEE support table for Eclipse Jetty](https://www.eclipse.org/jetty/#midcolumn).

**Can you make releases to the old versions of Lyo?**

In theory, yes (but not for Lyo Designer). I am quite against feature releases but bugfixes/CVEs should be perfectly fine for new patch releases. Since 4.0.0, Lyo is developed in a single repo (monorepo) and it will be easier to make them. For 2.x, a new branch without an "ancestor" will need to be created (with the `--orphan` flag) and the monorepo structure and build configs will need to be updated to match 5.x, but it's doable (we are NOT going to un-archive the old repos as per agreement with Eclipse).

Potential candidate branches:

- `maint-4.1` for JDK 8 / **Jena 3** / JAX-RS 2.0 users.
- `maint-2.4` for JDK 8 / Jena 3 / **JAX-RS 1.1** users.
- `maint-2.2` for JDK 8 / **Jena 2** / JAX-RS 1.1 users.
- `maint-2.1` for **JDK 7** / Jena 2 / JAX-RS 1.1 users

For those releases to happen, there needs to be:

1. Enough demand.
2. Someone providing patches (or funding to someone who will produce the patches). One example is Wink, seems like IBM [forked Wink 1.1 and provides security](https://www.ibm.com/docs/en/was/9.0.5?topic=services-overview-jax-rs) updates for it to this day. If they are happy to open-source the Wink patches they made, we may consider another 2.x patch release

This is because release engineering work would take a long time and will distract us from Lyo 5.x development, so there should be a good reason for that.


