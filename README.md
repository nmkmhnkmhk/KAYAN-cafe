# ☕ KAYAN Coffee & Café — Digital Menu

<div align="center">

![KAYAN Banner](https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?w=900&h=300&auto=format&fit=crop&q=80)

**A premium mobile-first digital menu for KAYAN Coffee & Café, Cairo.**  
Built with React (no build tools) · Unsplash imagery · WhatsApp order integration

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open%20Menu-B87333?style=for-the-badge&logo=google-chrome&logoColor=white)](#)
[![Made in Cairo](https://img.shields.io/badge/Made%20in-Cairo%2C%20Egypt-1A1816?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PC9zdmc+)](#)

</div>

---

## 📱 Preview

| Hot Drinks | Cold Bar | Desserts | Order Sheet |
|:---:|:---:|:---:|:---:|
| Espresso classics & specialty lattes | Cold brew, iced drinks & non-coffee | Pastry grid & waffles | WhatsApp checkout |

---

## ✨ Features

- **5 menu categories** — Hot Drinks, Cold Drinks, Desserts, Snacks, Products
- **Live search** with 220ms debounce across all items
- **Item detail sheet** — swipe-up modal with size selector & quantity picker
- **Cart system** — floating bar shows live item count & total
- **WhatsApp order dispatch** — sends a formatted order message directly to the café
- **Required table number** — order cannot be sent without entering a table number
- **Image fallback** — broken images automatically replaced with a coffee placeholder
- **Mobile-first** — designed for 375–480px screens, works on all modern browsers
- **Zero build tools** — single HTML file, open directly in any browser

---

## 🗂️ Project Structure

```
kayan-menu/
└── kayan-menu.html     ← entire app (React + styles + data, self-contained)
└── README.md
```

The entire application lives in **one standalone HTML file**. No Node.js, no npm, no Vite, no bundler. Just open it in a browser.

---

## 🚀 Getting Started

### Option 1 — Open directly
```bash
# Just double-click kayan-menu.html
# Or open via terminal:
open kayan-menu.html          # macOS
start kayan-menu.html         # Windows
xdg-open kayan-menu.html      # Linux
```

### Option 2 — Serve locally (recommended for production testing)
```bash
# Python (built-in)
python3 -m http.server 3000

# Node (if installed)
npx serve .
```
Then visit `http://localhost:3000/kayan-menu.html`

### Option 3 — Deploy to Netlify (one click)
1. Drag and drop `kayan-menu.html` into [netlify.com/drop](https://app.netlify.com/drop)
2. Done — live URL in seconds.

---

## ⚙️ Configuration

Before going live, update these two values inside `kayan-menu.html`:

```js
// Line ~10 in the <script> block:

const WHATSAPP_NUMBER = "201000000000";
//                       ↑ Replace with your actual WhatsApp business number
//                         Format: country code + number, no + or spaces
//                         Egypt example: 201012345678
```

---

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| UI Framework | React 18 (UMD, no build step) |
| Styling | Inline styles + CSS-in-JS |
| Fonts | Google Fonts — Playfair Display, Inter, Cormorant Garamond |
| Images | Unsplash (hotlinked, with `onError` fallback) |
| Order Dispatch | WhatsApp `wa.me` deep link |
| Hosting | Any static host (Netlify, Vercel, GitHub Pages, cPanel) |

---

## 📋 Menu Sections

| Section | Items |
|---|---|
| ☕ Hot Drinks | Espresso, Americano, Cortado, Flat White, Latte, Cappuccino, Mocha, Pistachio Latte, Hazelnut Praline, Lavender Honey, Matcha, Hot Chocolate, Masala Chai, Qahwa |
| 🧊 Cold Drinks | Cold Brew, Nitro Cold Brew, Iced Latte, Iced Americano, Dalgona, Coffee Shake, Iced Pistachio, Lemon Mint, Blue Ocean, Iced Matcha, Virgin Mojito |
| 🍰 Desserts | Butter Croissant, Almond Croissant, Pistachio Roll, Dark Brownie, Basque Cheesecake, NY Cookie, Tiramisu, Crème Brûlée, Belgian Waffle, Pancake Stack |
| 🥗 Snacks | Avocado Toast, Acai Bowl, Club Brioche, Eggs Benedict, Triple Cheese Toast, Granola & Yogurt, Stuffed Dates, Chocolate Bark |
| 📦 Products | Coffee beans (3 origins), Biscotti, Chocolate Bar, Shortbread, Dates Gift Box, Granola Bag, Pistachio Cream Jar, Ceramic Mug, Travel Tumbler, Pour-Over Dripper |

---

## 🎨 Design System

```
Colors:
  --copper:        #B87333   ← primary brand color
  --copper-light:  #D4956A   ← accents & prices
  --copper-pale:   #F5EDE4   ← backgrounds & highlights
  --ivory:         #FAF8F5   ← page background
  --dark:          #1A1816   ← header & modals

Typography:
  Playfair Display  → headings, prices, item names
  Inter             → body text, UI labels
  Cormorant Garamond → subheadings, ornamental text
```

---

## 📦 How to Add / Edit Menu Items

All menu data lives in the `MENU_DATA` array inside `kayan-menu.html`. Each item follows this shape:

```js
{
  id: "my-item",           // unique string ID
  cat: "hot",              // "hot" | "cold" | "desserts" | "snacks" | "products"
  name: "My Drink",        // display name
  price: 120,              // base price in EGP
  sizes: [                 // null if no sizes
    { label: "M", price: 120 },
    { label: "L", price: 145 },
  ],
  badge: "New",            // small image badge (null to hide)
  tag: "Best Seller",      // pill tag under price (null to hide)
  featured: false,         // true = shows as large featured card (one per section max)
  desc: "Description...",  // shown in detail sheet
  gridStyle: "food",       // "food" = 2-col grid | "prod" = 3-col grid | omit for list
  subLabel: "250g bag",    // small label under price in product cards (null to hide)
}
```

Then add the image URL to the `IMG` object:
```js
const IMG = {
  "my-item": "https://images.unsplash.com/photo-XXXXXXXXXX?auto=format&fit=crop&w=800&q=80",
  // ...
};
```

---

## 🔒 Order Flow

```
Customer opens menu
       ↓
Browses categories / searches
       ↓
Taps item → size + quantity → "Add to Order"
       ↓
Floating cart bar appears
       ↓
Taps "Review Order" → enters TABLE NUMBER (required)
       ↓
Taps "Send via WhatsApp" → opens WhatsApp with pre-filled message
       ↓
Staff receives order on WhatsApp Business
```

---

## 📄 License

MIT — free to use, modify and deploy for any café or restaurant project.

---

<div align="center">

Built with ☕ for **KAYAN Coffee & Café** · Cairo, Egypt

*Where every cup tells a story.*

</div>
