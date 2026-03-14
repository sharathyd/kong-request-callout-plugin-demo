# 🔌 Kong Gateway Request-Callout Plugin Demo

This project demonstrates how to configure a **Kong Gateway service**, **route**, and the **`request-callout` plugin** using the Admin API.

> ⚠️ **Note:** The `request-callout` plugin is supported starting from **Kong Gateway v3.10** (Enterprise Edition).

---

## 🧱 Prerequisites

- Kong Gateway 3.10+ (Enterprise Edition)
- Admin API access (`http://localhost:8001`)
- Proxy access (`http://localhost:8000`)
- Admin Token with permissions (`Kong-Admin-Token: ******`)

---

## 📌 Step 1: Create a Service

**Command:**

```bash
curl -X POST http://localhost:8001/plugin-demos/services \
  -H 'Kong-Admin-Token: ******' \
  --header "Content-Type: application/json" \
  --data '{ 
    "name": "request_callout_demo_svc1", 
    "url": "https://httpbin.konghq.com"  
  }'
````

**Response:**

```json
{
  "updated_at": 1752666710,
  "created_at": 1752666710,
  "read_timeout": 60000,
  "host": "httpbin.konghq.com",
  "name": "request_callout_demo_svc1",
  "retries": 5,
  "enabled": true,
  "connect_timeout": 60000,
  "port": 443,
  "write_timeout": 60000,
  "protocol": "https",
  "id": "4068c8f8-c958-449a-8644-7c1e5d54156e"
}
```

---

## 📌 Step 2: Create a Route

**Command:**

```bash
curl -X POST http://localhost:8001/plugin-demos/services/request_callout_demo_svc1/routes \
  -H 'Kong-Admin-Token: ******' \
  --header "Content-Type: application/json" \
  --data '{
    "name": "request_callout_demo_rt1",
    "paths": ["/request-callout-demo"]
  }'
```

**Response:**

```json
{
  "updated_at": 1752666867,
  "created_at": 1752666867,
  "name": "request_callout_demo_rt1",
  "protocols": ["http", "https"],
  "paths": ["/request-callout-demo"],
  "strip_path": true,
  "service": {
    "id": "4068c8f8-c958-449a-8644-7c1e5d54156e"
  }
}
```

---

## 📌 Step 3: Add the Request-Callout Plugin

**Command:**

```bash
curl -i -X POST http://localhost:8001/plugin-demos/services/request_callout_demo_svc1/plugins/ \
  -H 'Kong-Admin-Token: ******' \
  --header "Accept: application/json" \
  --header "Content-Type: application/json" \
  --data '{
    "name": "request-callout",
    "config": {
      "callouts": [
        {
          "name": "c1",
          "request": {
            "url": "https://httpbin.konghq.com/uuid",
            "method": "GET"
          },
          "response": {
            "body": {
              "decode": true
            }
          }
        },
        {
          "name": "c2",
          "request": {
            "url": "https://httpbin.konghq.com/anything",
            "method": "GET"
          },
          "response": {
            "body": {
              "decode": true
            }
          }
        }
      ],
      "upstream": {
        "by_lua": "kong.response.exit(200, { uuid = kong.ctx.shared.callouts.c1.response.body.uuid, origin = kong.ctx.shared.callouts.c2.response.body.url})"
      }
    }
  }'
```

**Response (Partial):**

```http
HTTP/1.1 201 Created
Server: kong/3.10.0.3-enterprise-edition

{
  "name": "request-callout",
  "enabled": true,
  "config": {
    "callouts": [...],
    "upstream": {
      "by_lua": "kong.response.exit(200, { uuid = kong.ctx.shared.callouts.c1.response.body.uuid, origin = kong.ctx.shared.callouts.c2.response.body.url})"
    }
  }
}
```

---

## ✅ Step 4: Test the API

**Command:**

```bash
curl -i http://localhost:8000/request-callout-demo
```

**Response:**

```json
{
  "origin": "http://httpbin.konghq.com/anything",
  "uuid": "68df0a95-a027-41ba-b613-4776f0b44d0e"
}
```

## 📚 References

* [Kong Hub: Request-Callout Plugin](https://docs.konghq.com/hub/kong-inc/request-callout/)
* [httpbin.org](https://httpbin.org)

