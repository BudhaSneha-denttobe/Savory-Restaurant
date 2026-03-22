# Savory Restaurant - E-Commerce Food Ordering System

A colorful, animated e-commerce restaurant website that simulates a real dining experience. Users browse food by category (Starters, Main Course, Beverages, Desserts), add items to cart with images, and enjoy data persistence via localStorage. Built with HTML, CSS, and JavaScript following **Software Development Life Cycle (SDLC)** principles.

---


## 1. Requirement Analysis

### Purpose of the Website
The website serves as an **e-commerce online food ordering system** for a restaurant. It replicates the experience of being seated at a restaurant with a menu—browsing starters, main courses, beverages, and desserts—and placing an order. The system includes visual appeal (images, animations, colorful UI), cart functionality, and **connectivity** through localStorage for cart persistence across browser sessions.

### Functional Requirements
| ID | Requirement | Description |
|----|-------------|-------------|
| FR1 | Categorized Menu | Display food items in categories: Starters, Main Course, Beverages, Desserts |
| FR2 | Food Images | Show an image for each menu item |
| FR3 | Add to Cart | Allow users to add items to the cart with a single click |
| FR4 | View Cart | Display all items in cart with thumbnails and prices |
| FR5 | Remove from Cart | Allow users to remove items from the cart |
| FR6 | Calculate Total | Show running total of all items in the cart |
| FR7 | Cart Persistence | Save cart to localStorage so it survives page refresh and browser close (Connectivity) |

### Non-Functional Requirements
| ID | Requirement | Description |
|----|-------------|-------------|
| NFR1 | Colorful UI | Vibrant, restaurant-themed design with gradients and modern typography |
| NFR2 | Animations | Smooth animations for page load, hover effects, cart updates, and visual feedback |
| NFR3 | Fast Performance | Lightweight, minimal external dependencies (only fonts and images) |
| NFR4 | Responsive Layout | Works on desktop and tablets; degrades gracefully on smaller screens |
| NFR5 | User-Friendly | Clear category tabs, intuitive buttons, visual feedback on actions |

---

## 2. System Design

### UI Layout
```
┌─────────────────────────────────────────────────────────────────────────┐
│                    SAVORY RESTAURANT                    [Cart: 3]        │
│            Experience a culinary journey — Order your perfect meal       │
├──────────────────────────────────────────┬──────────────────────────────┤
│  [Starters] [Main Course] [Beverages] [Desserts]                        │
│                                          │                              │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐    │   YOUR ORDER (3)             │
│  │ [Image] │ │ [Image] │ │ [Image] │    │   ┌────────────────────────┐ │
│  │ Garlic  │ │Bruschetta│ │  Soup   │    │   │ [img] Pizza    $14.99  │ │
│  │ $5.99   │ │  $7.49   │ │  $6.99  │    │   │ [img] Burger   $12.99  │ │
│  │ [Add]   │ │ [Add]   │ │ [Add]   │    │   │ [img] Juice    $4.99   │ │
│  └─────────┘ └─────────┘ └─────────┘    │   └────────────────────────┘ │
│  ...                                     │   Total: $32.97              │
└──────────────────────────────────────────┴──────────────────────────────┘
```

### Data Flow
1. **Page Load** → Load cart from `localStorage` (if any) → Render menu and cart
2. **User selects category** → Filter menu by category → Re-render menu section
3. **User clicks "Add to Cart"** → Append item to `cart` array → `saveCart()` writes to localStorage → `renderCart()` updates DOM → `updateCartBadge()` updates count
4. **User clicks "Remove"** → Remove item from `cart` array → Same save/render flow
5. **User refreshes or returns** → `loadCart()` reads from localStorage → Cart restored

### Component Overview
| Component | Responsibility |
|-----------|----------------|
| `menuData` | Static menu items organized by category |
| `cart` | In-memory array of selected items |
| `localStorage` | Persistent storage key: `savory_restaurant_cart` |
| `showCategory()` | Renders menu for selected category |
| `addToCart()` / `removeFromCart()` | Modify cart, persist, re-render |

