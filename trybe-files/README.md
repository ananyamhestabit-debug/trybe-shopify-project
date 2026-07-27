# TryBe — Fashion E-Commerce Store
### Shopify Developer Launchpad — 2-Week Capstone Project

**Store Name:** TryBe
**Store URL:** trybe-ncacwk9t.myshopify.com
**Niche:** Fashion (Men's, Women's, Kids' Wear & Footwear)
**Developer:** Ananya Mishra (Hrx)
**Program Duration:** 2 Weeks

---

## Project Overview

This repository documents the complete build-out of **TryBe**, a fashion e-commerce store developed from scratch as part of a 2-week Shopify Developer Launchpad onboarding program. The project covers everything from initial store configuration to advanced API integrations, automation workflows, and production-readiness — simulating a real-world Shopify developer engagement.

---

## Week 1 — Shopify Foundations & Theme Development

### Day 1: Platform Fundamentals
- Created Shopify Partner account and a Development Store
- Configured store details: business country (India), currency (INR), timezone (Asia/Kolkata)
- Explored Shopify Admin, Markets, Taxes, and Domains settings

### Day 2: Catalog Management
- Built a 20-product fashion catalog across 4 categories:
  - **Men's Wear** (5): T-Shirt, Formal Shirt, Jeans, Bomber Jacket, Kurta
  - **Women's Wear** (5): Kurti, A-Line Dress, Denim Jacket, Palazzo Pants, Saree
  - **Kids' Wear** (5): T-Shirt, Party Frock, Dungaree, Hoodie, Shorts Set
  - **Footwear** (5): Sneakers, Ballerina Flats, School Shoes, Running Shoes, Heeled Sandals
- Configured Size + Color variants for each product
- Created 5 Manual Collections (Men's Wear, Women's Wear, Kids' Wear, Footwear, Ethnic Collection) + 1 Automated Collection ("Under ₹999")
- Set up percentage and BOGO-style discounts
- Bulk-imported the full catalog via a custom-built CSV file

### Day 3: Theme Development
- Installed Dawn and Studio themes; duplicated Dawn for safe customization
- Published the customized theme
- Customized Header, Footer, Hero Banner, and Featured Collection sections
- Recreated a fashion-brand-style landing page using built-in sections

### Day 4: Advanced Theme Development (Online Store 2.0)
- Created a **Product Metafield** (`Fabric Type`) and connected it dynamically to the product page via the theme customizer
- Built a **Metaobject** (`FAQ`) with 4 Q&A entries
- Wrote a custom Liquid snippet to loop through and render FAQ entries dynamically:
  ```liquid
  {% assign faqs = shop.metaobjects['faq'].values %}
  <div class="faq-section">
    <h2>Frequently Asked Questions</h2>
    {% for faq in faqs %}
      <div class="faq-item">
        <h3>{{ faq.question }}</h3>
        <p>{{ faq.answer }}</p>
      </div>
    {% endfor %}
  </div>
  ```
- Practiced section reusability across Homepage and Collection page templates

### Day 5: Apps, Settings & Store Operations
- Installed 6 apps: **Judge.me (Reviews), Search & Discovery, Shopify Inbox, Shopify Forms, Shopify Bundles, Translate & Adapt**
- Documented each app's purpose and requested permissions (least-privilege principle)
- Configured Role-Based Access Control (RBAC) — created a custom **"Orders Only Staff"** role with restricted permissions

---

## Week 2 — APIs, Integrations & Production Readiness

### Day 6: Shopify APIs
- Created a Custom App via Shopify's Dev Dashboard with scoped permissions (`read/write_products`, `read_orders`, `read/write_inventory`)
- Generated an Admin API access token using the **Client Credentials Grant** flow:
  ```
  POST /admin/oauth/access_token
  grant_type=client_credentials
  client_id=<CLIENT_ID>
  client_secret=<CLIENT_SECRET>
  ```
- Built and saved a Postman Collection (`TryBe Shopify API`) with:
  - `GET` — Fetch all products
  - `POST` — Create a new product

### Day 7: GraphQL & Webhooks
- Wrote GraphQL **queries** (fetch products with specific fields only) and **mutations** (create product)
- Practiced pagination using `pageInfo { hasNextPage, endCursor }`
- Registered a **`PRODUCTS_UPDATE` webhook** via GraphQL mutation, using webhook.site as a test listener
- Verified real-time webhook delivery by editing a live product and confirming instant payload receipt

### Day 8: Shopify Flow — Automation
Built and activated 4 automation workflows:
| Workflow | Trigger | Condition | Action |
|---|---|---|---|
| Auto-tag High Value Customers | Order created | Total price > ₹5000 | Add "VIP Customer" tag |
| Low Stock Tagging | Inventory quantity changed | Quantity < 5 | Add "Low Stock" tag |
| Large Order Alert | Order created | Total price > ₹10000 | Send internal email notification |
| Auto-fill Fabric Type | Product created | — | Set default Fabric Type metafield |

*(Note: an attempted "Auto-create Product Care Info" metaobject workflow was left inactive after confirming Shopify Flow does not natively support metaobject-entry creation as an action.)*

### Day 9: Advanced Shopify (Plus, Markets, Performance, SEO)
- Simulated a B2B "Wholesale Buyer" data structure using Metaobjects
- Configured 3 Markets: **India** (default), **United States**, **Canada** — each with its own currency and dynamic FX conversion
- Reviewed theme performance (image sizes, unused apps/sections)
- Added SEO metadata (page title, meta description, clean URL handles) to key products
- Documented where Shopify Plus adds value over standard plans (B2B, advanced Flow actions, custom checkout, Launchpad, multi-storefront support)

### Day 10: Production Readiness + Capstone
- Exported a full theme backup (`.zip`)
- Initialized a local Git repository, committed the project, and pushed to GitHub
- Completed a full Go-Live checklist: settings, payments, shipping, taxes, and policies
- Added static pages: **About Us**, **Contact Us**
- Published all legal policies: **Refund, Privacy, Terms of Service, Shipping, Legal Notice, Purchase Options & Cancellation**

---

## Capstone Deliverables Checklist

- [x] Homepage with Hero Banner + Featured Collection
- [x] 6 Collections (5 manual + 1 automated)
- [x] 21 Products with Size/Color variants
- [x] Custom theme modifications (Header, Footer, FAQ section)
- [x] Dynamic Metafields & Metaobjects
- [x] 6 installed apps, each documented
- [x] Postman API collection (REST + GraphQL)
- [x] Working webhook listener (Product Update)
- [x] 4 active Shopify Flow automation workflows
- [x] Git repository with version control
- [x] Complete legal/policy documentation

---

##  Tech & Tools Used
- **Platform:** Shopify (Development Store)
- **Theme:** Dawn (customized, Online Store 2.0)
- **Templating:** Liquid
- **APIs:** Shopify Admin REST API, GraphQL Admin API
- **Testing:** Postman, webhook.site
- **Automation:** Shopify Flow
- **Version Control:** Git + GitHub

---

## Deliverables Achieved (Program Requirements)
- Configure a Shopify store from scratch
- Customize and deploy Shopify themes
- Build reusable Liquid sections
- Use Metafields and Metaobjects effectively
- Install and configure Shopify apps
- Manage staff access and permissions
- Consume Shopify APIs using GraphQL and REST
- Create and test webhooks
- Understand Shopify Plus concepts
- Follow production deployment and Git workflows
- Contribute to client projects independently

---

## Contact
**Developer:** Ananya Mishra
**Email:** ananyam.hestabit@gmail.com