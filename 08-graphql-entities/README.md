---
name: "GraphQL & Entity Frameworks (DDD) Mastery"
description: "Deep research on GraphQL-backed entity systems, ORM/entity frameworks (Ent, Prisma, Hasura), and domain-driven design — for the Meta data platform migration role"
---

# GraphQL & Entity Frameworks (Domain-Driven Design) Mastery

Deep research on **GraphQL-backed entity systems and domain-driven data platforms** — the exact phrase from the Meta Software Engineer job posting describing the strategic migration off Salesforce onto an internal entity-modeled framework. This chapter covers GraphQL fundamentals, entity frameworks (with heavy focus on **Meta's own open-source Ent**), Domain-Driven Design (Evans, Vernon), production entity-platform writeups (TAO, Netflix, Shopify, Airbnb, LinkedIn, Uber), and how GraphQL composes with DDD via federation, CQRS, and subscriptions.

## 📚 Books & Free PDFs

- [Domain-Driven Design Reference — Eric Evans (free PDF, CC-BY 4.0)](https://www.domainlanguage.com/ddd/reference/) ⭐⭐⭐⭐⭐
- [Domain-Driven Design: Tackling Complexity in the Heart of Software — Eric Evans, 2003 (the "Blue Book")](https://www.domainlanguage.com/books/ddd-book/) ⭐⭐⭐⭐⭐
- [Implementing Domain-Driven Design — Vaughn Vernon, 2013 (the "Red Book", IDDD)](https://www.amazon.com/Implementing-Domain-Driven-Design-Vaughn-Vernon/dp/0321834577) ⭐⭐⭐⭐⭐
- [Exploring CQRS and Event Sourcing — Microsoft patterns & practices, free PDF, foreword by Greg Young](https://download.microsoft.com/download/e/a/8/ea8c6e1f-01d8-43ba-992b-35cfcaa4fae3/cqrs_journey_guide.pdf) ⭐⭐⭐⭐
- [Getting Started With DDD When Surrounded By Legacy Systems — Eric Evans (free PDF)](https://www.domainlanguage.com/wp-content/uploads/2016/04/GettingStartedWithDDDWhenSurroundedByLegacySystemsV1.pdf) ⭐⭐⭐⭐⭐
- [Domain-Driven Design Distilled — Vaughn Vernon, 2016](https://www.oreilly.com/library/view/domain-driven-design-distilled/9780134434964/) ⭐⭐⭐⭐
- [Learning Domain-Driven Design — Vlad Khononov, O'Reilly 2021](https://www.oreilly.com/library/view/learning-domain-driven-design/9781098100124/) ⭐⭐⭐⭐
- [Introducing EventStorming — Alberto Brandolini (Leanpub)](https://leanpub.com/introducing_eventstorming) ⭐⭐⭐⭐
- [Patterns, Principles, and Practices of Domain-Driven Design — Scott Millett & Nick Tune](https://www.wiley.com/en-us/Patterns%2C+Principles%2C+and+Practices+of+Domain+Driven+Design-p-9781118714706) ⭐⭐⭐

## 🔌 GraphQL Fundamentals

- [GraphQL Specification — official spec (latest: September 2025)](https://spec.graphql.org/) ⭐⭐⭐⭐⭐
- [GraphQL Specification — September 2025 edition](https://spec.graphql.org/September2025/) ⭐⭐⭐⭐⭐
- [Announcing the September 2025 Edition of the GraphQL Specification](https://graphql.org/blog/2025-09-08-september-edition/) ⭐⭐⭐⭐
- [graphql/graphql-spec — Spec source on GitHub](https://github.com/graphql/graphql-spec) ⭐⭐⭐⭐
- [graphql/graphql-wg — GraphQL Working Group notes & RFCs](https://github.com/graphql/graphql-wg) ⭐⭐⭐⭐
- [GraphQL over HTTP — working draft spec](https://github.com/graphql/graphql-over-http) ⭐⭐⭐⭐
- [GraphQL Composite Schemas — working draft spec](https://github.com/graphql/composite-schemas-spec) ⭐⭐⭐⭐
- [GraphQL.org — official learn portal](https://graphql.org/learn/) ⭐⭐⭐⭐⭐
- [Schemas and Types — GraphQL.org](https://graphql.org/learn/schema/) ⭐⭐⭐⭐
- [Queries and Mutations — GraphQL.org](https://graphql.org/learn/queries/) ⭐⭐⭐⭐
- [Subscriptions — GraphQL.org](https://graphql.org/learn/subscriptions/) ⭐⭐⭐⭐
- [How To GraphQL — full-stack tutorial](https://www.howtographql.com/) ⭐⭐⭐⭐
- [Apollo GraphQL Documentation — Schema Basics](https://www.apollographql.com/docs/apollo-server/schema/schema) ⭐⭐⭐⭐
- [GraphQL Cursor Connections Specification (Relay-style pagination)](https://relay.dev/graphql/connections.htm) ⭐⭐⭐⭐⭐
- [Pagination — GraphQL.org](https://graphql.org/learn/pagination/) ⭐⭐⭐⭐
- [Solving the N+1 Problem with DataLoader — GraphQL.js docs](https://www.graphql-js.org/docs/n1-dataloader/) ⭐⭐⭐⭐⭐
- [Apollo: Handling the N+1 Problem](https://www.apollographql.com/docs/graphos/schema-design/guides/handling-n-plus-one) ⭐⭐⭐⭐
- [Persisted Queries — Apollo GraphOS](https://www.apollographql.com/docs/graphos/routing/security/persisted-queries) ⭐⭐⭐⭐
- [Automatic Persisted Queries — Apollo Server](https://www.apollographql.com/docs/apollo-server/performance/apq) ⭐⭐⭐
- [Schema-First vs Code-Only GraphQL — Apollo Blog](https://www.apollographql.com/blog/schema-first-vs-code-only-graphql) ⭐⭐⭐⭐
- [Code-first vs schema-first development in GraphQL — LogRocket](https://blog.logrocket.com/code-first-vs-schema-first-development-graphql/) ⭐⭐⭐
- [SDL or Code-first GraphQL Schemas? — Marc-André Giroux](https://xuorig.medium.com/sdl-or-code-first-graphql-schemas-16e7dbdab2f5) ⭐⭐⭐⭐
- [The Problems of "Schema-First" GraphQL Server Development — Prisma](https://www.prisma.io/blog/the-problems-of-schema-first-graphql-development-x1mn4cb0tyl3) ⭐⭐⭐

## 🧬 Entity Frameworks (Ent, Prisma, Hasura, PostGraphile, Drizzle, TypeORM)

> **Meta's Ent** is the closest open-source analog to the entity-modeled data platform this role builds. Start here.

- [entgo.io — official Ent documentation](https://entgo.io/) ⭐⭐⭐⭐⭐
- [ent/ent — Ent on GitHub (Meta's open-source entity framework for Go)](https://github.com/ent/ent) ⭐⭐⭐⭐⭐
- [Introducing ent — entgo.io launch blog post (2019)](https://entgo.io/blog/2019/10/03/introducing-ent/) ⭐⭐⭐⭐⭐
- [ELI5: Ent — Schema as Code in Go (Meta for Developers blog)](https://developers.facebook.com/blog/post/2021/04/26/eli5-ent-schema-as-code-go/) ⭐⭐⭐⭐⭐
- [The Ent Framework: Meta's Object-Relational Mapping — @Scale Conference talk](https://atscaleconference.com/videos/the-ent-framework-metas-object-relational-mapping/) ⭐⭐⭐⭐⭐
- [Facebook's Golang ORM Moves to the Linux Foundation — The New Stack](https://thenewstack.io/facebooks-golang-object-relational-mapper-moves-to-the-linux-foundation/) ⭐⭐⭐⭐
- [Ent + Relay Cursor Pagination (GraphQL) tutorial](https://entgo.io/docs/tutorial-todo-gql-paginate/) ⭐⭐⭐⭐
- [Prisma ORM — official docs](https://www.prisma.io/docs/orm) ⭐⭐⭐⭐⭐
- [Prisma Schema language reference](https://www.prisma.io/docs/orm/reference/prisma-schema-reference) ⭐⭐⭐⭐
- [Prisma — Data modeling guide](https://www.prisma.io/docs/orm/core-concepts/data-modeling) ⭐⭐⭐⭐
- [prisma/prisma — GitHub](https://github.com/prisma/prisma) ⭐⭐⭐⭐
- [Hasura GraphQL Engine docs (v2)](https://hasura.io/docs/2.0/index/) ⭐⭐⭐⭐
- [Hasura DDN — Data Delivery Network supergraph docs (v3)](https://hasura.io/docs/3.0/index/) ⭐⭐⭐⭐
- [Hasura Authorization model](https://hasura.io/docs/2.0/auth/authorization/index/) ⭐⭐⭐⭐
- [hasura/graphql-engine — GitHub](https://github.com/hasura/graphql-engine) ⭐⭐⭐⭐
- [PostGraphile — official docs](https://postgraphile.org/postgraphile/4/) ⭐⭐⭐⭐
- [PostGraphile v5 docs](https://www.graphile.org/postgraphile/) ⭐⭐⭐⭐
- [Drizzle ORM — schema declaration](https://orm.drizzle.team/docs/sql-schema-declaration) ⭐⭐⭐⭐
- [drizzle-team/drizzle-orm — GitHub](https://github.com/drizzle-team/drizzle-orm) ⭐⭐⭐⭐
- [TypeORM — Active Record vs Data Mapper](https://typeorm.io/docs/guides/active-record-data-mapper/) ⭐⭐⭐⭐
- [Hot Chocolate (ChilliCream, .NET) — schema definition](https://chillicream.com/docs/hotchocolate/v15/defining-a-schema/) ⭐⭐⭐
- [GraphQL Yoga — The Guild server](https://the-guild.dev/graphql/yoga-server) ⭐⭐⭐
- [GraphQL Mesh — The Guild gateway](https://the-guild.dev/graphql/mesh) ⭐⭐⭐

## 🏛️ Domain-Driven Design (DDD)

- [DDD Reference (free official PDF) — Eric Evans](https://www.domainlanguage.com/ddd/reference/) ⭐⭐⭐⭐⭐
- [Martin Fowler — Domain Driven Design (bliki)](https://martinfowler.com/bliki/DomainDrivenDesign.html) ⭐⭐⭐⭐⭐
- [Martin Fowler — Ubiquitous Language (bliki)](https://martinfowler.com/bliki/UbiquitousLanguage.html) ⭐⭐⭐⭐⭐
- [Martin Fowler — BoundedContext (bliki)](https://martinfowler.com/bliki/BoundedContext.html) ⭐⭐⭐⭐⭐
- [Martin Fowler — CQRS (bliki)](https://martinfowler.com/bliki/CQRS.html) ⭐⭐⭐⭐⭐
- [Effective Aggregate Design Part I — Vaughn Vernon (PDF)](https://www.dddcommunity.org/wp-content/uploads/files/pdf_articles/Vernon_2011_1.pdf) ⭐⭐⭐⭐⭐
- [Effective Aggregate Design Part II — Vaughn Vernon (PDF)](https://www.dddcommunity.org/wp-content/uploads/files/pdf_articles/Vernon_2011_2.pdf) ⭐⭐⭐⭐⭐
- [Effective Aggregate Design Part III — Vaughn Vernon (PDF)](https://www.dddcommunity.org/wp-content/uploads/files/pdf_articles/Vernon_2011_3.pdf) ⭐⭐⭐⭐⭐
- [Aggregate Design Rules according to Vernon — Archi-Lab summary](https://www.archi-lab.io/infopages/ddd/aggregate-design-rules-vernon.html) ⭐⭐⭐⭐
- [Microsoft Learn — Use Domain Analysis to Model Microservices](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/domain-analysis) ⭐⭐⭐⭐
- [Microsoft Learn — Use Tactical DDD to Design Microservices](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/tactical-ddd) ⭐⭐⭐⭐
- [Strategic Domain-Driven Design with Context Mapping — InfoQ](https://www.infoq.com/articles/ddd-contextmapping/) ⭐⭐⭐⭐⭐
- [Anticorruption Layer — Context Mapper](https://contextmapper.org/docs/anticorruption-layer/) ⭐⭐⭐⭐
- [AWS Prescriptive Guidance — Anti-corruption layer pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/acl.html) ⭐⭐⭐⭐
- [Open Group — DDD Strategic Patterns](https://pubs.opengroup.org/architecture/o-aa-standard/DDD-strategic-patterns.html) ⭐⭐⭐⭐
- [Distinguishing Entities and Value Objects — Wempe](https://wempe.dev/blog/domain-driven-design-entities-value-objects) ⭐⭐⭐⭐
- [Alistair Cockburn — Hexagonal Architecture (Ports & Adapters)](https://alistair.cockburn.us/hexagonal-architecture) ⭐⭐⭐⭐⭐
- [Hexagonal architecture pattern — AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/hexagonal-architecture.html) ⭐⭐⭐⭐
- [DDD, Hexagonal, Onion, Clean, CQRS — How I Put It All Together (Herberto Graça)](https://herbertograca.com/2017/11/16/explicit-architecture-01-ddd-hexagonal-onion-clean-cqrs-how-i-put-it-all-together/) ⭐⭐⭐⭐
- [Domain Event pattern — microservices.io](https://microservices.io/patterns/data/domain-event.html) ⭐⭐⭐⭐
- [Event Sourcing pattern — microservices.io](https://microservices.io/patterns/data/event-sourcing.html) ⭐⭐⭐⭐
- [Event Sourcing — Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing) ⭐⭐⭐⭐
- [Collaborative Process Modelling with EventStorming — Alberto Brandolini](https://medium.com/@ziobrando/collaborative-process-modelling-with-eventstorming-17ed363650c0) ⭐⭐⭐⭐
- [Domain Events: Design and Implementation — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/domain-events-design-implementation) ⭐⭐⭐⭐

## 📄 Seminal Papers & Industry Writeups

- [TAO: Facebook's Distributed Data Store for the Social Graph — Bronson et al., USENIX ATC 2013 (PDF)](https://www.usenix.org/system/files/conference/atc13/atc13-bronson.pdf) ⭐⭐⭐⭐⭐
- [TAO: The Power of the Graph — Engineering at Meta blog](https://engineering.fb.com/2013/06/25/core-infra/tao-the-power-of-the-graph/) ⭐⭐⭐⭐⭐
- [TAO USENIX ATC '13 talk — YouTube](https://www.youtube.com/watch?v=sNIvHttFjdI) ⭐⭐⭐⭐
- [Netflix — How Netflix Scales its API with GraphQL Federation (InfoQ)](https://www.infoq.com/presentations/netflix-api-graphql-federation/) ⭐⭐⭐⭐⭐
- [Netflix — An Unexpected Journey: How Netflix Transitioned to a Federated Supergraph (Apollo)](https://www.apollographql.com/blog/an-unexpected-journey-how-netflix-transitioned-to-a-federated-supergraph) ⭐⭐⭐⭐⭐
- [Netflix — Evolving the Federated GraphQL Platform at Netflix (InfoQ)](https://www.infoq.com/articles/federated-GraphQL-platform-Netflix/) ⭐⭐⭐⭐
- [Shopify — Deconstructing the Monolith (engineering blog)](https://shopify.engineering/deconstructing-monolith-designing-software-maximizes-developer-productivity) ⭐⭐⭐⭐⭐
- [Shopify — Under Deconstruction: The State of Shopify's Monolith](https://shopify.engineering/shopify-monolith) ⭐⭐⭐⭐⭐
- [Shopify — Shopify-Made Patterns in Our Rails Apps](https://shopify.engineering/shopify-made-patterns-in-our-rails-apps) ⭐⭐⭐⭐
- [Shopify — Solving the N+1 Problem for GraphQL through Batching](https://shopify.engineering/solving-the-n-1-problem-for-graphql-through-batching) ⭐⭐⭐⭐
- [Airbnb Engineering & Data Science Blog](https://airbnb.tech/blog/) ⭐⭐⭐
- [LinkedIn — DataHub: Popular metadata architectures explained](https://www.linkedin.com/blog/engineering/data-management/datahub-popular-metadata-architectures-explained) ⭐⭐⭐⭐
- [LinkedIn — DataHub: a generalized metadata search & discovery tool](https://www.linkedin.com/blog/engineering/archive/data-hub) ⭐⭐⭐⭐
- [LinkedIn Data Infrastructure team](https://engineering.linkedin.com/teams/data/data-infrastructure) ⭐⭐⭐
- [Uber — Designing Schemaless: Uber's Scalable Datastore Using MySQL](https://www.uber.com/us/en/blog/schemaless-part-one-mysql-datastore/) ⭐⭐⭐⭐
- [Uber — Architecture of Schemaless, Uber's Trip Datastore](https://www.uber.com/us/en/blog/schemaless-part-two-architecture/) ⭐⭐⭐⭐
- [Uber — Evolving Schemaless into a Distributed SQL Database (Docstore)](https://www.uber.com/en-IN/blog/schemaless-sql-database/) ⭐⭐⭐⭐
- [Lee Byron — Lessons From 4 Years of GraphQL (origin story)](https://www.graphql.com/articles/4-years-of-graphql-lee-byron) ⭐⭐⭐⭐
- [Introducing the GraphQL Foundation — Lee Byron](https://medium.com/@leeb/introducing-the-graphql-foundation-3235d8186d6d) ⭐⭐⭐

## 🔗 GraphQL + DDD (Federation, CQRS, Subgraphs)

- [Apollo Federation — Introduction](https://www.apollographql.com/docs/graphos/schema-design/federated-schemas/federation) ⭐⭐⭐⭐⭐
- [Apollo — Introduction to Entities (federation)](https://www.apollographql.com/docs/graphos/schema-design/federated-schemas/entities/intro) ⭐⭐⭐⭐⭐
- [Apollo — Thinking in Entities (federation best practices)](https://www.apollographql.com/docs/graphos/schema-design/federated-schemas/entities/best-practices) ⭐⭐⭐⭐⭐
- [Apollo — Enforcing Entity Ownership in Federation](https://www.apollographql.com/docs/graphos/schema-design/federated-schemas/entities/enforce-ownership) ⭐⭐⭐⭐⭐
- [Apollo — Federation Directives reference](https://www.apollographql.com/docs/graphos/schema-design/federated-schemas/reference/directives) ⭐⭐⭐⭐
- [Apollo — Federated Schema Design (blog)](https://www.apollographql.com/blog/federated-schema-design) ⭐⭐⭐⭐
- [GraphQL Federation — graphql.org](https://graphql.org/learn/federation/) ⭐⭐⭐⭐⭐
- [Hasura DDN — Apollo Federation integration](https://hasura.io/docs/3.0/graphql-api/apollo-federation/) ⭐⭐⭐⭐
- [Combining CQRS and GraphQL for Improved API Design — LinkedIn](https://www.linkedin.com/pulse/combining-cqrs-graphql-improved-api-design-nima-boobard) ⭐⭐⭐⭐
- [Investigating the CQRS pattern using GraphQL and SPQR](https://medium.com/@kenanderson_38113/the-cqrs-pattern-using-graphql-and-spqr-e69c57939582) ⭐⭐⭐
- [Distributed GraphQL Subscriptions with NATS and Event Driven Architecture — WunderGraph](https://wundergraph.com/blog/distributed_graphql_subscriptions_with_nats_and_event_driven_architecture) ⭐⭐⭐⭐
- [Event Driven Federated Subscriptions (EDFS) — cosmo-streams-demo](https://github.com/wundergraph/cosmo-streams-demo) ⭐⭐⭐
- [Subscriptions in Apollo Server](https://www.apollographql.com/docs/apollo-server/data/subscriptions) ⭐⭐⭐⭐
- [Subscriptions in GraphQL and Relay — official blog](https://graphql.org/blog/2015-10-16-subscriptions/) ⭐⭐⭐
- [Toward end-to-end real-time event-driven architectures using GraphQL with AWS AppSync — McKinsey](https://medium.com/digital-mckinsey/toward-end-to-end-real-time-event-driven-architectures-using-graphql-with-aws-appsync-a588ef7b8c90) ⭐⭐⭐

## 🎥 Talks & Videos

- [USENIX ATC '13 — TAO: Facebook's Distributed Data Store for the Social Graph](https://www.youtube.com/watch?v=sNIvHttFjdI) ⭐⭐⭐⭐⭐
- [ELI5: Ent — Schema as Code in Go (Meta talk)](https://www.youtube.com/watch?v=RCzeYg-_dbU) ⭐⭐⭐⭐⭐
- [The Ent Framework: Meta's Object-Relational Mapping — @Scale Conference](https://atscaleconference.com/videos/the-ent-framework-metas-object-relational-mapping/) ⭐⭐⭐⭐⭐
- [GraphQLConf 2025 — full schedule](https://graphql.org/conf/2025/schedule/) ⭐⭐⭐⭐⭐
- [GraphQLConf 2025 — The State of GraphQL Federation (Michael Staib, Martijn Walraven)](https://graphql.org/conf/2025/) ⭐⭐⭐⭐
- [GraphQLConf 2025 — Avoiding the Monolith Trap: Lessons from Airbnb's Multi-Tenant GraphQL Platform (Adam Miskiewicz)](https://graphql.org/conf/2025/) ⭐⭐⭐⭐⭐
- [GraphQLConf 2025 — LinkedIn's Code-First Approach to Federated GraphQL with gRPC](https://graphql.org/conf/2025/) ⭐⭐⭐⭐
- [GraphQLConf 2025 — Stateless GraphQL Subscriptions (Matteo Collina)](https://graphql.org/conf/2025/) ⭐⭐⭐⭐
- [GraphQLConf 2024 talks index](https://graphql.org/conf/2024/) ⭐⭐⭐⭐
- [GraphQLConf 2023 — The Benefits of Code First Over Schema First (Patrick Arminio, Apollo)](https://graphql.org/conf/2023/sessions/118f99976647d953d6554bac33dbf3bf/) ⭐⭐⭐⭐
- [GraphQLConf 2023 — GraphQL and CQRS, a Perfect Fit? (Gerard Klijs, AxonIQ)](https://graphql.org/conf/2023/sessions/217cf30afd15a724ebb42c4d82169a26/) ⭐⭐⭐⭐⭐
- [Apollo GraphQL Summit](https://summit.graphql.com/) ⭐⭐⭐⭐
- [DDD Europe — YouTube channel (all talks archived free)](https://www.youtube.com/channel/UC3PGn-hQdbtRiqxZK9XBGqQ) ⭐⭐⭐⭐⭐
- [DDD Europe 2025 program — Strategic DDD track](https://2025.dddeurope.com/program/strategic-domain-driven-design/) ⭐⭐⭐⭐⭐
- [DDD Europe 2024 archive](https://2024.dddeurope.com/) ⭐⭐⭐⭐
- [CQRS and Event Sourcing intro with Greg Young — YouTube](https://www.youtube.com/watch?v=AspkNFjhHIM) ⭐⭐⭐⭐

## 🎤 Interview Questions

### GraphQL

- [Top 100 GraphQL Interview Questions — Turing](https://www.turing.com/interview-questions/graphql) ⭐⭐⭐⭐
- [GraphQL Interview Questions — Postman Blog](https://blog.postman.com/graphql-interview-questions/) ⭐⭐⭐⭐
- [Devinterview-io/graphql-interview-questions — GitHub](https://github.com/Devinterview-io/graphql-interview-questions) ⭐⭐⭐⭐
- [80 GraphQL Interview Questions — MentorCruise](https://mentorcruise.com/questions/graphql/) ⭐⭐⭐
- [25 Most Common GraphQL Interview Questions — FinalRoundAI](https://www.finalroundai.com/blog/graphql-interview-questions) ⭐⭐⭐

### DDD / Architecture

- [DDD Interview Questions — Devinterview-io](https://github.com/Devinterview-io/domain-driven-design-interview-questions) ⭐⭐⭐
- [Microservices Pattern Catalog — microservices.io (reference for design-round interviews)](https://microservices.io/patterns/index.html) ⭐⭐⭐⭐⭐

## 🐙 GitHub Examples & Repos

- [ent/ent — Meta's open-source entity framework for Go](https://github.com/ent/ent) ⭐⭐⭐⭐⭐
- [prisma/prisma — Next-gen TypeScript ORM](https://github.com/prisma/prisma) ⭐⭐⭐⭐⭐
- [hasura/graphql-engine — Hasura GraphQL Engine](https://github.com/hasura/graphql-engine) ⭐⭐⭐⭐⭐
- [graphile/crystal — PostGraphile / Grafast monorepo](https://github.com/graphile/crystal) ⭐⭐⭐⭐
- [drizzle-team/drizzle-orm](https://github.com/drizzle-team/drizzle-orm) ⭐⭐⭐⭐
- [graphql/graphql-spec](https://github.com/graphql/graphql-spec) ⭐⭐⭐⭐⭐
- [graphql/graphql-wg — Working Group notes](https://github.com/graphql/graphql-wg) ⭐⭐⭐⭐
- [graphql/dataloader — the canonical DataLoader implementation](https://github.com/graphql/dataloader) ⭐⭐⭐⭐⭐
- [apollographql/router — Apollo Federation router](https://github.com/apollographql/router) ⭐⭐⭐⭐
- [apollographql/supergraph-demo — federation reference app](https://github.com/apollographql/supergraph-demo) ⭐⭐⭐⭐
- [graphql-hive/graphql-yoga — The Guild's GraphQL server](https://github.com/graphql-hive/graphql-yoga) ⭐⭐⭐⭐
- [Netflix/dgs-framework — Netflix's Domain Graph Service framework](https://github.com/Netflix/dgs-framework) ⭐⭐⭐⭐⭐
- [heynickc/awesome-ddd — curated DDD/CQRS/ES resource list](https://github.com/heynickc/awesome-ddd) ⭐⭐⭐⭐⭐
- [kgrzybek/awesome-ddd — alternative awesome-ddd list](https://github.com/kgrzybek/awesome-ddd) ⭐⭐⭐⭐
- [SAP/curated-resources-for-domain-driven-design](https://github.com/SAP/curated-resources-for-domain-driven-design) ⭐⭐⭐⭐
- [leubedane/iddd-redbook-summary — chapter summaries of Vernon's IDDD](https://github.com/leubedane/iddd-redbook-summary) ⭐⭐⭐⭐
- [keyvanakbary/cqrs-documents — Greg Young's CQRS papers as ebook](https://github.com/keyvanakbary/cqrs-documents) ⭐⭐⭐⭐
- [mehdihadeli/awesome-software-architecture — DDD section](https://github.com/mehdihadeli/awesome-software-architecture/blob/main/docs/domain-driven-design/domain-driven-design.md) ⭐⭐⭐

## 📂 References

See [`references/`](./references/) for downloaded materials. The [`references/MANIFEST.md`](./references/MANIFEST.md) describes each file.
