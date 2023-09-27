# Spec: Identify
At the core of Venn lies the Identify call. This call allows you to define a [Customer] and associate billing events. Customers automatically get assigned an `id` but they also include an `identifier` that you assign when calling Identify. You can also provide an optional set of traits about this customer.

Identifies can be called as early as when your Customer signs up for your product (usually this is stored as a `User` or `Team` record in your database). We recommend identifying a customer after you have collected payment information and configured them in your billing provider e.g. Stripe, Chargebee, etc. 

You can, if you like, choose to identify a customer before collecting payment information. This can be useful when a free-tier customer signs up. Once payment information is collected, simply issue a second Identify call to a Customer with the same "identifier" and the agent will update the `billing_provider` details.

Identify payloads look roughly like this

```json
{
  "traits": {
    "name": "Venn",
    "internal_id": 1
  },
  "identifier": "97980cfea0067",
  "billing_provider": {
    "type": "stripe",
    "identifier": "ABC"
  }
}
```

We recommend using your internal record's ID on the `identifier` field (such as `user.Id`). 

The `billing_provider` field contains the necessary metadata to link this Customer to your billing provider's customer. Venn needs this information so we can charge the customer with your provider. Venn, itself, is not a payment processor and will never store payment information.

# Spec: Charge

# Spec: Usage