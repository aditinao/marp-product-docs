---
marp: true
title: "Aurora API – Product Documentation"
author: "Technical Writer"
theme: default
paginate: true
footer: "Aurora API • Docs • 23f2003906@ds.study.iitm.ac.in"
---

<style>
section {
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  background: radial-gradient(circle at top left, #111827, #020617);
  color: #f9fafb;
  padding: 56px;
}
section.lead {
  display: flex;
  flex-direction: column;
  justify-content: center;
  text-align: center;
}
.badge {
  display: inline-block;
  padding: 4px 10px;
  border-radius: 999px;
  font-size: 0.7rem;
  background: rgba(15,23,42,0.85);
  border: 1px solid rgba(148,163,184,0.5);
}
pre code {
  border-radius: 10px;
  padding: 12px 16px;
}
</style>

<!-- _class: lead -->
# Aurora API
### Product Documentation

<span class="badge">API</span>
<span class="badge">Docs</span>
<span class="badge">Architecture</span>

Contact: **23f2003906@ds.study.iitm.ac.in**

---

# Why Marp?

- Documentation lives as **Markdown**
- Tracked using **Git**
- Exportable to **HTML / PDF / PPTX**
- Ideal for product and developer docs

> One source. Multiple formats.

---

# Documentation Goals

- Faster developer onboarding
- Clear API usage examples
- Fewer integration errors
- Versioned, reviewable docs

---

# API Example

```http
POST /v1/projects
Content-Type: application/json
Authorization: Bearer <TOKEN>

{
  "name": "Risk Analytics",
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

Average lookup time:

Inline math: $T(n) = T_{net} + T_{cpu}(n)$

Block math:

$$
T_{cpu}(n) = O(\\log n)
$$

Ensures scalable performance as data grows.

---

<!-- _class: lead -->
# Thank You

Questions?  

📧 **23f2003906@ds.study.iitm.ac.in**
