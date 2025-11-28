The Universe System is the signature invention of the Origin-Core Architecture.  
It allows a single repository to host multiple isolated applications, each with its own pages, layouts, logic, and identity — without any frameworks, configs, or routing tables.

This chapter explains what a Universe is, why it exists, and how it works internally.

---

## 1. What is a Universe?

A Universe is an isolated application inside the Origin-Core repository.  
Think of it as its own:

- mini-website  
- execution environment  
- routing space  
- UI layout  
- business logic  

A Universe can represent:

- a user-facing website  
- an admin dashboard  
- an API universe  
- a mobile UI universe  
- an R&D sandbox  
- a different product line  
- an experimental prototype  

Multiple Universes coexist without interfering with each other.

---

## 2. Directory Structure of a Universe

Every Universe follows a simple, predictable layout:

/universes/<name>/
│
├── pages/
│ ├── home.php
│ ├── about.php
│ └── dashboard.php
│
├── layouts/
│ └── main.php
│
└── assets/ (optional)
├── css/
├── js/
└── images/


No controllers.  
No service containers.  
No configs.  
Just pure deterministic structure.

---

## 3. How the Universe is Selected

The Core Router uses the `u=` parameter:

**Example:**  
`https://example.com/?u=admin&p=dashboard`

Router behavior:

1. Read `u=`  
2. Check if `/universes/admin/` exists  
3. If yes → load this universe  
4. If not → fallback to the default universe (`main`)

This simplicity enables infinite scalability.

---

## 4. Universe Lifecycle

Every Universe follows the same minimal lifecycle:

Incoming Request
↓
core/router.php
↓
Universe Resolver (u=…)
↓
Load Universe Directory
↓
Page Resolver (p=…)
↓
Execute /pages/<page>.php
↓
Inject Layout
↓
Output HTML


There is no middleware chain, no events, and no hidden magic.  
Every step is deterministic and visible.

---

## 5. Universe Isolation Rules

To guarantee stability, all Universes follow strict boundaries:

### **Rule 1 — No Universe may access another Universe’s pages/layouts**
❌ Forbidden:  
`/universes/main/pages/home.php` → `require '../admin/pages/secret.php'`

### **Rule 2 — No cross-universe UI/asset leakage**
- main cannot use admin's assets  
- admin cannot include main’s layout  
- mobile cannot rely on desktop UX  

This keeps each Universe clean and predictable.

### **Rule 3 — Universes may share Core, but never each other**
✔ Allowed:  
`require ROOT . '/core/helpers.php';`

❌ Not allowed:  
`require '../../other_universe/some_logic.php';`

---

## 6. Use Cases for Universes

✔ **Separate Admin Panel**  

/universes/main → public website
/universes/admin → admin dashboard


✔ **Separate Mobile vs Desktop UI**  
Router detects the device → loads the correct Universe.

✔ **API Universe**  
All API logic lives independently of UI universes.

✔ **Multi-Product SaaS**  

/universes/anchor
/universes/envshield
/universes/tracklink
/universes/identity

✔ **R&D Sandbox**  


---

## 7. Creating a New Universe

Creating a Universe is extremely simple:

1. Create directory  
   `/universes/mobile/`

2. Add `pages/`  
   `/universes/mobile/pages/`

3. Add layout  
   `/universes/mobile/layouts/main.php`

4. Add pages  
   `home.php`, `settings.php`, `profile.php`

5. Access via URL  
   `https://example.com/?u=mobile&p=home`

No config.  
No registration.  
No routing tables.

---

## 8. Universe Defaulting Mechanism

If `u=` is missing:

`https://example.com/?p=home`

Router loads:

/universes/main/


---

## 9. Why Universes Matter

The Universe System provides:

🟦 **A. Full isolation & stability**  
🟦 **B. Zero coupling**  
🟦 **C. Instant new product lines**  
🟦 **D. Zero-risk prototyping**  
🟦 **E. Infinite scalability**  
🟦 **F. A clean mental model**

---

## 10. Example Universes Included in Origin-Core

Common universes include:

- `main` — public website  
- `admin` — backend console  
- `api` — backend services  
- `mobile` — mobile UI universe  
- `lab` — experiments  
- `docs` — documentation  

Each is optional and pluggable.

---

👉 **Next Page: Page System**

