# Imagegenerationapp

# KnitCrafts Platform - API Specifications
## Version 1.0 - OpenAPI 3.0

---

## Table of Contents
1. [API Overview](#api-overview)
2. [Authentication](#authentication)
3. [Common Patterns](#common-patterns)
4. [Endpoint Specifications](#endpoint-specifications)
5. [Data Models](#data-models)
6. [Error Codes](#error-codes)
7. [Rate Limiting](#rate-limiting)
8. [Webhooks](#webhooks)

---

## 1. API Overview

### Base URL
```
Production: https://api.knitcrafts.com/v1
Staging: https://api-staging.knitcrafts.com/v1
Development: http://localhost:3000/api/v1
```

### API Characteristics
- **Protocol**: HTTPS only (HTTP redirects to HTTPS)
- **Format**: JSON (application/json)
- **Authentication**: JWT Bearer tokens
- **Versioning**: URI versioning (/v1, /v2, etc.)
- **Rate Limiting**: 1000 requests per hour per user
- **Pagination**: Cursor-based and offset-based
- **Compression**: gzip supported

### Request Headers
```
Content-Type: application/json
Authorization: Bearer <jwt_token>
Accept: application/json
X-API-Version: 1.0
X-Request-ID: <unique_request_id>
```

### Response Headers
```
Content-Type: application/json
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1640995200
X-Request-ID: <unique_request_id>
```

---

## 2. Authentication

### 2.1 Register User

**Endpoint**: `POST /auth/register`

**Description**: Register a new user account

**Request Body**:
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "first_name": "John",
  "last_name": "Doe",
  "role": "customer",
  "phone": "+1234567890"
}
```

**Validation Rules**:
- `email`: Required, valid email format, unique
- `password`: Required, min 8 chars, must contain uppercase, lowercase, number, special char
- `first_name`: Required, max 100 chars
- `last_name`: Required, max 100 chars
- `role`: Required, enum: ['customer', 'artist', 'organizer']
- `phone`: Optional, valid phone format

**Success Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "email": "user@example.com",
      "first_name": "John",
      "last_name": "Doe",
      "role": "customer",
      "email_verified": false,
      "created_at": "2024-01-15T10:30:00Z"
    },
    "tokens": {
      "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "expires_in": 3600
    }
  },
  "message": "Registration successful. Please verify your email."
}
```

**Error Responses**:
- `400 Bad Request`: Invalid input data
- `409 Conflict`: Email already exists

---

### 2.2 Login User

**Endpoint**: `POST /auth/login`

**Description**: Authenticate user and receive JWT tokens

**Request Body**:
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}
```

**Success Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "email": "user@example.com",
      "first_name": "John",
      "last_name": "Doe",
      "role": "customer",
      "email_verified": true
    },
    "tokens": {
      "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "expires_in": 3600
    }
  },
  "message": "Login successful"
}
```

**Error Responses**:
- `401 Unauthorized`: Invalid credentials
- `403 Forbidden`: Account suspended or email not verified

---

### 2.3 Refresh Token

**Endpoint**: `POST /auth/refresh-token`

**Description**: Get new access token using refresh token

**Request Body**:
```json
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Success Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expires_in": 3600
  }
}
```

---

### 2.4 Logout

**Endpoint**: `POST /auth/logout`

**Description**: Invalidate current tokens

**Headers**: `Authorization: Bearer <access_token>`

**Success Response** (200 OK):
```json
{
  "success": true,
  "message": "Logout successful"
}
```

---

### 2.5 Forgot Password

**Endpoint**: `POST /auth/forgot-password`

**Description**: Request password reset email

**Request Body**:
```json
{
  "email": "user@example.com"
}
```

**Success Response** (200 OK):
```json
{
  "success": true,
  "message": "Password reset email sent"
}
```

---

### 2.6 Reset Password

**Endpoint**: `POST /auth/reset-password`

**Description**: Reset password using token from email

**Request Body**:
```json
{
  "token": "reset_token_from_email",
  "new_password": "NewSecurePass123!"
}
```

**Success Response** (200 OK):
```json
{
  "success": true,
  "message": "Password reset successful"
}
```

---

## 3. Common Patterns

### 3.1 Pagination

#### Offset-Based Pagination
```
GET /products?page=1&limit=20
```

**Response**:
```json
{
  "success": true,
  "data": {
    "items": [...],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 156,
      "total_pages": 8,
      "has_next": true,
      "has_prev": false
    }
  }
}
```

#### Cursor-Based Pagination
```
GET /products?cursor=eyJpZCI6IjEyMyJ9&limit=20
```

**Response**:
```json
{
  "success": true,
  "data": {
    "items": [...],
    "pagination": {
      "next_cursor": "eyJpZCI6IjE0MyJ9",
      "prev_cursor": "eyJpZCI6IjEwMyJ9",
      "has_next": true,
      "has_prev": true
    }
  }
}
```

### 3.2 Filtering

```
GET /products?category=home-decor&min_price=50&max_price=150&tags=handmade,cotton
```

**Common Filter Parameters**:
- `category`: Filter by category
- `min_price`, `max_price`: Price range
- `tags`: Comma-separated tags
- `search`: Full-text search
- `status`: Filter by status
- `created_after`, `created_before`: Date range

### 3.3 Sorting

```
GET /products?sort=price_asc
GET /products?sort=created_at_desc
```

**Common Sort Options**:
- `price_asc`, `price_desc`
- `created_at_asc`, `created_at_desc`
- `rating_asc`, `rating_desc`
- `popularity_desc`

### 3.4 Field Selection

```
GET /products?fields=id,title,price,primary_image
```

---

## 4. Endpoint Specifications

### 4.1 Products API

#### 4.1.1 List Products

**Endpoint**: `GET /products`

**Description**: Get paginated list of products with filters

**Query Parameters**:
```
page: integer (default: 1)
limit: integer (default: 20, max: 100)
category: string
min_price: number
max_price: number
tags: string (comma-separated)
artist_id: uuid
search: string
sort: string (default: created_at_desc)
status: string (default: published)
```

**Success Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "products": [
      {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "title": "Handmade Crochet Blanket",
        "description": "Beautiful handmade blanket...",
        "price": 89.99,
        "currency": "USD",
        "inventory_quantity": 5,
        "is_made_to_order": false,
        "primary_image": {
          "url": "https://cdn.knitcrafts.com/products/blanket-1.jpg",
          "alt": "Blue crochet blanket"
        },
        "artist": {
          "id": "660e8400-e29b-41d4-a716-446655440001",
          "shop_name": "Cozy Creations",
          "profile_image": "https://cdn.knitcrafts.com/artists/profile-1.jpg",
          "rating": 4.8
        },
        "category": "home-decor",
        "tags": ["blanket", "handmade", "cotton"],
        "rating": 4.9,
        "reviews_count": 127,
        "favorites_count": 45,
        "created_at": "2024-01-10T10:30:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 156,
      "total_pages": 8,
      "has_next": true,
      "has_prev": false
    }
  }
}
```

---

#### 4.1.2 Get Product Details

**Endpoint**: `GET /products/:id`

**Description**: Get detailed information about a specific product

**Path Parameters**:
- `id`: Product UUID

**Success Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "title": "Handmade Crochet Blanket",
    "description": "Beautiful handmade blanket with intricate patterns...",
    "price": 89.99,
    "currency": "USD",
    "inventory_quantity": 5,
    "is_made_to_order": false,
    "materials": ["100% cotton yarn", "polyester filling"],
    "dimensions": {
      "length": 60,
      "width": 48,
      "unit": "inches"
    },
    "weight": 2.5,
    "care_instructions": "Hand wash cold, lay flat to dry",
    "production_time_days": 3,
    "category": "home-decor",
    "tags": ["blanket", "handmade", "cotton", "cozy"],
    "images": [
      {
        "id": "img-001",
        "url": "https://cdn.knitcrafts.com/products/blanket-1.jpg",
        "alt": "Blue crochet blanket - front view",
        "is_primary": true,
        "display_order": 0
      },
      {
        "id": "img-002",
        "url": "https://cdn.knitcrafts.com/products/blanket-2.jpg",
        "alt": "Blue crochet blanket - detail",
        "is_primary": false,
        "display_order": 1
      }
    ],
    "variations": [
      {
        "id": "var-001",
        "name": "Color",
        "value": "Blue",
        "price_adjustment": 0,
        "inventory_quantity": 3,
        "sku": "BLANKET-BLUE-001"
      },
      {
        "id": "var-002",
        "name": "Color",
        "value": "Pink",
        "price_adjustment": 5.00,
        "inventory_quantity": 2,
        "sku": "BLANKET-PINK-001"
      }
    ],
    "artist": {
      "id": "660e8400-e29b-41d4-a716-446655440001",
      "shop_name": "Cozy Creations",
      "bio": "Creating cozy handmade items since 2020...",
      "profile_image": "https://cdn.knitcrafts.com/artists/profile-1.jpg",
      "rating": 4.8,
      "total_sales": 1250,
      "member_since": "2020-03-15T00:00:00Z"
    },
    "rating": 4.9,
    "reviews_count": 127,
    "favorites_count": 45,
    "views_count": 3421,
    "status": "published",
    "created_at": "2024-01-10T10:30:00Z",
    "updated_at": "2024-01-15T14:20:00Z"
  }
}
```

**Error Responses**:
- `404 Not Found`: Product not found

---

#### 4.1.3 Create Product

**Endpoint**: `POST /products`

**Description**: Create a new product (Artist only)

**Headers**: `Authorization: Bearer <access_token>`

**Request Body**:
```json
{
  "title": "Handmade Crochet Blanket",
  "description": "Beautiful handmade blanket with intricate patterns",
  "price": 89.99,
  "currency": "USD",
  "inventory_quantity": 5,
  "is_made_to_order": false,
  "materials": ["100% cotton yarn", "polyester filling"],
  "dimensions": {
    "length": 60,
    "width": 48,
    "unit": "inches"
  },
  "weight": 2.5,
  "care_instructions": "Hand wash cold, lay flat to dry",
  "production_time_days": 3,
  "category": "home-decor",
  "tags": ["blanket", "handmade", "cotton", "cozy"],
  "status": "draft"
}
```

**Success Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "title": "Handmade Crochet Blanket",
    "status": "draft",
    "created_at": "2024-01-15T10:30:00Z"
  },
  "message": "Product created successfully"
}
```

**Error Responses**:
- `400 Bad Request`: Invalid input data
- `401 Unauthorized`: Not authenticated
- `403 Forbidden`: Not an artist

---

#### 4.1.4 Update Product

**Endpoint**: `PUT /products/:id`

**Description**: Update an existing product (Artist only, own products)

**Headers**: `Authorization: Bearer <access_token>`

**Path Parameters**:
- `id`: Product UUID

**Request Body**: Same as Create Product (partial updates allowed)

**Success Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "title": "Handmade Crochet Blanket",
    "updated_at": "2024-01-15T14:20:00Z"
  },
  "message": "Product updated successfully"
}
```

**Error Responses**:
- `400 Bad Request`: Invalid input data
- `401 Unauthorized`: Not authenticated
- `403 Forbidden`: Not the product owner
- `404 Not Found`: Product not found

---

#### 4.1.5 Delete Product

**Endpoint**: `DELETE /products/:id`

**Description**: Delete a product (Artist only, own products)

**Headers**: `Authorization: Bearer <access_token>`

**Path Parameters**:
- `id`: Product UUID

**Success Response** (204 No Content)

**Error Responses**:
- `401 Unauthorized`: Not authenticated
- `403 Forbidden`: Not the product owner
- `404 Not Found`: Product not found
- `409 Conflict`: Product has pending orders

---

#### 4.1.6 Upload Product Images

**Endpoint**: `POST /products/:id/images`

**Description**: Upload images for a product

**Headers**: 
```
Authorization: Bearer <access_token>
Content-Type: multipart/form-data
```

**Request Body** (multipart/form-data):
```
images: file[] (max 10 files, max 5MB each)
```

**Success Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "images": [
      {
        "id": "img-001",
        "url": "https://cdn.knitcrafts.com/products/blanket-1.jpg",
        "display_order": 0
      }
    ]
  },
  "message": "Images uploaded successfully"
}
```

---

#### 4.1.7 Get Product Reviews

**Endpoint**: `GET /products/:id/reviews`

**Description**: Get reviews for a specific product

**Query Parameters**:
```
page: integer (default: 1)
limit: integer (default: 20)
sort: string (default: created_at_desc)
rating: integer (filter by rating 1-5)
```

**Success Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "reviews": [
      {
        "id": "rev-001",
        "user": {
          "id": "user-001",
          "first_name": "Jane",
          "last_name": "D.",
          "profile_image": "https://cdn.knitcrafts.com/users/profile-1.jpg"
        },
        "rating": 5,
        "title": "Absolutely beautiful!",
        "comment": "This blanket exceeded my expectations...",
        "is_verified_purchase": true,
        "helpful_count": 12,
        "images": [
          {
            "url": "https://cdn.knitcrafts.com/reviews/review-img-1.jpg"
          }
        ],
        "created_at": "2024-01-12T15:30:00Z"
      }
    ],
    "summary": {
      "average_rating": 4.9,
      "total_reviews": 127,
      "rating_distribution": {
        "5": 110,
        "4": 12,
        "3": 3,
        "2": 1,
        "1": 1
      }
    },
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 127,
      "total_pages": 7
    }
  }
}
```

---

#### 4.1.8 Add Product Review

**Endpoint**: `POST /products/:id/reviews`

**Description**: Add a review for a product (requires purchase)

**Headers**: `Authorization: Bearer <access_token>`

**Request Body**:
```json
{
  "rating": 5,
  "title": "Absolutely beautiful!",
  "comment": "This blanket exceeded my expectations. The quality is outstanding and the colors are vibrant."
}
```

**Success Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "id": "rev-001",
    "rating": 5,
    "created_at": "2024-01-15T10:30:00Z"
  },
  "message": "Review added successfully"
}
```

**Error Responses**:
- `400 Bad Request`: Invalid input
- `401 Unauthorized`: Not authenticated
- `403 Forbidden`: Haven't purchased this product
- `409 Conflict`: Already reviewed this product

---

### 4.2 Cart API

#### 4.2.1 Get Cart

**Endpoint**: `GET /cart`

**Description**: Get current user's cart contents

**Headers**: `Authorization: Bearer <access_token>`

**Success Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "id": "cart-001",
    "items": [
      {
        "id": "cart-item-001",
        "product": {
          "id": "550e8400-e29b-41d4-a716-446655440000",
          "title": "Handmade Crochet Blanket",
          "price": 89.99,
          "primary_image": "https://cdn.knitcrafts.com/products/blanket-1.jpg",
          "artist": {
            "id": "artist-001",
            "shop_name": "Cozy Creations"
          }
        },
        "variation": {
          "id": "var-001",
          "name": "Color",
          "value": "Blue"
        },
        "quantity": 2,
        "unit_price": 89.99,
        "total_price": 179.98
      }
    ],
    "summary": {
      "subtotal": 179.98,
      "shipping": 0.00,
      "tax": 0.00,
      "total": 179.98,
      "currency": "USD",
      "item_count": 2
    },
    "updated_at": "2024-01-15T10:30:00Z"
  }
}
```

