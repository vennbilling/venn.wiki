# Spec: Identify
At the core of Venn lies the Identify call. This call allows you to define a [Customer] and associate billing events. Customers automatically get assigned an `id` but they also include an `identifier` that you assign when calling Identify. You can also provide an optional set of traits about this customer.

Identifies can be called as early as when your Customer signs up for your product (usually this is stored as a `User` or `Team` record in your database). We recommend identifying a customer in the following scenarios:

- When a customer purchases something in your product
- When a customer adds a payment method

Identify payloads look roughly like this

```json
{
  "traits": {
    "name": "Venn",
    "internal_id": 1
  },
  "identifier": "97980cfea0067"
}
```

We recommend using your internal record's ID on the `identifier` field (such as `user.Id`)

# Spec: Charge

# Spec: Usage