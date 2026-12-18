# Open Property Data

An open, market-neutral JSON format for describing real-estate listings in a way that applications can compare and validate.

## Why this exists

Property listings use different names and structures for the same details. That makes it hard for software to compare properties across brokers, portals, and markets. This project defines a small shared core while keeping market-specific fields explicit.

## Status

Early draft. The schema has not yet been reviewed by property-data providers or adopted by other projects. Feedback and real-world examples are needed before calling it a standard.

## First version

- JSON Schema for a listing's identity, property type, location, area, price, and source.
- Explicit currency and measurement units so values are not silently mixed.
- A distinction between source-provided details and independently verified details.
- Example records to help implementers get started.

This format describes listings; it does not verify ownership, title, pricing, legal status, or investment suitability.

## Quick example

```json
{
  "schema_version": "0.1.0",
  "listing_id": "provider-12345",
  "property_type": "apartment",
  "listing_status": "active",
  "location": {
    "country_code": "IN",
    "locality": "Bandra West",
    "city": "Mumbai"
  },
  "area": {
    "value": 125,
    "unit": "square_metre",
    "kind": "built_up"
  },
  "price": {
    "amount": 42000000,
    "currency": "INR",
    "price_type": "asking"
  },
  "source": {
    "name": "Example Realty",
    "url": "https://example.com/listings/12345",
    "last_checked": "2026-12-18"
  }
}
```

## Contributing

Open an issue before adding market-specific fields so the core stays interoperable. Include a sample listing with private details removed, the market it represents, and why the proposed field is needed. Never submit personal data or confidential listings.

## Roadmap

1. Review field names and units with practitioners in multiple markets.
2. Add schema validation examples in common languages.
3. Document regional extensions without changing the shared core.
4. Publish only after the format has been tested with real integrations.
