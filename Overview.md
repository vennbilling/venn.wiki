# Why does this project exist?
## In the beginning...
When engineers think about billing, two things usually come to mind: "no thanks" or "it's hard". Despite the difference in opinions, both camps share the same belief that billing is complicated. Why is that?

Traditionally, saying "billing" triggers you to think about words like "invoicing" and "subscriptions" and "payments". We used to implement all these concepts in our application code and, if we were lucky, we could trigger a payment through some payment processor. If we weren't so lucky, you probably got to write [SWIFT](https://en.wikipedia.org/wiki/SWIFT) code (no, not the [Swift](https://developer.apple.com/swift/) you are thinking about). That mindset gave us the following model:

![Untitled-2023-09-21-0941(1)](https://github.com/venn-billing/agent/assets/312291/15cef687-393e-4dc5-b2d6-013aec1c3977)

On one hand, you're application does all the billing logic (maybe using a Java Bean). On the other hand, your payment processor takes care of moving the money.

In both cases, engineers are writing a bunch of code to make this all happen. And this is just to generate an invoice and collect payment.

## Stripe saves the day?
After a while, most engineers realized that writing billing code was terrible. Besides all moving pieces, billing is just complex. The good people at [Lago](https://github.com/getlago) wrote an excellent [blog post](https://www.getlago.com/blog/why-billing-systems-are-a-nightmare-for-engineers) outlining their struggles (our favorite being all the problems with dates). If you merge the complexities of time series data, money / currency, managing state and data integrity...you have a billing system. It is no surprise [Stripe](https://stripe.com/) came to be because, frankily, we were all tired of it.

Stripe solves the right hand of the problem: payment processing. It also attempts to solve the left hand of the problem (your application code doing billing logic) but, unfortunately, you are still required implement calls to the Stripe API in your application code. You aren't managing invoice creation or subscriptions anymore: instead, you are managing API calls to create invoices or subscriptions. As a result, we now have this model:

![Untitled-2023-09-21-0941(2)](https://github.com/venn-billing/agent/assets/312291/768d9fb9-55ac-48eb-867b-6fdffad0a5a4)

Stripe took away (in a good way) all the nonsense around billing but it didn't solve every problem that the folks at Lago talked about in their blog post. Pricing changes are still difficult (you most likely are supporting legacy plans in your product) and engineers still need to keep track of when and what Stripe APIs are called. As an added loss, your billing data is no longer yours: it's Stripe's. Oh, and you probably still need to learn all the nuances of billing.


## Vendor Wrappers Around Stripe

![image](https://github.com/user-attachments/assets/d480f996-108f-4323-8ec5-db9ac9181712)


## The Segment Problem is Real
If you've ever read the backstory about [Segment](https://segment.com/), it's worth a read. There is a key take away from the [article](https://venturebeat.com/business/how-segment-survived-its-brush-death-become-customer-data-management-unicorn/) that talks about why Segment was created 

> At its most basic, the JavaScript library offered a workaround to deal with the frustration the team had finding a single analytics platforms that could deliver all the insights they wanted. The JavaScript library gathered all the data being collected on the Segment website and then funneled it simultaneously to several analytics services, allowing Segment’s team to glean insights from different services such as Google Analytics or Kissmetrics. Segment could decide which service was best for each criteria it wanted to monitor about customer behavior.

Furthermore, Segment would go on to open source [analytics.js](https://github.com/segmentio/analytics.js/)
> In December 2012, with money running out, cofounder Ian Taylor suggested they open-source the library. “Ian was like, ‘I think this really can be a big idea’,” Reinhardt said. “And I was like, ‘That’s the worst idea I’ve ever heard.'”
>
> Lacking options, they decided to try anyway. They [posted the JavaScript library, dubbed simply “analytics.js”, to GitHub](https://github.com/segmentio/analytics-js), began pitching developers, and shared it to Hacker News. “And it just basically blew up,” Reinhardt said.
>
> Developers could now place one piece of code onto their websites that allowed them to use dozens of analytics services.

The moral isn't about "and it just basically blew up". It is about Segment recognizing a problem they were facing with analytics for their product. Instead of having a simple API, Segment was forced to call multiple APIs across multiple products just to get insights into what their users were doing. They recognized there had to be a better way.

Venn believes the same story exists in billing. 

## A better billing model
As we said, today you are forced to implement billing APIs in your application code to trigger billing logic. This can happen when a user signs up, a upgrade happens, or some bit of usage is incurred. You can get by with simple billing code but, eventually, your product grows and billing becomes "the thing no one wants to work on". Stripe can only help you so much and if your pricing model doesn't align with Stripe's domain model, you're in trouble. You might as well prepare to start implementing something like [Chargebee](https://www.chargebee.com/) or [Zuora](https://www.zuora.com/). And that is a free ticket to "Two Billing Systems Land". You don't want to go there. 

One of the greatest gifts Segment gave to the MarTech world was their [Spec](https://segment.com/docs/connections/spec/). Instead of calling something like `POST /v1/marketing/user/action/terrible/endpoint` with all the params (correctly configured, mind you), you could issue a `TRACK` call to Segment with params (of your choosing) in the payload. Segment, of course, does the heavy lifting to send the data to some downstream marketing tool.

We see same pattern in Observability. Datadog has a very big [REST API](https://docs.datadoghq.com/api/latest/) that lets you send `POST` data too. But you can almost guarantee that most folks are using [DogStatsD](https://docs.datadoghq.com/developers/dogstatsd/?tab=hostagent) to send data to Datadog. And DogStatsD is built on the original [statsd](https://github.com/statsd/statsd) which, in turn, is not built on random APIs you call: it's built on events like `gauge` and `count` and `histogram`. Like Segment, you send these events to StatsD with some data and StatsD takes care of the rest (in this case, Datadog aggregates and renders graphs)

Billing is no different than analytics or observability but it doesn't get treated like such. Analytics and Observability are built on the ideas of immutable events that happen over time. Yyou can't change an existing event, you can only issue a new one. Shouldn't billing follow the same rules versus being a giant ball of wax and exercises in state management? We believe it should. 

Like StatsD or Segment, Venn defines a spec that engineers can adhere to manage billing using a system of events. Firing these events is no different than triggering a Segment TRACK call or a statsd `gauge` metric in your code. It is purely instrumentation. These events also are immutable because billing itself is built on immutable. That is also why we chose to use the bitemporal database [xtdb](https://www.xtdb.com/) and [Clojure](https://clojure.org/) for our implementation.

Anyone in your organization can define versioned schemas for these events and these events can trigger billing rules that are also defined. Eventually, changes are applied to your downstream billing vendors.

Let's make billing less terrible. Together.

# Why LGPL v3?

# How can you contribute?