---

#### 4.2.2 Add to Cart

**Endpoint**: `POST /cart/items`

**Description**: Add an item to cart

**Headers**: `Authorization: Bearer <access_token>`

**Request Body**:
```json
{
  "product_id": "550e8400-e29b-41d4-a716-446655440000",
  "variation_id": "var-001",
  "quantity": 2
}
```

**Success Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "cart_item_id": "cart-item-001",
    "quantity": 2
  },
  "message": "Item added to cart"
}
```

**Error Responses**:
- `400 Bad Request`: Invalid product or quantity
- `409 Conflict`: Insufficient inventory

---

#### 4.2.3 Update Cart Item

**Endpoint**: `PUT /cart/items/:id`

**Description**: Update cart item quantity

**Headers**: `Authorization: Bearer <access_token>`

**Request Body**:
```json
{
  "quantity": 3
}
```

**Success Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "cart_item_id": "cart-item-001",
    "quantity": 3
  },
  "message": "Cart item updated"
}
```

---

#### 4.2.4 Remove from Cart

**Endpoint**: `DELETE /cart/items/:id`

**Description**: Remove an item from cart

**Headers**: `Authorization: Bearer <access_token>`

**Success Response** (204 No Content)

---

#### 4.2.5 Clear Cart

**Endpoint**: `DELETE /cart`

