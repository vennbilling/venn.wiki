The Customer resource is an entity that can be associated to any billing [Event](https://https://github.com/venn-billing/agent/wiki/Event).

## API Methods

### GET `/v1/customers/:id`
Returns a customer. Can lookup by the internal ID or your `identifier`

Response:
```json
{
  "id": "abc",
  "traits": {},
  "identifier": "xyz"
}
```

Status Codes:
- 200
- 404
- 401