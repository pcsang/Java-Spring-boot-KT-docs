tags:: tech-stack, specialist, plainid-pbac
alias:: plainid-pbac-lesson

# PlainID Policy-Based Access Control (PBAC)

## Overview
PlainID is a PBAC engine that externalizes authorization decisions from application code into managed policies. Unlike RBAC (roles tied to users), PBAC evaluates policies against contextual attributes — who the user is, what resource they're accessing, and under what conditions. This separation means access logic lives in one place, changes don't require deploys, and auditors can inspect policies without reading code.

## Why It's Used Here
In xiam-waa, PlainID gates child-account authorization: which parent accounts can create, revoke, or manage sub-accounts under a 3-level hierarchy (ParentAccount → ChildAccount → SubChildAccount). The application uses client-credentials OAuth flow to obtain a bearer token, then passes an `apiKey` alongside every PlainID API call. Permissions are resolved dynamically — a ParentAccount's ability to manage a ChildAccount is not hardcoded but evaluated at runtime against active policies. Batch resolution uses `BATCH_SIZE=1000` to handle bulk permission checks without hitting API rate limits.

## Core Concepts
- **Policy**: A rule that grants or denies access based on subject, action, resource, and environment attributes.
- **Principal**: The entity requesting access — in xiam-waa, this maps to a ParentAccount or ChildAccount identifier.
- **Digital Asset**: The resource being protected — e.g., a SubChildAccount or an account management operation.
- **Entitlement**: The resolved yes/no result of evaluating a policy for a given principal + action + asset combination.
- **Attribute**: Contextual data fed into policy evaluation — account type, tenant ID, subscription tier, request time.
- **Policy Set**: A grouped collection of policies sharing a common subject or resource scope.
- **Batch Authorization**: Evaluating multiple entitlement checks in a single API call to reduce latency and round-trips.

## Key Patterns & Code

### 1. Client Credentials Token Acquisition
```typescript
async function getPlainIdToken(config: PlainIdConfig): Promise<string> {
  const response = await axios.post(config.tokenUrl, {
    grant_type: 'client_credentials',
    client_id: config.clientId,
    client_secret: config.clientSecret,
    scope: config.scope,
  });
  return response.data.access_token;
}
```

### 2. Single Entitlement Check
```typescript
async function checkEntitlement(
  token: string,
  apiKey: string,
  principalId: string,
  action: string,
  assetId: string
): Promise<boolean> {
  const response = await axios.post(
    `${PLAINID_BASE_URL}/v1/entitlements/check`,
    { principalId, action, assetId },
    { headers: { Authorization: `Bearer ${token}`, 'x-api-key': apiKey } }
  );
  return response.data.result === 'PERMIT';
}
```

### 3. Batch Authorization (BATCH_SIZE=1000)
```typescript
async function batchCheckEntitlements(
  token: string,
  apiKey: string,
  requests: EntitlementRequest[]
): Promise<Map<string, boolean>> {
  const results = new Map<string, boolean>();
  for (let i = 0; i < requests.length; i += BATCH_SIZE) {
    const chunk = requests.slice(i, i + BATCH_SIZE);
    const response = await axios.post(
      `${PLAINID_BASE_URL}/v1/entitlements/batch`,
      { requests: chunk },
      { headers: { Authorization: `Bearer ${token}`, 'x-api-key': apiKey } }
    );
    for (const item of response.data.results) {
      results.set(item.requestId, item.result === 'PERMIT');
    }
  }
  return results;
}
```

### 4. Resolving Child-Account Hierarchy Permissions
```typescript
async function canManageChildAccount(
  parentAccountId: string,
  childAccountId: string,
  action: 'CREATE' | 'REVOKE' | 'UPDATE'
): Promise<boolean> {
  const token = await getPlainIdToken(config);
  return checkEntitlement(
    token,
    config.apiKey,
    `parent:${parentAccountId}`,
    `child-account:${action}`,
    `child:${childAccountId}`
  );
}
```

### 5. Token Caching to Avoid Per-Request Auth Overhead
```typescript
let cachedToken: { value: string; expiresAt: number } | null = null;

async function getCachedToken(): Promise<string> {
  const now = Date.now();
  if (cachedToken && cachedToken.expiresAt > now + 30_000) {
    return cachedToken.value;
  }
  const token = await getPlainIdToken(config);
  const decoded = jwtDecode<{ exp: number }>(token);
  cachedToken = { value: token, expiresAt: decoded.exp * 1000 };
  return token;
}
```

## Common Pitfalls

- **Fetching a new token on every request.** PlainID tokens have a TTL (typically 1 hour). Creating a new token per entitlement check adds 200–500ms latency and can exhaust client-credential rate limits. Cache with a 30-second expiry buffer.

- **Ignoring DENY vs. missing result.** PlainID may return `DENY` (explicit prohibition) or simply not return a result (no matching policy). Treating both as "no access" is correct behavior, but conflating them in logs loses audit signal. Log the actual result, not just a boolean.

- **Sending over BATCH_SIZE in one call.** The API enforces the 1000-item limit server-side and returns a 400. Chunk explicitly before calling — don't assume the caller will.

- **Hardcoding principal format.** PlainID principal IDs are configured in the policy engine. If the format changes (e.g., `parent:123` → `account:parent:123`), every check silently gets DENY because no policy matches. Centralize principal ID construction in one function.

- **Not propagating the `apiKey` header.** The bearer token alone is insufficient — PlainID requires both `Authorization: Bearer <token>` and `x-api-key: <apiKey>`. Missing the header returns 401, which looks identical to an expired token, causing confusing retry loops.

## Quick Reference
- **Token endpoint**: `POST /oauth/token` with `grant_type=client_credentials`
- **Single check**: `POST /v1/entitlements/check` — body: `{ principalId, action, assetId }`
- **Batch check**: `POST /v1/entitlements/batch` — body: `{ requests: [...] }`, max 1000
- **Required headers**: `Authorization: Bearer <token>`, `x-api-key: <apiKey>`
- **Result values**: `PERMIT`, `DENY`, `NOT_APPLICABLE`
- **BATCH_SIZE constant**: `1000` (enforced server-side)
- **Policy attributes**: subject attributes, resource attributes, environment attributes, action
- **Key config**: `tokenUrl`, `clientId`, `clientSecret`, `apiKey`, `PLAINID_BASE_URL`

## Practice Questions
1. **Conceptual (Developer):** A new business rule says ChildAccounts with `tier=basic` cannot create SubChildAccounts. Where does this logic live in a PBAC model — in the application code or in PlainID? What are the tradeoffs of each approach?

2. **Practical (Developer):** You have 2,500 entitlement requests to batch-check. Write the loop structure that handles chunking, error handling for a failed chunk, and result aggregation.

3. **Architect:** xiam-waa currently calls PlainID on every API request to check child-account permissions. Response time is degrading. Propose a caching strategy that preserves security correctness — what can be cached, for how long, and what invalidates it?

4. **Practical (Developer):** Your PlainID check is returning DENY for a principal that should have access. List your debugging steps in order, starting from the most likely cause given the xiam-waa integration patterns.

5. **Designer/Architect:** The 3-level hierarchy (ParentAccount → ChildAccount → SubChildAccount) needs a new rule: a ChildAccount manager can delegate SubChildAccount creation rights to another ChildAccount, but only within the same ParentAccount. Model this as a PlainID policy — what principals, actions, assets, and conditions are needed?
