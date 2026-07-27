# Day 8 Assignment: Shopify Flow Automation Workflows

## Workflow 1: Auto-tag High Value Customers
- **Trigger:** Order created
- **Condition:** Order total price (shopMoney) > ₹5000
- **Action:** Add "VIP Customer" tag to customer
- **Impact:** High-value customers are automatically identified for future marketing/priority service.

## Workflow 2: Low Stock Tagging
- **Trigger:** Inventory quantity changed
- **Condition:** Quantity < 5
- **Action:** Add "Low Stock" tag to product
- **Impact:** Team is instantly alerted about which products need restocking, without manual checking.

## Workflow 3: Large Order Alert
- **Trigger:** Order created
- **Condition:** Order total price (shopMoney) > ₹10000
- **Action:** Send internal email notification
- **Impact:** High-value orders get immediate team attention for priority fulfillment.

## Workflow 4: Auto-fill Fabric Type
- **Trigger:** Product created
- **Action:** Auto-set "Fabric Type" metafield to a default value
- **Impact:** Reduces manual data-entry effort when new products are created.

## Attempted (Not Completed) — Workflow 5: Auto-create Product Care Info
- **Trigger:** Product created
- **Intended Action:** Create a new Metaobject entry ("Product Care Info") automatically
- **Status:** Left Inactive
- **Reason:** Shopify Flow does not natively provide a "Create metaobject entry" action — only "Get metaobject entry/entries" (read-only) actions are available. Creating metaobject entries programmatically would require a custom app + GraphQL Admin API instead of Flow.

## Status Summary
| Workflow | Status |
|---|---|
| Auto-tag High Value Customers | Active |
| Low Stock Tagging | Active |
| Large Order Alert | Active |
| Auto-fill Fabric Type | Active |
| Auto-create Product Care Info | Inactive (skipped) |
