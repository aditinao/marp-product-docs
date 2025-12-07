---
marp: true
title: "Aurora API – Product Documentation"
author: "Technical Writer"
theme: gaia
paginate: true
footer: "Aurora API · Docs · 23f2003906@ds.study.iitm.ac.in"
---

<style>
section {
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  background: radial-gradient(circle at top left, #020617, #020617 40%, #0b1120);
  color: #e5e7eb;
  padding: 56px;
}
section.lead {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: flex-start;
  text-align: left;
}
.badge-row {
  margin-top: 1.5rem;
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}
.badge {
  display: inline-block;
  padding: 4px 12px;
  border-radius: 999px;
  font-size: 0.75rem;
  background: rgba(15,23,42,0.9);
  border: 1px solid rgba(148,163,184,0.6);
}
pre code {
  border-radius: 12px;
  padding: 12px 16px;
  font-size: 0.8rem;
}
.algonote {
  font-size: 0.85rem;
  opacity: 0.8;
}
</style>

<!-- _class: lead -->
# Aurora API
### Product Documentation

API platform for data-driven products.

<div class="badge-row">
  <span class="badge">REST</span>
  <span class="badge">JSON</span>
  <span class="badge">Analytics</span>
  <span class="badge">Marp</span>
</div>

Contact: **23f2003906@ds.study.iitm.ac.in**

---

![bg cover](https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=1200&q=80)

<!-- _class: lead -->
<!-- _color: #ffffff -->

# From Markdown → Docs

- Single **Markdown** source of truth  
- Versioned with **Git**  
- Export to **HTML / PDF / PPTX**  
- Perfect for long-lived product documentation  

_“One repo, many formats.”_

---

# Documentation Goals

- Onboard developers in **< 30 minutes**
- Provide copy-paste **API recipes**
- Clarify **error model** and **rate limits**
- Make changes easy to review in pull requests

---

# Create Project – Example

```http
POST /v1/projects
Authorization: Bearer <TOKEN>
Content-Type: application/json

{
  "name": "Risk Analytics",
  "region": "eu-west-1",
  "owner_email": "23f2003906@ds.study.iitm.ac.in"
}
```

```json
{
  "id": "prj_901",
  "status": "active",
  "created_at": "2025-01-10T10:00:00Z"
}
```

---

# Algorithmic Complexity

Average read latency:

Inline: $T(n) = T_{net} + T_{cpu}(n)$

Block:

$$
T_{cpu}(n) = O(\log n)
$$

<div class="algonote">
Indexes keep lookups logarithmic, so performance stays predictable
even as data volume grows.
</div>

---

# Error Model (HTTP)

| Code | Meaning       | Typical Cause          |
|------|--------------|------------------------|
| 400  | Bad Request   | Invalid JSON / fields  |
| 401  | Unauthorized  | Missing / bad token    |
| 409  | Conflict      | Duplicate resource     |
| 429  | Rate Limited  | Too many requests      |
| 500  | Server Error  | Unexpected failure     |

Use `X-Request-Id` when contacting support.

---

<!-- _class: lead -->
# Thank You

Questions? Feedback?  

📧 **23f2003906@ds.study.iitm.ac.in**

_Live, version-controlled product docs powered by Marp._
