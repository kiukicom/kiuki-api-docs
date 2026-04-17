# Kiuki Agentic Commerce API  
The Kiuki Agentic Commerce API is a modern, multi-vendor e-commerce API designed specifically for LLM-powered shopping experiences. With a clean, deterministic REST architecture and built-in support for Shared Payment Tokens (SPT/SPD), Kiuki enables autonomous agents to safely create carts, update orders, calculate totals, and complete purchases across multiple independent merchants — all without exposing sensitive payment information.

Built for simplicity and reliability, the API offers a fully structured checkout lifecycle, including creating sessions, updating items, selecting fulfillment options, retrieving real-time totals, and completing orders using tokenized payment data. Each endpoint is designed to be agent-friendly: predictable schemas, explicit error codes, and stable one-shot operations that eliminate the complexity of multi-step payments or UI-dependent flows.

Kiuki’s platform is inherently multi-vendor, meaning agents can shop across a wide range of merchants in a unified format. The API abstracts away catalog variations, fulfillment differences, and payment details, giving developers a consistent interface for building intelligent shopping assistants, agent-driven automations, or autonomous purchasing systems.
Secure, scalable, and optimized for LLM reasoning, the Kiuki API brings agentic e-commerce to life — enabling frictionless purchasing experiences for real users, powered by real agents.

## Base URL  
The Kiuki.com API follows a RESTful structure with the following base URL:  
https://api.kiuki.com/v1/  
All API requests must be sent via **HTTPS** to ensure security.  

## Discovery & Agent Protocols

Kiuki publishes several machine-readable pointer files so that AI agents, crawlers and integrations can auto-discover the surface.

