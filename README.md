# Retail POS Platform

A modern, scalable retail Point-of-Sale (POS) platform designed for small-to-medium shops.
This project focuses on building a real-world retail workflow including barcode scanning, billing, inventory management, and sales tracking.

---

## 🚀 Features (POC Scope)

* 📦 Product management (add/update products)
* 🔍 Barcode/QR code scanning
* 🛒 Cart-based billing system
* 💳 Checkout & sales recording
* 📊 Basic sales reporting
* 🏪 Inventory tracking (per store)

---

## 🏗️ Architecture Overview

```
Scanner (Phone / USB)
        ↓
   /scan API
        ↓
Backend (Hono)
        ↓
PostgreSQL
        ↓
Frontend (React POS + Dashboard)
```

---

## 🧱 Tech Stack

### Frontend

* React + TypeScript
* Vite
* Zustand (state management)

### Backend

* Hono (Node.js)
* Zod (validation)

### Database

* PostgreSQL

### Tooling

* pnpm (monorepo)
* Vitest (testing)

---

## 📁 Project Structure

```
apps/
  frontend/   # React POS + Dashboard
  backend/    # Hono API

packages/
  shared/     # Shared types & schemas
```

---

## 🎯 POC Goals

This project aims to validate:

* Fast and reliable checkout flow
* Barcode scanning integration
* Inventory consistency
* Usability in real retail scenarios

---

## 🗺️ Roadmap

### Phase 1 (POC)

* Scan → Add to cart
* Cart → Checkout
* Inventory update

### Phase 2

* Dashboard & reporting
* UX improvements
* Multi-store support

### Phase 3

* Offline-first architecture
* Advanced analytics
* Payment integrations

---

## ⚙️ Getting Started

### Install dependencies

```
pnpm install
```

### Run backend

```
pnpm dev:backend
```

### Run frontend

```
pnpm dev:frontend
```

---

## 📌 Status

🚧 In active development (POC phase)

---

## 💡 Vision

To build a flexible, developer-friendly POS system that can scale from small retail shops to multi-store operations with real-time insights and reliable performance.
