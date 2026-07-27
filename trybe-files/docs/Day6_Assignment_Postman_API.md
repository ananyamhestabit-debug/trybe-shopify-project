# Day 6 Assignment: Postman Collection — Shopify Admin API

**Collection Name:** TryBe Shopify API

## Setup
1. Created a Custom App via Shopify Dev Dashboard ("TryBe API Test")
2. Configured scopes: `read_products`, `write_products`, `read_orders`, `read_inventory`, `write_inventory`
3. Generated Admin API access token using Client Credentials Grant:

```
POST https://trybe-ncacwk9t.myshopify.com/admin/oauth/access_token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
client_id=<CLIENT_ID>
client_secret=<CLIENT_SECRET>
```

Response:
```json
{
  "access_token": "shpat_xxxxxxxxxxxxxxxxxxxxx",
  "scope": "read_products,write_products,read_orders,read_inventory,write_inventory",
  "expires_in": 86399
}
```

## Requests Saved in Collection

### 1. GET — Fetch Products
```
GET https://trybe-ncacwk9t.myshopify.com/admin/api/2024-10/products.json
Headers:
  X-Shopify-Access-Token: <access_token>
```

### 2. POST — Create Product
```
POST https://trybe-ncacwk9t.myshopify.com/admin/api/2024-10/products.json
Headers:
  X-Shopify-Access-Token: <access_token>
  Content-Type: application/json

Body:
{
  "product": {
    "title": "Test API Product",
    "body_html": "Created via Postman API testing",
    "vendor": "TryBe",
    "product_type": "T-Shirt",
    "variants": [
      { "price": "599.00" }
    ]
  }
}
```

## Result
Both requests executed successfully. GET returned the full product catalog in JSON. POST created a new product, verified live in Shopify Admin → Products.
