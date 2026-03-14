# 🔐 Kong Request-Callout Plugin Demo (OAuth2 Token Fetch & Caching with TTL)

This demo showcases how to use **Kong Enterprise’s Request-Callout plugin** to:

- Fetch an **OAuth2 token** from an external token endpoint.
- Inject the token as a **Bearer Authorization header** into upstream requests.
- Cache the token for a configurable **TTL** (e.g., 300 seconds).
- Deploy the configuration to **Kong Konnect** using `decK`.

---

## 📦 Prerequisites

- Kong Enterprise Gateway / Konnect Control Plane
- [decK](https://github.com/kong/deck) CLI
- `yq` installed for YAML manipulation
- A token endpoint (OAuth2 Client Credentials)
- An upstream API (httpbin or similar for testing)
---

## 🛠️ 0. Note
Use the decK dump files present in the repo to deploy the configuration to Enterprise gateway or Kong Konnect.
  - request-callout-demo-service-dump.yaml -> Enterprise gateway compatible dump file
  - konnect-converted-reqcallout-service-dump.yml -> Kong Konnect compatible dump file

## 🛠️ 1. Dump Request Callout Service from Gateway

We first export a single service tagged `RequestCalloutDemo`:

```bash
deck gateway dump \
  --select-tag RequestCalloutDemo \
  --output-file request-callout-demo-service-dump.yaml \
  -w demo
````

---

## 🛠️ 2. Convert for Konnect

Make a copy of the file and strip workspace metadata to be Konnect-compatible:

```bash
cp request-callout-demo-service-dump.yaml konnect-converted-reqcallout-service-dump.yml
yq -i 'del(._workspace)' konnect-converted-reqcallout-service-dump.yml
```

---

## 🛠️ 3. Backup Konnect Control Plane

Always take a backup before applying changes:

```bash
deck gateway dump \
  -o konnect_dump.yml \
  --konnect-token <konnect-token> \
  --konnect-control-plane-name Konnect-Demo-1
```

---

## 🛠️ 4. Validate Changes with Diff

Preview what will be created/updated:

```bash
deck gateway diff konnect-converted-reqcallout-service-dump.yml \
  --konnect-token <konnect-token> \
  --konnect-control-plane-name Konnect-Demo-1
```

✅ Expected Output:

```
creating service demo-request-callout
creating route test-requestcallout
creating plugin request-callout for service demo-request-callout

Summary:
  Created: 3
  Updated: 0
  Deleted: 0
```

---

## 🛠️ 5. Apply Changes to Konnect

Apply instead of sync (to retain existing config):

```bash
deck gateway apply konnect-converted-reqcallout-service-dump.yml \
  --konnect-token <konnect-token> \
  --konnect-control-plane-name Konnect-Demo-1
```

✅ Expected Output:

```
creating service demo-request-callout
creating route test-requestcallout
creating plugin request-callout for service demo-request-callout

Summary:
  Created: 3
  Updated: 0
  Deleted: 0
```

---

## ⚙️ 6. Plugin Configuration (Request Callout)

Inside the **Request Callout plugin** configuration:

* **Request**

  * URL → Token endpoint (`https://<auth-server>/oauth2/token`)
  * Method → `POST`
  * Headers → `Content-Type: application/x-www-form-urlencoded`
  * Enable → `Decode Response Body`
  * Set request body via Lua:

    ```lua
    kong.ctx.shared.callouts.gettoken.request.params.body =
      'grant_type=client_credentials&client_id=<client_id>&client_secret=<client_secret>&scope=<scope>'
    ```

* **Upstream Headers**

  * `Authorization: Bearer $(callouts.gettoken.response.body.access_token)`

* **Cache**

  * Strategy → `memory`
  * TTL → `300` seconds

---

## 🧪 7. Test the API

### First Call (token fetched from IdP)

```bash
curl -i http://localhost:8000/demo-request-callout
```

✅ Example Response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 1429
Connection: keep-alive
Server: gunicorn/19.9.0
Date: Wed, 17 Sep 2025 09:13:17 GMT
Access-Control-Allow-Origin: *
X-Kong-Upstream-Latency: 140
X-Kong-Proxy-Latency: 2
Via: 1.1 kong/3.11.0.2-enterprise-edition
X-Kong-Request-Id: 7e6eb920536755069810e0243c441107
```

Body (from upstream echo service):

```json
{
  "headers": {
    "Authorization": "Bearer eyJraWQiOiJIR2Nsb25pWkpwNX..."
  },
  "method": "GET",
  "url": "http://localhost/anything"
}
```

---

### Subsequent Calls (token served from cache)

```bash
curl -i http://localhost:8000/demo-request-callout
```

✅ Output: same token as before, **no extra call to IdP**.

---

### After TTL Expiry (new token fetched)

Wait 300s, then run:

```bash
curl -i http://localhost:8000/demo-request-callout
```

✅ Output: new `Authorization: Bearer <fresh-token>` header.

---

## 📊 Observations

* First request triggers callout → token fetched from IdP.
* Subsequent requests within TTL → token served from memory cache.
* After TTL → callout re-triggers, token refreshed automatically.

---

## 🎯 Summary

* Demonstrated **decK-based export/import** for Konnect.
* Configured **Request-Callout plugin** for **OAuth2 Client Credentials**.
* Injected **Authorization header** automatically for upstream calls.
* Verified **token caching** with TTL to reduce IdP load.

This pattern is ideal for:

* OAuth2 Client Credentials flow
* Machine-to-Machine APIs
* Reducing external token service overhead

```

