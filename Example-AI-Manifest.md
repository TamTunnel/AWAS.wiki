# Example AI Manifest

Below is a realistic AWAS manifest for a fictional bookstore. It demonstrates authentication, rate limits, multiple actions, parameters with validation, result extraction, and pagination.

```json
{
  "version": "1.0",
  "name": "Acme Books",
  "description": "Online bookstore with search, product detail, cart, and checkout",
  "baseUrl": "https://books.acme.example",
  "contact": {
    "email": "devrel@acme.example",
    "url": "https://acme.example/developers"
  },
  "authentication": {
    "required": true,
    "methods": ["oauth2"],
    "oauth2": {
      "authorizationUrl": "https://auth.acme.example/authorize",
      "tokenUrl": "https://auth.acme.example/token",
      "scopes": ["catalog:read", "cart:write", "order:write"]
    }
  },
  "rateLimit": { "requests": 300, "window": "1h", "scope": "token" },
  "actions": [
    {
      "id": "search-books",
      "name": "Search Books",
      "description": "Search books by query and optional sort",
      "path": "/search",
      "method": "GET",
      "parameters": [
        { "name": "query", "type": "string", "required": true, "description": "Search text", "selector": "input[data-awas-param='query']", "minLength": 2 },
        { "name": "sort", "type": "string", "required": false, "enum": ["relevance", "price-asc", "price-desc", "newest"], "default": "relevance", "selector": "select[data-awas-param='sort']" },
        { "name": "page", "type": "number", "required": false, "default": 1 }
      ],
      "result": {
        "type": "list",
        "selector": ".results",
        "itemSelector": ".result",
        "properties": {
          "title": ".title",
          "author": ".author",
          "price": ".price",
          "isbn": "[data-isbn]",
          "url": "a[href]"
        },
        "pagination": {
          "selector": ".pager",
          "nextButton": ".next:not([aria-disabled='true'])",
          "currentPage": ".current-page"
        }
      },
      "rateLimit": { "requests": 60, "window": "1m" }
    },
    {
      "id": "get-book",
      "name": "Get Book Details",
      "description": "Open a book detail page",
      "path": "/book/{isbn}",
      "method": "GET",
      "parameters": [
        { "name": "isbn", "type": "string", "required": true, "pattern": "^[0-9X-]+$", "description": "ISBN-10/13" }
      ],
      "result": {
        "type": "single",
        "selector": ".book-detail",
        "properties": {
          "title": "h1",
          "author": ".byline .author",
          "price": ".purchase .price",
          "availability": ".availability"
        }
      }
    },
    {
      "id": "add-to-cart",
      "name": "Add To Cart",
      "description": "Add a book to the shopping cart",
      "path": "/cart/add",
      "method": "POST",
      "authentication": { "required": true, "scopes": ["cart:write"] },
      "parameters": [
        { "name": "isbn", "type": "string", "required": true, "x-sensitive": false },
        { "name": "qty", "type": "number", "required": true, "default": 1, "minimum": 1 }
      ],
      "result": { "type": "single", "selector": "#mini-cart" },
      "rateLimit": { "requests": 20, "window": "1m" }
    },
    {
      "id": "checkout",
      "name": "Checkout",
      "description": "Begin checkout flow",
      "path": "/checkout",
      "method": "POST",
      "authentication": { "required": true, "scopes": ["order:write"] },
      "parameters": [
        { "name": "email", "type": "string", "format": "email", "required": true, "x-sensitive": true },
        { "name": "paymentMethodId", "type": "string", "required": true, "x-sensitive": true }
      ],
      "result": { "type": "single", "selector": "#order-confirmation" },
      "x-required-confirmation": true
    }
  ]
}
```

## How this manifest works
- version/name/description/baseUrl: identify the site and version of AWAS used.
- authentication: declares OAuth2 with scopes; agents must obtain tokens.
- rateLimit: global budget per token; actions can override.
- actions: each action declares path, method, parameters, and how to read results.
- selectors: map to DOM for agents that execute via the browser.
- security: sensitive fields marked with x-sensitive; write actions require scopes.

## Related HTML snippets

```html
<form action="/search" method="GET" data-awas-action="search-books">
  <input type="text" data-awas-param="query" />
  <select data-awas-param="sort">
    <option value="relevance">Relevance</option>
    <option value="price-asc">Price: Low to High</option>
    <option value="price-desc">Price: High to Low</option>
    <option value="newest">Newest</option>
  </select>
</form>
<div class="results" data-awas-result="search-books"></div>
```
