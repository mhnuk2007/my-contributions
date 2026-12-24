# Open-Source Contributions — Mohan Lal

Upstream open-source contributions by [@mhnuk2007](https://github.com/mhnuk2007),
Java Backend Engineer working with Spring Boot and Jakarta EE.

**As of 25 December 2026:** 29 upstream pull requests authored outside my own
account — **21 merged** (19 in Eclipse, Jakarta EE and Spring-ecosystem
projects), **5 open**, 3 closed unmerged. Counts are date-stamped because
they change as open pull requests land. Every entry below links to the
upstream pull request so the status can be verified directly.

- GitHub profile: https://github.com/mhnuk2007
- Portfolio: https://mhnuk2007.tech/
- LinkedIn: https://www.linkedin.com/in/mhnuk2007/

This page lists upstream work only. Activity in my own repositories is not
counted here. Where the same change was applied to two release branches,
both pull requests are linked but described as one body of work.

## Merged

### Eclipse GlassFish

- [#26323 — Add Jakarta NoSQL TCK runner](https://github.com/eclipse-ee4j/glassfish/pull/26323)
  — new `appserver/tests/tck/nosql` module running all 19 Jakarta NoSQL TCK
  v1.0.1 suites (112 tests, passing) against embedded GlassFish via
  Arquillian with MongoDB Testcontainers, plus `jnosql-integration` fixes
  (record-entity constructor builders, SPI registrations, OSGi dynamic
  imports) that the tests exposed.
- [#26218 — Add MongoDB Jakarta Data repository smoke test](https://github.com/eclipse-ee4j/glassfish/pull/26218)
  — end-to-end Jakarta Data `@Repository` over Jakarta NoSQL/MongoDB test
  deployed to GlassFish; credited by name in the
  [GlassFish 8.0.5 release notes](https://github.com/eclipse-ee4j/glassfish/releases/tag/8.0.5).

### Eclipse JNoSQL

- ServiceLoader/classloader fix and `ServiceDiscovery` utility — one body
  of work across
  [#765](https://github.com/eclipse-jnosql/jnosql/pull/765) /
  [#768](https://github.com/eclipse-jnosql/jnosql/pull/768) (TCCL-first
  `ConstructorBuilder` lookup, fixing intermittent
  `NoSQLException` in reactive Quarkus/Vert.x apps),
  [#769](https://github.com/eclipse-jnosql/jnosql/pull/769) (generalized
  reusable `ServiceDiscovery` utility adopted across modules), and
  [#780](https://github.com/eclipse-jnosql/jnosql/pull/780) /
  [#784](https://github.com/eclipse-jnosql/jnosql/pull/784) (migrating the
  remaining consumers on both branches).
- [#764 — Add CompletionStage repository return support](https://github.com/eclipse-jnosql/jnosql/pull/764)
  — new `RepositoryReturn` SPI implementation unwrapping
  `CompletionStage<T>` / `List` / `Optional` / `Page` return types.
  Execution remains synchronous by design; this is a return-type contract,
  not asynchronous execution.
- [#773 — Update NOTICE EPL reference to 2.0](https://github.com/eclipse-jnosql/jnosql/pull/773)
  — one-line license-notice correction.

### Eclipse JNoSQL Extensions

- [#209 — Fix Page totalElements access outside transaction](https://github.com/eclipse-jnosql/jnosql-extensions/pull/209)
  — eagerly evaluate `Page.totalElements()` while the auto-created
  transaction is still active; regression test included.
  [#210](https://github.com/eclipse-jnosql/jnosql-extensions/pull/210) is
  the test-only port to `main`.

### Jakarta Data

- QueryOptions TCK series — specification-compatibility tests verifying
  `@QueryOptions(flush = QueryFlushMode.FLUSH)` is honoured on every
  repository method type:
  [#1561](https://github.com/jakartaee/data/pull/1561) (`@JakartaQuery`),
  [#1567](https://github.com/jakartaee/data/pull/1567) (`@Find`, `@Query`,
  native query),
  [#1640](https://github.com/jakartaee/data/pull/1640) (`@Delete`,
  completing the series).
- [#1556 — Add TCK coverage for exceptional async completion](https://github.com/jakartaee/data/pull/1556)
  — verifies an async `@Insert` with a duplicate ID completes the returned
  `CompletionStage` exceptionally with `EntityExistsException` as cause.

### Jakarta Persistence

- [#1221 — Expand TCK coverage for Java records as embeddables](https://github.com/jakartaee/persistence/pull/1221)
  — JPQL navigation/projection/parameter binding through record
  `@Embeddable`s, record-immutability update semantics, and JPQL over
  record composite keys (`@EmbeddedId` / `@IdClass`).

### Jakarta Agentic AI

- [#66 — Publish Agentic AI API as an OSGi bundle](https://github.com/jakartaee/agentic-ai/pull/66)
  — Bnd-generated OSGi metadata for the API JAR while keeping the JPMS
  module intact.
- [#59 — Add JSR 354 MonetaryAmount to BankTransaction](https://github.com/jakartaee/agentic-ai/pull/59)
  — example-code improvement using the Money API.

### Other merged

- [sdlc-pro/spring-lens#270 — Add BeanDefinitionSummary model](https://github.com/sdlc-pro/spring-lens/pull/270)
  — immutable record model with `LoadingMode` enum, validation, defensive
  copying, and unit tests.
- sync-different/alt-core
  [#26](https://github.com/sync-different/alt-core/pull/26) and
  [#27](https://github.com/sync-different/alt-core/pull/27) — two minor
  fixes outside the Java ecosystem.

## Open (under review, not yet accepted)

- [eclipse-ee4j/glassfish#26349](https://github.com/eclipse-ee4j/glassfish/pull/26349)
  — recover `JarResource` from a closed `JarFile` after idle JAR close;
  production concurrency fix with lock-free healthy path and
  double-checked refresh.
- [OpenLiberty/open-liberty#36370](https://github.com/OpenLiberty/open-liberty/pull/36370)
  — fix `NullPointerException` in `InMemoryUrlStreamHandler` during
  persistence-unit initialization (issue
  [#35697](https://github.com/OpenLiberty/open-liberty/issues/35697), also
  authored by me).
- [jakartaee/servlet#1124](https://github.com/jakartaee/servlet/pull/1124)
  — truncate `getLastModified()` to seconds in the `If-Modified-Since`
  check so conditional GET returns 304 correctly.
- [eclipse-ee4j/conatia#4](https://github.com/eclipse-ee4j/conatia/pull/4)
  — fix duplicate registration of overridden generic `@Action` methods
  (issue [#3](https://github.com/eclipse-ee4j/conatia/issues/3), also
  authored by me).
- [eclipse-ee4j/glassfish-maven-embedded-plugin#194](https://github.com/eclipse-ee4j/glassfish-maven-embedded-plugin/pull/194)
  — forward plugin dependencies (e.g. JDBC drivers) to the forked
  GlassFish JVM classpath.

## Closed unmerged

Listed for completeness; none of these is merged work.

- eclipse-jnosql/jnosql
  [#746](https://github.com/eclipse-jnosql/jnosql/pull/746) and
  [#747](https://github.com/eclipse-jnosql/jnosql/pull/747) — first
  attempts at the classloader fix; maintainer feedback on the approach led
  to the TCCL-first design merged in #765/#768.
- [nasa/ziggy#6](https://github.com/nasa/ziggy/pull/6) — closed unmerged;
  the maintainer incorporated the patch upstream in their own commit.

## Specification discussion and review (not code contributions)

Separate from the pull requests above; no code or specification text of
mine was adopted through these threads.

- [jakartaee/persistence#1181](https://github.com/jakartaee/persistence/issues/1181)
  — analysis of lock modes with the persistence-context-less `EntityAgent`
  model; the specification lead agreed with the analysis and the issue was
  resolved by other contributors' documentation changes and tests.
- [jakartaee/data#1618](https://github.com/jakartaee/data/issues/1618) —
  proposed draft text for Jakarta Data specification Section 6.4
  (Jakarta Persistence integration); awaiting maintainer response, not
  adopted.
- [jakartaee/persistence#1249](https://github.com/jakartaee/persistence/pull/1249)
  — substantive technical review of cache retrieve/store mode TCK tests,
  backed by local reproduction runs on Hibernate and EclipseLink.

## Method

Counts come from GitHub search for pull requests authored by `mhnuk2007`
outside repositories owned by `mhnuk2007`
(`author:mhnuk2007 is:pr -user:mhnuk2007`), classified by merged / open /
closed-unmerged status, last verified 25 December 2026. Association on all
upstream projects is contributor; no committer or maintainer status is
claimed.
