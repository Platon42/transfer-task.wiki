Every request to API validating by JSON Schema.

If the request is incorrect, 
service responded with invalidating message with invalidation exception.

### Example incorrect request

**Request:**

```json
{
  "first_name": "Maksim",
  "last_name": "T",
  "middle_name": "V",
  "resident_country": "UK",
  "birthday": "11992-08-14"
}
```

**Response:**

```json
{
   "type":"date-time",
   "code":"1034",
   "path":"$.birthday",
   "arguments":["11992-08-14","date"],
   "details":null,
   "message":"$.birthday: 11992-08-14 is an invalid date"
}
```

Schemas located at the "schema" project root folder.