---

## 3. Implementation

### Technology Stack
- **HTML5**: Semantic structure, sections for menu and cart
- **CSS3**: Variables, Flexbox, Grid, keyframe animations, gradients
- **JavaScript (ES6+)**: Cart logic, localStorage API, DOM manipulation

### File Structure
```
c:\spm\
├── index.html    # Single-file application (HTML + CSS + JS)
└── README.md     # SDLC documentation
```

### Key Implementation Details
- **Images**: Sourced from Unsplash CDN with fallback to placeholder
- **Animations**: `fadeInDown`, `slideUp`, `float` (bubbles), `pulse` (cart badge), `cartItemIn`
- **Connectivity**: `localStorage.setItem()` / `localStorage.getItem()` for cart persistence

---

## 4. Testing

### Test Cases

| Test ID | Test Case | Steps | Expected Output |
|---------|-----------|-------|-----------------|
| TC1 | Category switching | Click Starters, Main, Beverages, Desserts | Menu updates to show only that category’s items |
| TC2 | Add item | Click "Add to Cart" on any item | Item appears in cart; total updates; badge increments |
| TC3 | Add multiple items | Add items from different categories | All items appear in cart; total is sum of prices |
| TC4 | Remove item | Click "Remove" on a cart item | Item removed; total recalculated; badge decrements |
| TC5 | Empty cart | Remove all items | "Your cart is empty" message; Total = $0.00 |
| TC6 | Cart persistence (Connectivity) | Add items, refresh page (F5) | Cart remains populated with same items |
| TC7 | Cart persistence across session | Add items, close browser, reopen and open index.html | Cart still contains items (localStorage) |
| TC8 | Image fallback | Disconnect internet or use invalid image URL | Placeholder image appears (onerror handler) |

---

## 5. Deployment

### How to Run

1. **Double-click**
   - Open `index.html` in File Explorer
   - Opens in default browser

2. **Terminal (Windows)**
   ```powershell
   cd c:\spm
   start index.html
   ```

3. **Live Server (VS Code/Cursor)**
   - Install "Live Server" extension
   - Right-click `index.html` → "Open with Live Server"

4. **Python HTTP Server** (optional, for local hosting)
   ```powershell
   cd c:\spm
   python -m http.server 8000
   ```
   - Open `http://localhost:8000` in browser

> **Note**: localStorage works best when served over `http://` or `https://`. Opening via `file://` works in most browsers, but some may restrict localStorage.

---

## 6. Maintenance

### Future Improvements (Aligned with SDLC)

| Phase | Improvement | Description |
|-------|-------------|-------------|
| **Requirements** | Login System | User accounts, order history, favorites |
| **Design** | Quantity selector | +/- buttons per item instead of duplicate entries |
| **Implementation** | Backend API | Replace static menu with database; real order submission |
| **Implementation** | Payment Integration | Stripe, PayPal for checkout |
| **Testing** | Unit tests | JavaScript tests for cart logic |
| **Deployment** | CI/CD | Auto-deploy to hosting (Netlify, Vercel) |
| **Maintenance** | Admin Panel | Add/edit menu items, view orders |
| **Maintenance** | Search & filters | Search by name, filter by dietary (veg/non-veg) |

---

## SDLC Lifecycle Summary

| Phase | Deliverable |
|-------|-------------|
| **1. Requirement Analysis** | Functional & non-functional requirements documented above |
| **2. System Design** | UI layout, data flow, component design |
| **3. Implementation** | `index.html` (landing), `menu.html` (menu), `cart.html` (cart) |
| **4. Testing** | Test cases (TC1–TC8) with expected outputs |
| **5. Deployment** | Run instructions for multiple environments |
| **6. Maintenance** | Future improvements and enhancement roadmap |
