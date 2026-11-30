# Same Page, New Design (SPND)

> **Objective:** Take a plain, unpolished webpage and redesign the exact same page using professional frontend UI/UX design principles. All content, copy, labels, and text remain 100% identical between both versions to demonstrate the transformative power of design.

---

## 🚀 Live Demo & Structure

| File | Type | Description |
| :--- | :--- | :--- |
| **[`index.html`](index.html)** | **Comparison Studio** | Interactive dual-pane comparison studio with side-by-side view, device simulator (Desktop/Tablet/Mobile), and visual design audit. |
| **[`before.html`](before.html)** | **Plain Baseline** | Standard HTML and minimal CSS styling without visual hierarchy or design system. |
| **[`after.html`](after.html)** | **Redesigned Page** | Production-grade design with editorial typography, warm artisanal color palette, CSS Grid/Flexbox layouts, and rich interactivity. |

---

## 🎨 The 3 Most Important Design Improvements

### 1. Typographic Pairing & Scale Hierarchy
* **Before:** Default system font (`Arial`) with uniform weights, unmeasured line heights, and flat visual hierarchy.
* **After:** Editorial font pairing using **Playfair Display** (sophisticated serif headings) and **Plus Jakarta Sans** (clean, geometric sans-serif for UI and body copy). Fluid `clamp()` typography guarantees optimal reading rhythm across all screen sizes.

### 2. Spacing Scale, Card Elevation & Visual Rhythm
* **Before:** Dense edge-to-edge block layout with 10–20px margins and harsh default borders.
* **After:** Cohesive 8-point spacing system, rounded corners (`border-radius`), subtle multi-layered drop shadows, and card-based grid layouts for Features, Menu items, and Testimonials that give each section room to breathe.

### 3. Cohesive Design System & Responsive Layout
* **Before:** Raw grays, default blue hyperlinks (`#0066cc`), and a rigid HTML `<table>` that overflows on mobile devices.
* **After:** A bespoke coffee & cream palette (roasted espresso `#3b2219`, amber caramel `#c47c3e`, warm cream `#fbf9f6`), sticky glassmorphic navigation header, mobile-responsive card transformations, and full Light/Dark mode support.

---

## ✨ Interactive Features Included

* **Interactive Comparison Studio (`index.html`)**:
  * **Side-by-Side (50/50)** view to inspect sections in parallel.
  * **Device Mockups**: Instant toggle between Desktop, Tablet (768px), and Mobile (375px) viewports.
  * **Design Audit Modal**: In-depth dimension-by-dimension comparison table.
* **Live Menu Filter & Search (`after.html`)**:
  * Category filter tabs (*Coffee Special*, *Cold Drinks*, *Fresh Bakery*, *Savory Bites*).
  * Real-time search bar that filters menu items as you type.
* **Interactive Modals & Toasts (`after.html`)**:
  * **Reserve a Table** modal with date and party size selector.
  * **Order Online for Pickup** modal with instant checkout calculation.
  * Dynamic toast notification feedback for form submissions.
* **Live Cafe Hours Calculator (`after.html`)**:
  * Computes opening hours based on current local time and displays a real-time status pill (*"Open Now"* vs. *"Currently Closed"*).
* **Theme Switcher**:
  * One-click toggle between **Warm Cream (Light)** and **Deep Roast (Dark)** mode.

---

## 💻 Getting Started

Clone the repository and open `index.html` in your favorite web browser:

```bash
git clone https://github.com/i-am-gourav/SPND.git
cd SPND
open index.html
```

Or open `before.html` and `after.html` independently.

---

## 📄 Content Parity Guarantee

Both `before.html` and `after.html` share **100% identical copy, menu items, prices, testimonials, addresses, and labels**. No extra sections or rewritten text were introduced, keeping the focus strictly on design execution.
