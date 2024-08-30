# History

Venn was originally started as POC Ruby on Rails app. After kicking the tires some, we were able to do the following:

1. Record some billing event in a system of record.
2. Build an invoice based on querying events over a time period.
3. Process payment for the invoice with Stripe.

Taking that Rails app, we implemented step 1 in Clojure and proved it out this time using [ring](https://github.com/ring-clojure/ring) and [xtdb](https://xtdb.com/). With some effort, we got something working and deployed to [fly.io](https://fly.io/).

# Current Roadmap

Building on that POC, Venn is in the process of becoming a reality. We are still in the early stages, so check back here to see the status of the project. This list is also constantly being updating.

I am just one person with two kids, so I can't always dedicate time to Venn. But it's a journey and we will get there.

- [x] Migrate to polylith architecture
- [ ] Venn Agent ◀️ 
  - [x] IDENTIFY events
  - [ ] CHARGE events
  - [ ] USAGE events
  - [ ] REVERSE events
  - [ ] Persist events in local sqlite instance
  - [ ] Flush events to Venn Server
- [ ] Venn Server
  - [ ] Event Ingress
  - [ ] XTDB Integration
  - [ ] Customer API
    - [ ] List
    - [ ] Show
    - [ ] Create
  - [ ] Charge API
    - [ ] Create
    - [ ] List
  - [ ] Subscriptions
    - [ ] UPSERT from `CHARGE` events that are recur
  - [ ] Automatic Invoice generation
  - [ ] Invoice API
    - [ ] Show
- [ ] Venn Control
  - [ ] Event Schema Registry