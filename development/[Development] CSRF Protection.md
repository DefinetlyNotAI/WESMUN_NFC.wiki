# CSRF Protection

This application includes comprehensive CSRF (Cross-Site Request Forgery) protection for all state-changing operations.

## Environment Variables

Add this to your `.env` file:

```
CSRF_SECRET=your-random-secret-key-here-at-least-32-characters-long
```

Generate a secure secret:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

```bash
openssl rand -hex 32
```

## How It Works

1. **Token Generation**: When a client needs to make a POST/PATCH/DELETE request, it first fetches a CSRF token from
   `/api/auth/csrf`
2. **Token Storage**: The token is stored in an HTTP-only cookie and cached on the client
3. **Token Validation**: Each state-changing request must include the token in the `x-csrf-token` header
4. **Double Submit Cookie Pattern**: The server validates that the header token matches the cookie token and has a valid
   signature

## Protected Endpoints

All POST, PATCH, and DELETE endpoints are protected:

- `/api/auth/login`
- `/api/auth/register`
- `/api/auth/logout`
- `/api/admin/approveUser`
- `/api/nfc/link`
- `/api/nfc/[uuid]/update`
- `/api/users/create/[userId]` (PATCH and DELETE)
- `/api/users/create/dataOnly`
- `/api/users/create/dataOnly/bulk`
- `/api/users/create/users/bulk`
- `/api/users/bulk/update`
- `/api/users/bulk/delete`
- `/api/audit/[id]` (DELETE)
- `/api/audit/bulkDelete`
- `/api/daySystem/globalState/update`
- `/api/get/alerts/[id]` (PATCH and DELETE)

## Client-Side Usage

### Using csrfFetch (Recommended)

```typescript
import {csrfFetch} from "@/lib/client/utils/csrf"

// Automatically includes CSRF token
const response = await csrfFetch("/api/endpoint", {
    method: "POST",
    body: JSON.stringify(data)
})
```

### Manual Usage

```typescript
import {getCsrfHeaders} from "@/lib/client/utils/csrf"

const headers = await getCsrfHeaders()
const response = await fetch("/api/endpoint", {
    method: "POST",
    headers,
    body: JSON.stringify(data)
})
```

### Clear Token (on logout)

```typescript
import { clearCsrfToken } from "@/lib/client/utils/csrf"

clearCsrfToken() // Clear cached token after logout
```

## Server-Side Usage

### In API Routes

```typescript
import {validateCsrfFromRequest} from "@/lib/server/utils/csrf"

export async function POST(request: Request) {
    // Validate CSRF token
    const isValidCsrf = await validateCsrfFromRequest(request)
    if (!isValidCsrf) {
        return NextResponse.json({error: "Invalid CSRF token"}, {status: 403})
    }

    // Continue with request handling
}
```

## Security Features

- **HMAC Signature**: Tokens are signed with HMAC-SHA256
- **Timing-Safe Comparison**: Prevents timing attacks
- **HTTP-Only Cookies**: Tokens stored in HTTP-only cookies
- **SameSite Strict**: Cookie sent only with same-site requests
- **Token Expiration**: Tokens expire after 24 hours
- **Double Submit Pattern**: Both cookie and header must match

## Testing

When testing with tools like Postman or curl, you need to:

1. GET `/api/auth/csrf` to receive a token
2. Include the token in the `x-csrf-token` header for subsequent requests
3. Include the cookie from step 1 in the request

Example with curl:

```bash
# Get token
curl -c cookies.txt http://localhost:3000/api/auth/csrf

# Use token
curl -b cookies.txt -H "x-csrf-token: YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{"key":"value"}' \
  http://localhost:3000/api/endpoint
```

