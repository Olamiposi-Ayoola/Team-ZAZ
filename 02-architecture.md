# 02-architecture.md

BU-SEN 209, Second Assignment:
Team ZAZ

---

## 1. Shape of the system

**Decision: a modular monolith.**

We build Campus Connect as one Node.js and Express app that is deployed as one unit, but we split the code inside into five modules: Auth, Listings, Search, Messaging and Reports. Each module has its own routes, controller and model, and modules should only talk to each other through functions, not by reaching into each other's tables.

**Why we chose it**
- Our requirements are still changing, and it is much easier to move code around inside one app than between services.
- The MVP has five features and one database. Nothing in it needs to scale on its own yet.
- With clear modules, we can still pull one out into its own service later if we ever need to.

**What we considered and rejected**

- A plain monolith is the simplest, but with no module boundaries it can turn into a tangle once we add features.
- Microservices would let us scale each part alone, but they bring network failures and a lot of deployment work. This is not worth it for an MVP.

**What it costs us**

The whole app scales as one block, and we have to keep the module boundaries clean ourselves. If we get lazy, it becomes a normal messy monolith.

**When we would revisit this**

If Search needs to scale on its own, if more than one team starts releasing separately, or if the modules keep breaking each other.

### Container view

```
  Client app (web or mobile)
        |
        |  HTTPS + JSON
        v
  ------------- trust boundary -------------
  API server (Node.js + Express, modular monolith)
  [ Auth | Listings | Search | Messaging | Reports ]
        |                 |              |
        v                 v              v
   PostgreSQL        File storage    Email service
 (users, listings,   (product        (notifications)
  messages, reports)  images)
```

The client never talks to PostgreSQL directly. Only the server can read the database, so for example Ada's phone number can't be grabbed from the browser.

---

## 2. Database decision and hosting

### Database: PostgreSQL

**Why PostgreSQL**

- Our data is related. Users have listings, listings have messages, and reports point to listings. A relational database fits this well.
- It has joins, transactions and constraints. That lets us mark a listing as sold safely and stop duplicate listings.
- It has built-in full-text search, which covers FR-05 (search by keyword) without adding another tool.
- It is free, open source and well documented.


**What it costs us**

Someone has to host it and back it up, we have to write schema migrations, and there is more setup before the first listing can be saved. We also plan to keep PostgreSQL behind the model layer, so that if we ever change database we only change the models and not the whole app.

**Review trigger:** if search outgrows Postgres full-text search, or if the hosting cost goes up sharply.

Example of how it looks as data: Ada's power bank is one row in `listings`, and its `seller_id` points to Ada's row in `users`.

### Hosting: managed platform

**Decision:** we host the Express API on a managed platform such as Render, with a managed PostgreSQL database next to it.

We compared three options:

| | Managed platform | Virtual server | Serverless |

A virtual server is too much upkeep for two students, and serverless is awkward for a long-running Express app. A managed platform lets us spend our time on features.

**How we get from laptop to live**

1. Push the code to GitHub.
2. The platform builds the app and starts it.
3. Add PostgreSQL and give the app its connection string as the `DATABASE_URL` environment variable (never in the code).
4. The app gets a public HTTPS URL.

**When we would move away from it:** if costs grow faster than usage, if we need more control over the machine, or if one module needs to scale alone. We also need to check the provider's current free-plan limits before we depend on them, because free plans can sleep.

---

## 3. What to build and what to buy

The rule we used: build what makes the product different, and buy what is common and risky.

| Capability | Decision | Why |
|---|---|---|
| Listings and marketplace rules | Build | This is the actual product, so we should own it |
| Authentication | Buy, a trusted auth provider | Easy to get wrong and risky for student data. We wrap it in our own middleware |
| Email | Buy, an email service | Delivering email reliably is a specialised job |
| Image storage | Buy, cloud storage | Safer and cheaper than storing photos on our own server |
| Hosting and PostgreSQL | Buy, managed platform | Less to run for a team of two |
| Payments | Buy, but only if the founder confirms it | Card data is risky, so we would never build this ourselves. It is still an open question from the PRD |

---

## ADR-002: Use PostgreSQL as the database

- **Status:** Proposed
- **Context:** Related data (users, listings, messages, reports), FR-05 keyword search, and a small team.
- **Decision:** PostgreSQL, hosted as a managed service, kept behind the model layer.
- **Alternatives:** Cloud Firestore, MongoDB.
- **Consequences:** We get joins, transactions and full-text search. In return, we have to manage backups and migrations.
- **Review trigger:** Search outgrows Postgres full-text search, or hosting cost rises sharply.