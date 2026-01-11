# CSRF Protection - Migration Examples

## Before and After Code Examples

### Example 1: Simple Form Submission

#### Before (No CSRF Protection)

```typescript
// components/example/myForm.tsx
const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()

    const response = await fetch("/api/example", {
        method: "POST",
        headers: {"Content-Type": "application/json"},
        body: JSON.stringify(formData)
    })

    if (response.ok) {
        // Handle success
    }
}
```

#### After (With CSRF Protection)

```typescript
// components/example/myForm.tsx
import {csrfFetch} from "@/lib/client/utils/csrf"

const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()

    // Simply replace fetch with csrfFetch
    const response = await csrfFetch("/api/example", {
        method: "POST",
        body: JSON.stringify(formData)
    })

    if (response.ok) {
        // Handle success
    }
}
```

### Example 2: API Route Handler

#### Before (No CSRF Protection)

```typescript
// app/api/example/route.ts
import {NextResponse} from "next/server"

export async function POST(request: Request) {
    try {
        const body = await request.json()

        // Process the request
        const result = await processData(body)

        return NextResponse.json({success: true, data: result})
    } catch (error) {
        return NextResponse.json({error: "Failed"}, {status: 500})
    }
}
```

#### After (With CSRF Protection)

```typescript
// app/api/example/route.ts
import {NextResponse} from "next/server"
import {validateCsrfFromRequest} from "@/lib/server/utils/csrf"

export async function POST(request: Request) {
    // Add CSRF validation at the start
    const isValidCsrf = await validateCsrfFromRequest(request)
    if (!isValidCsrf) {
        console.log("[API] CSRF validation failed")
        return NextResponse.json({error: "Invalid CSRF token"}, {status: 403})
    }

    try {
        const body = await request.json()

        // Process the request
        const result = await processData(body)

        return NextResponse.json({success: true, data: result})
    } catch (error) {
        return NextResponse.json({error: "Failed"}, {status: 500})
    }
}
```

### Example 3: Logout Button

#### Before

```typescript
// components/auth/logoutButton.tsx
const handleLogout = async () => {
    await fetch("/api/auth/logout", {method: "POST"})
    router.push("/auth/signin")
}
```

#### After

```typescript
// components/auth/logoutButton.tsx
import {csrfFetch, clearCsrfToken} from "@/lib/client/utils/csrf"

const handleLogout = async () => {
    await csrfFetch("/api/auth/logout", {method: "POST"})
    clearCsrfToken() // Clear cached token after logout
    router.push("/auth/signin")
}
```

### Example 4: Bulk Update

#### Before

```typescript
// components/admin/bulkUpdate.tsx
const handleBulkUpdate = async () => {
  const response = await fetch("/api/users/bulk/update", {
    method: "PATCH",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ userIds, updates })
  })
  
  if (response.ok) {
    await refreshData()
  }
}
```

#### After

```typescript
// components/admin/bulkUpdate.tsx
import { csrfFetch } from "@/lib/client/utils/csrf"

const handleBulkUpdate = async () => {
  const response = await csrfFetch("/api/users/bulk/update", {
    method: "PATCH",
    body: JSON.stringify({ userIds, updates })
  })
  
  if (response.ok) {
    await refreshData()
  }
}
```

### Example 5: Delete Operation

#### Before

```typescript
// components/items/deleteButton.tsx
const handleDelete = async (id: string) => {
  const response = await fetch(`/api/items/${id}`, {
    method: "DELETE"
  })
  
  if (response.ok) {
    onDeleted()
  }
}
```

#### After

```typescript
// components/items/deleteButton.tsx
import { csrfFetch } from "@/lib/client/utils/csrf"

const handleDelete = async (id: string) => {
  const response = await csrfFetch(`/api/items/${id}`, {
    method: "DELETE"
  })
  
  if (response.ok) {
    onDeleted()
  }
}
```

## Key Takeaways

1. **Client-Side**: Replace `fetch()` with `csrfFetch()` for POST/PATCH/DELETE requests
2. **Server-Side**: Add `validateCsrfFromRequest()` at the start of your handler
3. **Token Management**: Call `clearCsrfToken()` after logout to clear the cached token
4. **No Breaking Changes**: All updates are backward compatible with existing code

## Testing Your Implementation

### Manual Testing

1. Open your browser's DevTools
2. Go to the Network tab
3. Perform a state-changing action (login, create, update, delete)
4. Check the requests:
    - First request to `/api/auth/csrf` to fetch token
    - Subsequent requests include `x-csrf-token` header
5. Try removing the header using DevTools - request should fail with 403

### Using curl

```bash
# Step 1: Get CSRF token
curl -c cookies.txt -X GET http://localhost:3000/api/auth/csrf

# Step 2: Extract token from response and use it
TOKEN="your-token-here"
curl -b cookies.txt \
  -H "x-csrf-token: $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"test123"}' \
  -X POST http://localhost:3000/api/auth/login
```

## Common Pitfalls

#### **DON'T**: Forget to import `csrfFetch`

```typescript
// This won't work - still using regular fetch
const response = await fetch("/api/endpoint", {method: "POST"})
```

#### **DO**: Import and use `csrfFetch`

```typescript
import {csrfFetch} from "@/lib/client/utils/csrf"

const response = await csrfFetch("/api/endpoint", {method: "POST"})
```

---

#### **DON'T**: Include `Content-Type` header manually with `csrfFetch`

```typescript
// Redundant - csrfFetch sets this automatically
const response = await csrfFetch("/api/endpoint", {
    method: "POST",
    headers: {"Content-Type": "application/json"},
    body: JSON.stringify(data)
})
```

#### **DO**: Let `csrfFetch` handle headers

```typescript
const response = await csrfFetch("/api/endpoint", {
    method: "POST",
    body: JSON.stringify(data)
})
```

---

#### **DON'T**: Forget CSRF validation in new endpoints

```typescript
export async function POST(request: Request) {
    // Missing CSRF validation!
    const body = await request.json()
    // ...
}
```

#### **DO**: Always validate CSRF for state-changing operations

```typescript
import {validateCsrfFromRequest} from "@/lib/server/utils/csrf"

export async function POST(request: Request) {
    const isValidCsrf = await validateCsrfFromRequest(request)
    if (!isValidCsrf) {
        return NextResponse.json({error: "Invalid CSRF token"}, {status: 403})
    }
    // ...
}
```

