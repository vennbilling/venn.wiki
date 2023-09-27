The Customer resource is an entity that can be associated to any billing [Event](https://https://github.com/venn-billing/agent/wiki/Event).

## Methods


### GET `/v1/customers`
Returns a paginated list of customers

Response:
```json
{
  "customers": [
    {
      "id": "abc",
      "traits": {},
      "identifier": "xyz",
      "billing_provider": {}
    }
  ]
}

```

Status Codes:
- 200
- 401

### GET `/v1/customers/:id`
Returns a customer. Can lookup by the internal ID or your `identifier`

Response:
```json
{
  "id": "abc",
  "traits": {},
  "identifier": "xyz",
  "billing_provider": {}
}
```

Status Codes:
- 200
- 404
- 401