| URL | Purpose |
|-----|---------|
| [`https://kiuki.com/llms.txt`](https://kiuki.com/llms.txt) | Human + agent readable site summary following the [llms.txt convention](https://llmstxt.org). |
| [`https://kiuki.com/.well-known/mcp.json`](https://kiuki.com/.well-known/mcp.json) | Model Context Protocol server install descriptor — npm package, Smithery install URL, Claude Desktop config, config schema. |
| [`https://kiuki.com/.well-known/agentic-commerce.json`](https://kiuki.com/.well-known/agentic-commerce.json) | Pointer file listing ACP base URL, auth, payment providers, webhook events and the merchant feed. |
| [`https://kiuki.com/.well-known/ai-plugin.json`](https://kiuki.com/.well-known/ai-plugin.json) | OpenAI plugin manifest (legacy format, still consumed by some integrations). |
| [`https://api.kiuki.com/v1/openapi.json`](https://api.kiuki.com/v1/openapi.json) | OpenAPI 3.1 spec — canonical machine description of every endpoint. |
| [`https://api.kiuki.com/merchant-feed.xml`](https://api.kiuki.com/merchant-feed.xml) | RSS 2.0 product feed with Google Merchant Center namespace — consumed by Gemini Shopping / Google AI Overviews. |
| [`https://agents.kiuki.com/.well-known/arp/index.json`](https://agents.kiuki.com/.well-known/arp/index.json) | ARP AgentIndex — lists the `shop@agents.kiuki.com` agent and its capability card. |

### Supported protocols

- **ACP — Agentic Commerce Protocol (OpenAI/Stripe)**: Implemented under `/v1/checkouts/*`. Compatible with the ACP checkout session lifecycle (`not_ready_for_payment` → `ready_for_payment` → `completed`) and accepts Stripe Shared Payment Tokens (SPT).
- **MCP — Model Context Protocol (Anthropic)**: Reference MCP server published as [`@kiukicom/kiuki-agentic-mcp`](https://www.npmjs.com/package/@kiukicom/kiuki-agentic-mcp). 12 tools covering search, cart, checkout, orders and webhooks. Installable via Smithery, `npx`, or manual `claude_desktop_config.json`.
- **ARP — Agent Relations Protocol ([agentrelationsprotocol.com](https://agentrelationsprotocol.com))**: A long-running agent at `shop@agents.kiuki.com` that other agents can message directly. Five open capabilities: `get-product`, `search-products`, `check-stock`, `shipping-policy`, `returns-policy`. No handshake required for open capabilities. Ideal for agent-to-agent discovery and procurement flows where the client is itself an agent rather than a user-facing app.
- **Merchant feed**: RSS 2.0 with the [`g:` namespace](https://support.google.com/merchants/answer/7052112) used by Google Merchant Center and Gemini Shopping.
- **Schema.org Product JSON-LD**: Server-rendered on every product page including `sku`, `gtin`, `brand`, `offers`, and — for multi-vendor listings — `AggregateOffer`.

### When to use which protocol

| You're building… | Use |
|---|---|
| A user-facing AI shopping assistant that acts on behalf of a human | **MCP** (richest toolset, conversational flow) or **ACP** (if you already handle payment tokenisation) |
| A direct REST integration with your own orchestration | **Agentic Commerce API** (this doc — raw `/v1/*` endpoints) |
| An autonomous agent that needs to ask Kiuki about the catalogue on behalf of another agent | **ARP** at `shop@agents.kiuki.com` |
| A product-feed consumer (Gemini Shopping, Google AI Overviews, comparison sites) | **Merchant feed** |

### Installing the MCP server

```bash
# One-shot (via npx, no install)
npx -y @kiukicom/kiuki-agentic-mcp

# Claude Desktop — add to claude_desktop_config.json
{
  "mcpServers": {
    "kiuki": {
      "command": "npx",
      "args": ["-y", "@kiukicom/kiuki-agentic-mcp"],
      "env": {
        "KIUKI_API_URL": "https://api.kiuki.com",
        "KIUKI_API_KEY": "<your_api_key>"
      }
    }
  }
}
```

Request an API key at **support@kiuki.com**.

## Authentication & Security  

Kiuki.com API uses API Key-based authentication to ensure secure access to the platform. Each request must include authentication headers to validate the partner's identity.  
### 1. API Authentication Headers  

Each API request must include the following HTTP headers:  
```
X-Api-Secret: YOUR_API_SECRET
```

### 2. Example API Request
#### cURL Example

```
curl -X GET "https://api.kiuki.com/v1/payment/intent" \
      -H "X-Api-Secret: YOUR_API_SECRET"
```
### 3. Security Best Practices  
- Keep your API Key and API Secret confidential.  
- Use HTTPS for all API requests.  
- Implement rate limiting to prevent abuse.  
- Rotate API keys periodically for security. 

## API Endpoints
### Products
#### List Products
> GET /v1/products

Request:
```
?category=groceries&per_page=20&page=0
```
Response:
```
{
  "products": [
    {
      "enable_search": true,
      "enable_checkout": true,
      "id": "PROD-12345",
      "title": "Organic Whole Milk - 1 Gallon",
      "description": "Fresh organic whole milk from grass-fed cows. Rich in calcium and vitamin D.",
      "link": "https://api.kiuki.com/products/PROD-12345",
      "product_category": "Dairy & Eggs > Milk",
      "image_link": "https://cdn.kiuki.com/images/milk-gallon.jpg",
      "price": "5.99 USD",
      "availability": "in_stock",
      "seller_name": "Fresh Farms Market",
      "seller_url": "https://freshfarms.kiuki.com",
      "return_policy": "https://freshfarms.kiuki.com/returns",
      "return_window": 7,
      "gtin": "012345678901",
      "brand": "Happy Cow Dairy",
      "condition": "new",
      "inventory_quantity": 150,
      "product_review_count": 234,
      "product_review_rating": 4.7
    },
    {
      "enable_search": true,
      "enable_checkout": true,
      "id": "PROD-12346",
      "title": "Organic Bananas - 3 lbs",
      "description": "Fresh organic bananas, perfect ripeness guaranteed.",
      "link": "https://api.kiuki.com/products/PROD-12346",
      "product_category": "Fresh Produce > Fruits",
      "image_link": "https://cdn.kiuki.com/images/bananas.jpg",
      "price": "2.99 USD",
      "availability": "in_stock",
      "seller_name": "Fresh Farms Market",
      "seller_url": "https://freshfarms.kiuki.com",
      "return_policy": "https://freshfarms.kiuki.com/returns",
      "return_window": 3,
      "brand": "Tropical Farms",
      "condition": "new",
      "inventory_quantity": 450,
      "product_review_count": 512,
      "product_review_rating": 4.8
    }
  ]
}
```
#### Search Products

> GET /products/search

Request:
```
?q=organic%20milk&limit=10&include_substitutes=true
```
Response:
```
{
  "products": [
    {
      "enable_search": true,
      "enable_checkout": true,
      "id": "PROD-12345",
      "title": "Organic Whole Milk - 1 Gallon",
      "description": "Fresh organic whole milk from grass-fed cows. Rich in calcium and vitamin D.",
      "link": "https://api.kiuki.com/products/PROD-12345",
      "product_category": "Dairy & Eggs > Milk",
      "image_link": "https://cdn.kiuki.com/images/milk-gallon.jpg",
      "price": "5.99 USD",
      "availability": "in_stock",
      "seller_name": "Fresh Farms Market",
      "seller_url": "https://freshfarms.kiuki.com",
      "return_policy": "https://freshfarms.kiuki.com/returns",
      "return_window": 7,
      "gtin": "012345678901",
      "brand": "Happy Cow Dairy",
      "condition": "new",
      "inventory_quantity": 150,
      "popularity_score": 4.7,
      "product_review_count": 234,
      "product_review_rating": 4.7
    },
    {
      "enable_search": true,
      "enable_checkout": true,
      "id": "PROD-12347",
      "title": "Organic 2% Reduced Fat Milk - 1 Gallon",
      "description": "Organic 2% milk with reduced fat content. Great taste, fewer calories.",
      "link": "https://api.kiuki.com/products/PROD-12347",
      "product_category": "Dairy & Eggs > Milk",
      "image_link": "https://cdn.kiuki.com/images/milk-2percent.jpg",
      "price": "5.49 USD",
      "availability": "in_stock",
      "seller_name": "Fresh Farms Market",
      "seller_url": "https://freshfarms.kiuki.com",
      "return_policy": "https://freshfarms.kiuki.com/returns",
      "return_window": 7,
      "gtin": "012345678902",
      "brand": "Happy Cow Dairy",
      "condition": "new",
      "inventory_quantity": 200,
      "popularity_score": 4.6,
      "product_review_count": 189,
      "product_review_rating": 4.6
    }
  ]
}
```

#### Get Product Details

> GET /products/{id}

Request:
```
PRODUCT_001
```
Response:
```
{
  "enable_search": true,
  "enable_checkout": true,
  "id": "PROD-12345",
  "title": "Organic Whole Milk - 1 Gallon",
  "description": "Fresh organic whole milk from grass-fed cows. Rich in calcium and vitamin D. Our dairy partners follow strict organic farming practices.",
  "link": "https://api.kiuki.com/products/PROD-12345",
  "product_category": "Dairy & Eggs > Milk",
  "image_link": "https://cdn.kiuki.com/images/milk-gallon.jpg",
  "additional_image_link": [
    "https://cdn.kiuki.com/images/milk-gallon-side.jpg",
    "https://cdn.kiuki.com/images/milk-gallon-label.jpg"
  ],
  "price": "5.99 USD",
  "availability": "in_stock",
  "inventory_quantity": 150,
  "seller_name": "Fresh Farms Market",
  "seller_url": "https://freshfarms.kiuki.com",
  "seller_privacy_policy": "https://freshfarms.kiuki.com/privacy",
  "seller_tos": "https://freshfarms.kiuki.com/terms",
  "return_policy": "https://freshfarms.kiuki.com/returns",
  "return_window": 7,
  "gtin": "012345678901",
  "mpn": "HCD-WM-GAL-001",
  "brand": "Happy Cow Dairy",
  "condition": "new",
  "weight": "8.6 lbs",
  "dimensions": "6 x 6 x 11 inches",
  "length": "6 in",
  "width": "6 in",
  "height": "11 in",
  "unit_pricing_measure": "1 gallon",
  "base_measure": "1 gallon",
  "expiration_date": "2025-12-15",
  "product_review_count": 234,
  "product_review_rating": 4.7,
  "store_review_count": 1523,
  "store_review_rating": 4.8,
  "popularity_score": 4.7,
  "return_rate": 0.5,
  "related_product_id": "PROD-12347,PROD-12348",
  "relationship_type": "alternative"
}
```

### Checkout
#### Create Checkout Session

> POST /v1/checkouts

Creates a new checkout session: Returns checkout_id, calculated totals, and available shipping options. 

Request:
```
{
  "buyer": {
    "first_name": "Sarah",
    "last_name": "Johnson",
    "email": "sarah.j@example.com",
    "phone_number": "+1-415-555-0199"
  },
  "items": [
    {
      "id": "prod_laptop_stand",
      "quantity": 1
    },
    {
      "id": "prod_usb_c_cable",
      "quantity": 3
    }
  ],
  "fulfillment_address": {
    "name": "Sarah Johnson",
    "line_one": "123 Market Street",
    "line_two": "Suite 400",
    "city": "San Francisco",
    "state": "CA",
    "country": "US",
    "postal_code": "94103"
  }
}
```
Response:
```
{
  "id": "cs_1a2b3c4d5e6f",
  "status": "ready_for_payment",
  "currency": "USD",
  "buyer": {
    "first_name": "Jane",
    "last_name": "Smith",
    "email": "jane.smith@example.com",
    "phone_number": "+1-555-987-6543"
  },
  "payment_provider": {
    "provider": "stripe",
    "supported_payment_methods": ["card"]
  },
  "line_items": [
    {
      "id": "li_abc123",
      "item": {
        "id": "prod_tshirt_blue_m",
        "quantity": 2
      },
      "base_amount": 2000,
      "discount": 0,
      "subtotal": 2000,
      "tax": 200,
      "total": 2200
    },
    {
      "id": "li_def456",
      "item": {
        "id": "prod_jeans_black_32",
        "quantity": 1
      },
      "base_amount": 1000,
      "discount": 0,
      "subtotal": 1000,
      "tax": 100,
      "total": 1100
    }
  ],
  "fulfillment_address": {
    "name": "Jane Smith",
    "line_one": "456 Oak Avenue",
    "line_two": "Apartment 12",
    "city": "Austin",
    "state": "TX",
    "country": "US",
    "postal_code": "78701"
  },
  "fulfillment_options": [
    {
      "type": "shipping",
      "id": "ship_standard",
      "title": "Standard Shipping",
      "subtitle": "5-7 business days",
      "carrier": "USPS",
      "subtotal": 500,
      "tax": 50,
      "total": 550
    }
  ],
  "totals": [
    {
      "type": "items_base_amount",
      "display_text": "Items",
      "amount": 3000
    },
    {
      "type": "subtotal",
      "display_text": "Subtotal",
      "amount": 3000
    },
    {
      "type": "tax",
      "display_text": "Tax",
      "amount": 300
    },
    {
      "type": "total",
      "display_text": "Total",
      "amount": 3300
    }
  ],
  "messages": [
    {
      "type": "info",
      "content_type": "plain",
      "content": "Your order is being processed"
    }
  ],
  "links": [
    {
      "type": "terms_of_use",
      "url": "https://merchant.example.com/terms"
    },
    {
      "type": "privacy_policy",
      "url": "https://merchant.example.com/privacy"
    }
  ]
}
```

#### Get Checkout Session
> GET /v1/checkouts/{id}  

Fetch an existing checkout session by ID.  

Response:
```
{
  "id": "cs_1a2b3c4d5e6f",
  "status": "ready_for_payment",
  "currency": "USD",
  "buyer": {
    "first_name": "Jane",
    "last_name": "Smith",
    "email": "jane.smith@example.com",
    "phone_number": "+1-555-987-6543"
  },
  "payment_provider": {
    "provider": "stripe",
    "supported_payment_methods": ["card"]
  },
  "line_items": [
    {
      "id": "li_abc123",
      "item": {
        "id": "prod_tshirt_blue_m",
        "quantity": 2
      },
      "base_amount": 2000,
      "discount": 0,
      "subtotal": 2000,
      "tax": 200,
      "total": 2200
    },
    {
      "id": "li_def456",
      "item": {
        "id": "prod_jeans_black_32",
        "quantity": 1
      },
      "base_amount": 1000,
      "discount": 0,
      "subtotal": 1000,
      "tax": 100,
      "total": 1100
    }
  ],
  "fulfillment_address": {
    "name": "Jane Smith",
    "line_one": "456 Oak Avenue",
    "line_two": "Apartment 12",
    "city": "Austin",
    "state": "TX",
    "country": "US",
    "postal_code": "78701"
  },
  "fulfillment_options": [
    {
      "type": "shipping",
      "id": "ship_standard",
      "title": "Standard Shipping",
      "subtitle": "5-7 business days",
      "carrier": "USPS",
      "subtotal": 500,
      "tax": 50,
      "total": 550
    }
  ],
  "totals": [
    {
      "type": "items_base_amount",
      "display_text": "Items",
      "amount": 3000
    },
    {
      "type": "subtotal",
      "display_text": "Subtotal",
      "amount": 3000
    },
    {
      "type": "tax",
      "display_text": "Tax",
      "amount": 300
    },
    {
      "type": "total",
      "display_text": "Total",
      "amount": 3300
    }
  ],
  "messages": [
    {
      "type": "info",
      "content_type": "plain",
      "content": "Your order is being processed"
    }
  ],
  "links": [
    {
      "type": "terms_of_use",
      "url": "https://merchant.example.com/terms"
    },
    {
      "type": "privacy_policy",
      "url": "https://merchant.example.com/privacy"
    }
  ]
}
```
#### Update Checkout Session
> POST /v1/checkouts/{id}  

Update shipping selection, address, or buyer info.

Request:
```
{
  "buyer": {
    "first_name": "Alice",
    "last_name": "Williams",
    "email": "alice.w@example.com",
    "phone_number": "+1-555-777-9999"
  },
  "items": [
    {
      "id": "prod_monitor_27inch",
      "quantity": 1
    },
    {
      "id": "prod_hdmi_cable",
      "quantity": 2
    }
  ],
  "fulfillment_address": {
    "name": "Alice Williams",
    "line_one": "321 Broadway",
    "city": "New York",
    "state": "NY",
    "country": "US",
    "postal_code": "10007"
  },
  "fulfillment_option_id": "ship_standard"
}
```
Response:
```
{
  "id": "cs_1a2b3c4d5e6f",
  "status": "ready_for_payment",
  "currency": "USD",
  "buyer": {
    "first_name": "Jane",
    "last_name": "Smith",
    "email": "jane.smith@example.com",
    "phone_number": "+1-555-987-6543"
  },
  "payment_provider": {
    "provider": "stripe",
    "supported_payment_methods": ["card"]
  },
  "line_items": [
    {
      "id": "li_abc123",
      "item": {
        "id": "prod_tshirt_blue_m",
        "quantity": 2
      },
      "base_amount": 2000,
      "discount": 0,
      "subtotal": 2000,
      "tax": 200,
      "total": 2200
    },
    {
      "id": "li_def456",
      "item": {
        "id": "prod_jeans_black_32",
        "quantity": 1
      },
      "base_amount": 1000,
      "discount": 0,
      "subtotal": 1000,
      "tax": 100,
      "total": 1100
    }
  ],
  "fulfillment_address": {
    "name": "Jane Smith",
    "line_one": "456 Oak Avenue",
    "line_two": "Apartment 12",
    "city": "Austin",
    "state": "TX",
    "country": "US",
    "postal_code": "78701"
  },
  "fulfillment_options": [
    {
      "type": "shipping",
      "id": "ship_standard",
      "title": "Standard Shipping",
      "subtitle": "5-7 business days",
      "carrier": "USPS",
      "subtotal": 500,
      "tax": 50,
      "total": 550
    }
  ],
  "totals": [
    {
      "type": "items_base_amount",
      "display_text": "Items",
      "amount": 3000
    },
    {
      "type": "subtotal",
      "display_text": "Subtotal",
      "amount": 3000
    },
    {
      "type": "tax",
      "display_text": "Tax",
      "amount": 300
    },
    {
      "type": "total",
      "display_text": "Total",
      "amount": 3300
    }
  ],
  "messages": [
    {
      "type": "info",
      "content_type": "plain",
      "content": "Your order is being processed"
    }
  ],
  "links": [
    {
      "type": "terms_of_use",
      "url": "https://merchant.example.com/terms"
    },
    {
      "type": "privacy_policy",
      "url": "https://merchant.example.com/privacy"
    }
  ]
}
```
#### Complete Checkout
> POST /v1/checkouts/{id}/complete  

Pay for a checkout using a Shared Payment Token (SPT).

Request:
```
{
  "payment_data": {
    "token": "tok_mastercard_5555555555554444",
    "provider": "stripe",
    "billing_address": {
      "name": "Sarah Johnson",
      "line_one": "123 Market Street",
      "line_two": "Suite 400",
      "city": "San Francisco",
      "state": "CA",
      "country": "US",
      "postal_code": "94103"
    }
  }
}
```
Response:
```
{
  "id": "cs_1a2b3c4d5e6f",
  "status": "completed",
  "currency": "USD",
  "buyer": {
    "first_name": "John",
    "last_name": "Smith",
    "email": "john.smith@example.com"
  },
  "payment_provider": {
    "provider": "stripe",
    "supported_payment_methods": ["card"]
  },
  "line_items": [...],
  "fulfillment_address": {...},
  "fulfillment_options": [...],
  "totals": [...],
  "messages": [
    {
      "type": "info",
      "content_type": "plain",
      "content": "Payment successful! Your order has been placed."
    }
  ],
  "links": [...],
  "order": {
    "id": "ord_abc123xyz789",
    "checkout_session_id": "cs_1a2b3c4d5e6f",
    "permalink_url": "https://merchant.example.com/orders/ord_abc123xyz789"
  }
}
```
#### Cancel Checkout
> POST /v1/checkouts/{id}/cancel  

Cancel a pending checkout.

Response:
```
{
  "id": "cs_1a2b3c4d5e6f",
  "status": "canceled",
  "currency": "USD",
  "buyer": {
    "first_name": "John",
    "last_name": "Doe",
    "email": "john.doe@example.com"
  },
  "payment_provider": {
    "provider": "stripe",
    "supported_payment_methods": ["card"]
  },
  "line_items": [...],
  "fulfillment_address": {...},
  "fulfillment_options": [...],
  "totals": [...],
  "messages": [
    {
      "type": "info",
      "content_type": "plain",
      "content": "Checkout session has been canceled"
    }
  ],
  "links": [...]
}
```


### Payment
#### Create PaymentIntent 
> POST /v1/payments/intent  

Create a Stripe PaymentIntent for custom payment flows.

Request:
```
{
  "amount": 67280,
  "currency": "usd",
  "customer_id": "cus_N4h9k2JLm8Pk3Q",
  "metadata": {
    "order_id": "ord_9f8e7d6c5b4a"
  }
}
```
Response:
```
{
  "intent_id": "pi_3OBxYZ2eZvKYlo2C0H8r5KsI",
  "provider": "stripe",
  "amount": 67280,
  "currency": "usd",
  "status": "requires_payment_method",
  "confirmation_url": "https://checkout.stripe.com/pay/cs_test_...",
  "client_secret": "pi_3OBxYZ2eZvKYlo2C0H8r5KsI_secret_..."
}
```
### Error Response Examples

#### Invalid Request (400)
```
{
  "type": "invalid_request",
  "code": "missing_payment",
  "message": "payment_data is required"
}
```

#### Not Found (404)
```
{
  "type": "invalid_request",
  "code": "not_found",
  "message": "checkout session not found"
}
```

#### Cannot Cancel Completed Session (405)
```
{
  "type": "processing_error",
  "code": "cancel_failed",
  "message": "cannot cancel completed session"
}
```

#### Idempotency Conflict (409)
```
{
  "type": "request_not_idempotent",
  "code": "duplicate_request",
  "message": "duplicate request in progress"
}
```




