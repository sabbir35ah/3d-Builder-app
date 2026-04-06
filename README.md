# ⬡ Forge3D — Shopify 3D Configurator App

> A full-featured 3D product configurator app for Shopify — similar to Angle 3D Configurator.
> Includes admin dashboard, real-time 3D viewer, AR support, and storefront widget.

---

## 📦 Files Included

| File | Description |
|------|-------------|
| `index.html` | **Merchant Admin Dashboard** — full app backend |
| `storefront-widget.html` | **Customer-Facing Widget** — product page 3D viewer |

---

## 🚀 Features

### Admin Dashboard (index.html)
- **Dashboard** — Stats: views, AR sessions, conversions, model count
- **3D Configurator** — Real-time Three.js 3D model viewer (interactive shoe demo)
  - Drag to rotate, scroll to zoom, touch support
  - Camera angles: Perspective, Front, Top, Side
  - Auto-rotate with smooth animation
- **Color Picker** — Swatch grid + custom hex/color picker
- **Material System** — Matte, Glossy, Metallic, Fabric, Leather, Wood
- **PBR Controls** — Roughness, Metalness, Opacity, Emissive sliders
- **Parts Visibility** — Toggle individual model parts on/off
- **Scene Settings** — Lighting, shadow, camera FOV, auto-rotate speed, background
- **Model Upload** — Drag & drop uploader (GLB, GLTF, OBJ, FBX, STL, DAE)
- **Products Page** — Link 3D models to Shopify products
- **Analytics** — Views by product, device breakdown, session data
- **Embed Code** — Liquid snippet + JS widget + API key
- **AR Preview** — QR code + WebXR + USDZ iOS support
- **My Models** — Grid view of all uploaded 3D models
- **Settings** — Global toggles, appearance, widget config
- **Billing** — Starter / Pro / Enterprise plan cards

### Storefront Widget (storefront-widget.html)
- Real-time 3D viewer embedded in a fake Shopify product page
- **Color configurator** with 8 swatches + tooltips
- **Material selector** — 6 material options
- **Size grid** with out-of-stock states
- **Quantity controller**
- **AR button** — "View in AR" 
- **Angle pills** — 3D, Front, Side, Top, Detail
- **Zoom controls** + Screenshot button
- **Add to Cart** button with configuration summary
- Accordion for product details

---

## 🛍 Shopify App Store Submission Checklist

### 1. Set Up Shopify Partner Account
- Go to https://partners.shopify.com
- Create a new app → "Public App"
- Set App URL and redirect URLs

### 2. Backend Requirements (to go live)
You'll need a Node.js / Ruby / Python backend to:
```
- Handle Shopify OAuth (install flow)
- Store merchant settings in a database (PostgreSQL recommended)
- Serve the widget JS file via CDN
- Handle webhooks (product updates, uninstall)
- Manage 3D model file storage (AWS S3 or Cloudflare R2)
```

### 3. Tech Stack Recommendation
```
Frontend:    React + Vite (admin), Vanilla JS (widget)
Backend:     Node.js + Express or Next.js
3D Engine:   Three.js (r128+) — already integrated
AR:          model-viewer (Google) for WebXR + USDZ
Database:    PostgreSQL + Prisma
File Store:  AWS S3 or Cloudflare R2
Auth:        Shopify App Bridge + OAuth
Billing:     Shopify Billing API (usage-based or subscription)
Deploy:      Vercel, Fly.io, or Railway
```

### 4. Shopify Liquid Snippet
```liquid
{%- if product.metafields.forge3d.model_id -%}
  {% render 'forge3d-widget',
    product: product,
    model_id: product.metafields.forge3d.model_id,
    height: '520px',
    theme: 'auto',
    enable_ar: true
  %}
{%- endif -%}
```

### 5. Widget JS Embed (universal)
```html
<script 
  src="https://cdn.forge3d.app/v1/widget.min.js"
  data-shop="{{ shop.domain }}"
  data-key="YOUR_API_KEY">
</script>

<div class="forge3d-viewer"
  data-product="{{ product.id }}"
  data-model="{{ product.metafields.forge3d.model_id }}"
  data-ar="true"
  data-height="500px">
</div>
```

---

## 💰 Pricing Plans (Shopify Billing API)

| Plan | Price | Products | Monthly Views |
|------|-------|----------|---------------|
| Starter | $9/mo | 3 | 1,000 |
| Pro | $39/mo | Unlimited | 25,000 |
| Enterprise | $99/mo | Unlimited | 100,000+ |

---

## 📱 AR Support

| Platform | Format | Browser |
|----------|--------|---------|
| Android | WebXR / GLB | Chrome |
| iOS | USDZ | Safari Quick Look |
| Desktop | model-viewer fallback | All |

---

## 🔑 API Reference

```
GET  /api/models          → List all models for merchant
POST /api/models          → Upload new 3D model
GET  /api/models/:id      → Get model details
PUT  /api/models/:id      → Update model config
DELETE /api/models/:id    → Delete model

GET  /api/products        → Sync Shopify products
POST /api/products/link   → Link model to product
POST /api/analytics       → Log view events
GET  /api/analytics       → Get analytics data
```

---

## 📋 App Store Listing Tips

- **App name**: Forge3D — 3D Product Configurator & AR
- **Tagline**: Let customers configure and visualize products in 3D before buying
- **Category**: Product display, Store design
- **Key Features to Highlight**:
  - Real-time 3D with drag-to-rotate
  - AR View in Room (iOS & Android)
  - Color + material configurator
  - One-click embed — no coding required
  - Analytics dashboard
  - Works with any Shopify theme

---

*Built with Three.js · Powered by Forge3D*
