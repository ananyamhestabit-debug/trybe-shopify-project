# Day 7 Assignment: Webhook Listener for Product Update Events

**Webhook Topic:** `products/update`
**Callback URL:** https://webhook.site/b827da87-eb2b-4dd9-96df-f5b8616716d7

## Registration (via GraphQL Mutation in Postman)
```graphql
mutation {
  webhookSubscriptionCreate(
    topic: PRODUCTS_UPDATE,
    webhookSubscription: {
      callbackUrl: "https://webhook.site/b827da87-eb2b-4dd9-96df-f5b8616716d7",
      format: JSON
    }
  ) {
    webhookSubscription {
      id
    }
  }
}
```

## GraphQL Queries Tested
**Fetch products (specific fields only):**
```graphql
{
  products(first: 5) {
    edges {
      node {
        title
        priceRangeV2 {
          minVariantPrice {
            amount
          }
        }
      }
    }
  }
}
```

**Pagination:**
```graphql
{
  products(first: 2) {
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      node {
        title
      }
    }
  }
}
```

**Product Create (Mutation):**
```graphql
mutation {
  productCreate(input: {title: "GraphQL Test Product", vendor: "TryBe", productType: "T-Shirt"}) {
    product {
      id
      title
    }
  }
}
```

## Test Method
Edited a live product ("Women's Heeled Sandals") in Shopify Admin — changed price and saved.

## Result
webhook.site received the event within 0.001 seconds, containing the full updated product JSON:
- `x-shopify-topic: products/update`
- `x-shopify-product-id: 8516575723711`
- `x-shopify-shop-domain: trybe-ncacwk9t.myshopify.com`
- Full product payload (title, price, status, tags, updated_at)

## Conclusion
Webhooks provide real-time, instant notifications when store events occur, eliminating the need for manual polling. Real-world use cases include inventory sync tools, order notification systems, and third-party app integrations.
