# Why does this project exist?
## In the beginning...
When engineers think about billing, two things usually come to mind: "no thanks" or "it's hard". Despite the difference in opinions, both camps share the same belief that billing is complicated. Why is that?

Traditionally, saying "billing" triggers you to think about words like "invoicing" and "subscriptions" and "payments". We used to implement all these concepts in our application code and, if we were lucky, we could trigger a payment through some payment processor. If we weren't so lucky, you probably got to write [SWIFT](https://en.wikipedia.org/wiki/SWIFT) code (no, not the [Swift](https://developer.apple.com/swift/) you are thinking about). That mindset gave us the following model (henceforth known as a "two-handed" problem):

![Untitled-2023-09-21-0941(1)](https://github.com/venn-billing/agent/assets/312291/15cef687-393e-4dc5-b2d6-013aec1c3977)

On the left hand, your application implements all the core billing concepts and integrates with a payment processor. On the right hand, your payment processor takes care of moving the money. All this code just to generate an invoice and collect payment.

## Stripe
After a while, most engineers realized that writing low-level billing code was terrible. Besides all moving pieces, billing is just complex. The good people at [Lago](https://github.com/getlago) wrote an excellent [blog post](https://www.getlago.com/blog/why-billing-systems-are-a-nightmare-for-engineers) outlining their struggles (our favorite being all the problems with dates). If you merge the complexities of time series data, money / currency, managing state and data integrity...you have a billing system. It is no surprise [Stripe](https://stripe.com/) came to be because, frankily, we were all tired of it. 

Stripe solves the right hand of the problem: payment processing. It also attempts to solve the left hand of the problem (your application code doing billing logic) but, unfortunately, you are still required implement calls to the Stripe API in your application code. You aren't managing invoice creation or subscriptions anymore: instead, you are managing API calls to create invoices or subscriptions. As a result, we now have this model:

![Untitled-2023-09-21-0941(2)](https://github.com/venn-billing/agent/assets/312291/768d9fb9-55ac-48eb-867b-6fdffad0a5a4)

Stripe took away (in a good way) all the nonsense around billing but it didn't solve every problem that the folks at Lago talked about in their blog post. Pricing changes are still difficult (you most likely are supporting legacy plans in your product) and engineers still need to keep track of how, when and what Stripe APIs are called. As an added loss, your billing data is no longer yours: it's Stripe's

## Arrears-based billing
In recent years, companies are under more pressure to produce better margins and advance charges don't cut it. You can charge your customers flat rates for seats all day but, eventually, your SaaS will scale and you have to generate revenue to cover the hosting / cloud costs. As a fellow engineer we worked with also put it:

> I think the tricky balancing act of startups is to get to an exit quickly before the company is crushed under the weight of the customer support load all the shoddy code has created.


If we were to graph this out, it might look something like this:

![image](https://github.com/user-attachments/assets/55c8dcc8-3963-4779-8b8c-1d12aab3fac9)

The challenge with arrears-based billing is you have to invest more compute, on your end, to get it up and running. This includes but isn't limited to:

- Stream processing to collect usage
- Compute costs to calculate usage / rollup on some cadence
- Storage costs to store what is effectively time series data

Enter the latest model: billing vendors who integrate with Stripe that also offer robust usage platforms. These companies, like [Metronome](https://metronome.com/) or [Orb](https://www.withorb.com/), offer these services to obfuscate all the quirks of arrears-based billing from you.  It says something when Stripe [has to update their legacy usage model to catch up](https://docs.stripe.com/billing/subscriptions/usage-based-legacy) because they also know this is the future.

Thanks to these new tools, you end up with a model like this where your application can just shovel data via some "easy to use API":

![image](https://github.com/user-attachments/assets/d480f996-108f-4323-8ec5-db9ac9181712)

But what lurks beneath is your revenue graph will eventually look like this:

![image](https://github.com/user-attachments/assets/a3a67774-9993-4d27-b7bf-ad9106d36301)


You saved time by hitching yourself to a vendor but now you will have a forever-tax of paying that vendor. And billing vendors are sticky. And when they raise their prices due to the ever increasing costs of cloud hosting, your business will pay the price.

Billing vendors are now pulling a Datadog where a) you immediately become stuck with their product because your business depends on it and b) you have to eat the cost just so you can run your billing "crons"

## The Segment Problem
If you've ever read the backstory about [Segment](https://segment.com/), it's worth a read. There is a key take away from the [article](https://venturebeat.com/business/how-segment-survived-its-brush-death-become-customer-data-management-unicorn/) that talks about why Segment was created 

> At its most basic, the JavaScript library offered a workaround to deal with the frustration the team had finding a single analytics platforms that could deliver all the insights they wanted. The JavaScript library gathered all the data being collected on the Segment website and then funneled it simultaneously to several analytics services, allowing Segment’s team to glean insights from different services such as Google Analytics or Kissmetrics. Segment could decide which service was best for each criteria it wanted to monitor about customer behavior.

Furthermore, Segment would go on to open source [analytics.js](https://github.com/segmentio/analytics.js/)
> In December 2012, with money running out, cofounder Ian Taylor suggested they open-source the library. “Ian was like, ‘I think this really can be a big idea’,” Reinhardt said. “And I was like, ‘That’s the worst idea I’ve ever heard.'”
>
> Lacking options, they decided to try anyway. They [posted the JavaScript library, dubbed simply “analytics.js”, to GitHub](https://github.com/segmentio/analytics-js), began pitching developers, and shared it to Hacker News. “And it just basically blew up,” Reinhardt said.
>
> Developers could now place one piece of code onto their websites that allowed them to use dozens of analytics services.

The moral isn't about "and it just basically blew up". It is about Segment recognizing a problem they were facing with analytics for their product. Instead of having a simple API, Segment was forced to call multiple APIs across multiple products just to get insights into what their users were doing. They recognized there had to be a better way.

The same story exists in billing. 

## A grim future
As we said, today you are forced to implement billing APIs in your application code to trigger billing logic. This can happen when a user signs up, a upgrade happens, or some bit of usage is incurred. You can get by with simple billing code but, eventually, your product grows and billing becomes "the thing no one wants to work on". Stripe can only help you so much and if your pricing model doesn't align with Stripe's domain model, you're in trouble. You might as well prepare to start implementing something like [Chargebee](https://www.chargebee.com/) or [Zuora](https://www.zuora.com/). And that is a free ticket to "Two Billing Systems Land". You don't want to go there. 

Furthermore, once you start going down the rabbit hole of arrears-based billing, you could be stuck with a billing vendor that eventually makes your margins unsustainable to the point of crippling your business. And once you are here, there isn't going back. The vendors own a critical piece of your business.

We believe this is the wrong path for companies.

## A better billing model
Billing is really just two broad-entities: generating invoices and collecting payments. Venn believes collecting payments has been solved by Stripe. It is the best in-class payment processor and makes the world of difference when you integrate with them.

But invoice generation? It's still a complicated mess and is getting muddier over time. No matter which of the above approaches you take, you still have to write a fair amount of code just to generate an invoice with a numerical amount owed. Billing code, today, is still too coupled to the concepts of billing. It doesn't focus on describing what billing events happened that led to an invoice.

One of the greatest gifts Segment gave to the MarTech world was their [Spec](https://segment.com/docs/connections/spec/). Instead of calling something like `POST /v1/marketing/user/action/terrible/endpoint` with all the params (correctly configured, mind you), you could issue a `TRACK` call to Segment with params (of your choosing) in the payload. Segment, of course, does the heavy lifting to send the data to some downstream marketing tool.

We see same pattern in Observability. Datadog has a very big [REST API](https://docs.datadoghq.com/api/latest/) that lets you send `POST` data too. But you can almost guarantee that most folks are using [DogStatsD](https://docs.datadoghq.com/developers/dogstatsd/?tab=hostagent) to send data to Datadog. And DogStatsD is built on the original [statsd](https://github.com/statsd/statsd) which, in turn, is not built on random APIs you call: it's built on events like `gauge` and `count` and `histogram`. Like Segment, you send these events to StatsD with some data and StatsD takes care of the rest (in this case, Datadog aggregates and renders graphs)

Billing is no different than analytics or observability but it doesn't get treated like such. Analytics and Observability are built on the ideas of immutable events that happen over time. You can't change an existing event, you can only issue a new one. Shouldn't billing follow the same rules versus being a giant ball of wax and exercises in state management? We believe it should. 

Like StatsD or Segment, Venn defines a spec that engineers can adhere to manage billing using a system of events. Firing these events is no different than triggering a Segment TRACK call or a statsd `gauge` metric in your code. It is purely instrumentation. These events also are immutable because billing itself is built on immutable. That is also why we chose to use the bitemporal database [xtdb](https://www.xtdb.com/) and [Clojure](https://clojure.org/) for our implementation.

Anyone in your organization can define versioned schemas for these events and these events can trigger billing rules that are also defined. Eventually, changes are applied to your downstream billing vendors.

Let's make billing less terrible. Together.

# How can you contribute?

Checkout the [contributing guide](https://github.com/vennbilling/venn/wiki/Contributing)