**Description**: Remove all items from cart

**Headers**: `Authorization: Bearer <access_token>`

**Success Response** (204 No Content)

---

### 4.3 Orders API

#### 4.3.1 Create Order

**Endpoint**: `POST /orders`

**Description**: Create a new order from cart

**Headers**: `Authorization: Bearer <access_token>`

**Request Body**:
```json
{
  "shipping_address": {
    "first_name": "John",
    "last_name": "Doe",
    "address_line1": "123 Main St",
    "address_line2": "Apt 4B",
    "city": "New York",
    "state": "NY",
    "postal_code": "10001",
    "country": "US",
    "phone": "+1234567890"
  },
  "billing_address": {
    "same_as_shipping": true
  },
  "shipping_method": "standard",
  "payment_method_id": "pm_1234567890",
  "notes": "Please leave at door"
}
```

**Success Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "order": {
      "id": "order-001",
      "order_number": "KNC-2024-001234",
      "status": "pending",
      "total": 189.98,
      "currency": "USD",
      "created_at": "2024-01-15T10:30:00Z"
    },
    "payment": {
      "status": "processing",
      "payment_intent_id": "pi_1234567890"
    }
  },
  "message": "Order created successfully"
}
```

---

#### 4.3.2 Get Order Details

**Endpoint**: `GET /orders/:id`

**Description**: Get detailed information about an order

**Headers**: `Authorization: Bearer <access_token>`

**Success Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "id": "order-001",
    "order_number": "KNC-2024-001234",
    "status": "shipped",
    "items": [
      {
        "id": "order-item-001",
        "product": {
          "id": "product-001",
          "title": "Handmade Crochet Blanket",
          "primary_image": "https://cdn.knitcrafts.com/products/blanket-1.jpg"
        },
        "artist": {
          "id": "artist-001",
          "shop_name": "Cozy Creations"
        },
        "variation": {
          "name": "Color",
          "value": "Blue"
        },
        "quantity": 2,
        "unit_price": 89.99,
        "total_price": 179.98
      }
    ],
    "summary": {
      "subtotal": 179.98,
      "shipping": 10.00,
      "tax": 15.00,
      "total": 204.98,
      "currency": "USD"
    },
    "shipping_address": {
      "first_name": "John",
      "last_name": "Doe",
      "address_line1": "123 Main St",
      "city": "New York",
      "state": "NY",
      "postal_code": "10001",
      "country": "US"
    },
    "tracking": {
      "carrier": "USPS",
      "tracking_number": "9400111899562537289417",
      "tracking_url": "https://tools.usps.com/go/TrackConfirmAction?tLabels=9400111899562537289417",
      "estimated_delivery": "2024-01-20T00:00:00Z"
    },
    "timeline": [
      {
        "status": "pending",
        "timestamp": "2024-01-15T10:30:00Z"
      },
      {
        "status": "processing",
        "timestamp": "2024-01-15T11:00:00Z"
      },
      {
        "status": "shipped",
        "timestamp": "2024-01-16T14:30:00Z"
      }
    ],
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-16T14:30:00Z"
  }
}
```

