# Nyra Opticals - Luxury Eyewear & Comprehensive Vision Care Website

A modern, high-performance, mobile-first responsive website designed for **Nyra Opticals**, an optical shop and clinical optometry practice. Built using clean, semantic HTML5, modern CSS3 (with CSS Custom Properties, Flexbox, CSS Grid, and fluid responsive design), and vanilla JavaScript.

---

## 🌟 Key Features

### 1. Dual Device Optimization (Mobile Phones & Desktop Computers)
- **Fluid Breakpoints**: Calibrated for mobile smartphones (320px–640px), phablets/tablets (641px–1023px), and desktop widescreen displays (1024px+).
- **Mobile Drawer Navigation**: Animated hamburger menu with full touch-friendly tap targets (minimum 44x44px adhering to WCAG standards).
- **Horizontal Swipeable Categories**: Category filter pills scroll smoothly on touch screens.
- **Adaptive Modals & Drawers**: Slide-out shopping cart and modals adjust seamlessly between full-screen on mobile and centered dialogues on desktop.

### 2. Interactive Eyewear Catalog
- **Diverse Frame Shapes**: Classic Square, Round, Teardrop Aviator, Cat-Eye, and Geometric Hexagonal.
- **Dynamic Color Switcher**: Real-time vector SVG rendering updates frame acetate and rim colors (Matte Obsidian, Havana Tortoise, Japanese Titanium, etc.) with zero image lag.
- **Filter & Sort Engine**: Filter by Frame Shape, Category (Eyeglasses, Sunglasses, Blue-Light Blocking, Titanium), Gender (Unisex, Men, Women), and Sort by Price or Rating.
- **Instant Search Bar**: Live auto-complete search in the header matching frame styles, colors, materials, and categories.

### 3. Smart Face Shape & Style Advisor
- Interactive 3-step styling quiz:
  1. Select face silhouette (Oval, Round, Square, Heart, Diamond).
  2. Choose preferred aesthetic (Minimalist, Bold & Statement, Vintage Retro, Executive).
  3. Generates tailored optical recommendations explaining why specific silhouettes complement facial geometry.

### 4. Interactive Precision Lens Studio
- Real-time interactive lens simulator showcasing:
  - High-Clarity Single Vision (Anti-Reflective & Scratch Resistant)
  - Nyra BlueGuard™ Filter (Screen strain defense)
  - Transitions® Light-Intelligent Photochromic (Clear indoors, dark outdoors)
  - Nyra HD Digital Progressive (Multi-focal seamless corridor)
- Dynamic price adjustments and coating breakdowns.

### 5. Clinical Eye Exam Online Booking
- Multi-service selector (Comprehensive Adult Exam, Contact Lens Fitting, Prescription Renewal, Dry Eye Therapy, Pediatric Vision).
- Optometrist selection (Chief Optometrist Dr. Elena Nyra, Dr. Julian Ross, Dr. Maya Patel).
- Real-time interactive time slot picker (Morning, Afternoon, Evening).
- Form validation and instant booking confirmation dialogue with unique appointment reference IDs (`#NYRA-EX-XXXX`).

### 6. Optical Bag & Prescription Checkout Flow
- Slide-out slide drawer with free expedited shipping progress tracker.
- Quantity adjustment, item deletion, and live price calculation.
- Coupon / Promo code system (Enter `NYRA15` for 15% discount).
- Prescription management:
  - Simulated drag-and-drop file upload for doctor Rx slips.
  - Manual numerical input table (OD, OS, SPH, CYL, AXIS, PD).
  - "Call my doctor / On-file" and "Non-prescription" options.
- Explanatory modal decoding optical abbreviations (OD, OS, SPH, CYL, AXIS, ADD, PD).

### 7. Brand Story & Trust Signals
- Optometrist credentials, fellowship distinctions, and clinical background.
- Direct Vision Insurance billing indicators (VSP, EyeMed, Davis Vision, FSA/HSA).
- Verified patient reviews and 5-star ratings.
- Interactive FAQ accordion for walk-in policy, turnaround times, and lens replacement.
- Store locator, hours of operation, and direct inquiry form.

---

## 📁 Project Structure

```text
nyra-opticals/
├── index.html        # Semantic HTML5 markup, accessibility, and SEO meta tags
├── styles.css        # Responsive stylesheet with design tokens, animations, and media queries
├── script.js         # Vanilla JavaScript application logic (catalog, cart, quiz, booking)
└── README.md         # Documentation and guide
```

---

## 🚀 How to Run & View

Because Nyra Opticals is built purely on native web standards (HTML5, CSS3, ES6 JavaScript) without heavyweight node dependencies or complex build steps:

1. **Directly in Browser**:
   - Double-click `index.html` to open it in Google Chrome, Microsoft Edge, Mozilla Firefox, or Safari.
2. **Local Development Server (Optional)**:
   - If using VS Code: Right-click `index.html` and click **"Open with Live Server"**.
   - Or using Python:
     ```bash
     python -m http.server 8000
     ```
     Then navigate to `http://localhost:8000` in your browser.

---

## 📱 Testing Responsiveness

To inspect mobile viewports:
1. Open `index.html` in your browser.
2. Press `F12` or `Ctrl + Shift + I` (on Windows) / `Cmd + Option + I` (on Mac) to open DevTools.
3. Toggle Device Toolbar (`Ctrl + Shift + M`).
4. Test on various devices:
   - **iPhone SE / 12 / 14 / 15** (375px–390px)
   - **Samsung Galaxy S20 / S22 / Pixel 7** (360px–412px)
   - **iPad / Tablets** (768px–1024px)
   - **Laptop & Desktop Displays** (1280px–1920px)

---

## 🎨 Brand Design Tokens

| Token | Hex Value | Role |
| :--- | :--- | :--- |
| **Primary Navy/Obsidian** | `#0B0F19` | Headers, brand typography, primary buttons |
| **Champagne Gold** | `#C99A5E` | Brand accent, badges, ratings, highlights |
| **Clinical Teal** | `#0D9488` | Health badges, optometrist certifications |
| **Background Surface** | `#F8FAFC` & `#FFFFFF` | Clean, high-legibility canvas |
| **Muted Slate** | `#64748B` | Secondary details, frame dimensions, specifications |

---

&copy; 2026 Nyra Opticals Inc. All rights reserved. Precision Vision • Artisanal Design.
