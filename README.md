# Kiuki Agentic Commerce API  
The Kiuki Agentic Commerce API is a modern, multi-vendor e-commerce API designed specifically for LLM-powered shopping experiences. With a clean, deterministic REST architecture and built-in support for Shared Payment Tokens (SPT/SPD), Kiuki enables autonomous agents to safely create carts, update orders, calculate totals, and complete purchases across multiple independent merchants — all without exposing sensitive payment information.

Built for simplicity and reliability, the API offers a fully structured checkout lifecycle, including creating sessions, updating items, selecting fulfillment options, retrieving real-time totals, and completing orders using tokenized payment data. Each endpoint is designed to be agent-friendly: predictable schemas, explicit error codes, and stable one-shot operations that eliminate the complexity of multi-step payments or UI-dependent flows.

Kiuki’s platform is inherently multi-vendor, meaning agents can shop across a wide range of merchants in a unified format. The API abstracts away catalog variations, fulfillment differences, and payment details, giving developers a consistent interface for building intelligent shopping assistants, agent-driven automations, or autonomous purchasing systems.
Secure, scalable, and optimized for LLM reasoning, the Kiuki API brings agentic e-commerce to life — enabling frictionless purchasing experiences for real users, powered by real agents.

## Base URL  
The Kiuki.com API follows a RESTful structure with the following base URL:  
https://api.kiuki.com/v1/  
All API requests must be sent via **HTTPS** to ensure security.  

## Authentication & Security  

Kiuki.com API uses API Key-based authentication to ensure secure access to the platform. Each request must include authentication headers to validate the partner's identity.  
### 1. API Authentication Headers  

Each API request must include the following HTTP headers:  
```
X-Auth-Method: api-key
X-Api-Key: YOUR_API_KEY
X-Api-Secret: YOUR_API_SECRET
```

### 2. Example API Request
#### cURL Example

```
curl -X GET "https://api.kiuki.com/v1/payment/intent" \
      -H "X-Auth-Method: api-key" \
      -H "X-Api-Key: YOUR_API_KEY" \
      -H "X-Api-Secret: YOUR_API_SECRET"
```
### 3. Security Best Practices  
- Keep your API Key and API Secret confidential.  
- Use HTTPS for all API requests.  
- Implement rate limiting to prevent abuse.  
- Rotate API keys periodically for security. 

## API Endpoints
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