---

#### 4.3.3 List Orders

**Endpoint**: `GET /orders`

**Description**: Get list of user's orders

**Headers**: `Authorization: Bearer <access_token>`

**Query Parameters**:
```
page: integer (default: 1)
limit: integer (default: 20)
status: string (filter by status)
from_date: date
to_date: date
```

**Success Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "orders": [
      {
        "id": "order-001",
        "order_number": "KNC-2024-001234",
        "status": "shipped",
        "total": 204.98,
        "currency": "USD",
        "item_count": 2,
        "created_at": "2024-01-15T10:30:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 15,
      "total_pages": 1
    }
  }
}
```

---

### 4.4 Workshops API

#### 4.4.1 List Workshops

**Endpoint**: `GET /workshops`

**Description**: Get list of workshops with filters

**Query Parameters**:
```
page: integer
limit: integer
skill_level: string
location_type: string (physical/virtual)
from_date: date
to_date: date
organizer_id: uuid
search: string
```

**Success Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "workshops": [
      {
        "id": "workshop-001",
        "title": "Beginner Crochet Basics",
        "description": "Learn the fundamentals of crochet...",
        "skill_level": "beginner",
        "start_time": "2024-02-01T14:00:00Z",
        "end_time": "2024-02-01T17:00:00Z",
        "duration_minutes": 180,
        "location_type": "physical",
        "location": {
          "address": "123 Craft St, New York, NY 10001",
          "venue_name": "Creative Space NYC"
        },
        "price": 45.00,
        "currency": "USD",
        "max_participants": 15,
        "current_participants": 8,
        "spots_remaining": 7,
        "organizer": {
          "id": "organizer-001",
          "name": "Sarah Johnson",
          "profile_image": "https://cdn.knitcrafts.com/users/profile-2.jpg",
          "rating": 4.9
        },
        "featured_artists": [
          {
            "id": "artist-001",
            "shop_name": "Cozy Creations",
            "profile_image": "https://cdn.knitcrafts.com/artists/profile-1.jpg"
          }
        ],
        "rating": 4.8,
        "reviews_count": 45,
        "image": "https://cdn.knitcrafts.com/workshops/
