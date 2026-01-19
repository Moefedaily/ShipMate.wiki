## 1. Purpose of the Design System

The ShipMate design system defines the **visual and interaction foundations** of the application to ensure:

* Visual consistency across all pages and roles (Sender, Driver, Admin)
* Scalability as features grow
* Clear separation between **design decisions** and **implementation**
* Maintainability and ease of collaboration

This system applies to:

* Public landing pages
* Authentication flows
* Sender, Driver, and Admin dashboards

---

## 2. Design Principles

The design system is guided by the following principles:

1. **Clarity over decoration**
   ShipMate is a logistics platform. Interfaces must prioritize clarity, trust, and usability.

2. **Consistency across roles**
   While Sender, Driver, and Admin dashboards have different purposes, they share the same visual language.

3. **Semantic design, not hardcoded styling**
   Visual elements are defined through semantic roles (e.g., primary action, success state), not arbitrary colors or sizes.

4. **Enterprise-grade neutrality**
   The interface avoids trendy or decorative styles in favor of a professional, calm appearance suitable for real-world usage.

---

## 3. Typography System

### Font Family

ShipMate uses a **single font family across the entire application** to ensure consistency and readability.

* **Primary font**: Inter
* **Fallbacks**: system UI fonts (platform defaults)

**Rationale**:

* Designed specifically for user interfaces
* Excellent readability at small sizes
* Neutral and professional appearance
* Widely adopted in enterprise and SaaS products

---

### Typographic Roles

Typography is defined using **semantic roles**, not page-specific styles.

* **Display**: Landing page hero titles
* **Heading**: Section titles
* **Subheading**: Card and block titles
* **Body**: Main content text
* **Muted text**: Secondary or contextual information
* **Label**: Form labels
* **Caption**: Helper text and metadata

Pages and components must use these roles consistently and must not introduce custom text styles.

---

## 4. Color System

### Color Philosophy

ShipMate uses a **semantic color system** where colors represent **meaning**, not decoration.

Components do not use raw color values directly.
They rely on **design tokens** that express intent.

---

### Brand Color

* **Primary brand color**: Orange (warm, high-contrast)

Used for:

* Primary call-to-action buttons
* Active states
* Key highlights

The exact shade may evolve, but its **semantic role remains constant**.

---

### Neutral Colors (Core of the UI)

Neutral colors form the majority of the interface and are used for:

* Application background
* Cards and surfaces
* Borders and dividers
* Primary and secondary text

Neutral tones ensure:

* Reduced cognitive load
* Better readability
* A calm, professional feel

---

### Status Colors (Business-State Driven)

Status colors are directly aligned with backend states and business logic.

* **Success**: Completed, delivered, approved
* **Warning**: Pending, in review, waiting for action
* **Info**: In transit, processing
* **Danger**: Rejected, failed, escalated

These colors are **functional**, not decorative, and must be used consistently across the application.

---

## 5. Spacing & Layout System

### Spacing Scale

ShipMate uses a predefined spacing scale (e.g., small → large) to ensure consistent layout rhythm.

This scale applies to:

* Margins
* Padding
* Gaps between elements
* Section spacing

Random or page-specific spacing values are avoided.

---

### Layout Containers

The application defines standard containers for:

* Public pages
* Dashboards
* Content sections

This prevents:

* Overly wide layouts
* Inconsistent density between pages
* Visual fragmentation

---

## 6. Elevation & Shape

### Border Radius

A limited set of border radius values is used:

* Standard radius for cards, buttons, and panels
* Smaller radius for inputs, badges, and tags

This creates a cohesive visual identity without unnecessary variation.

---

### Elevation (Shadows)

Elevation is used sparingly and semantically:

* Low elevation for cards
* Higher elevation for overlays and dropdowns

Admin interfaces intentionally use **less elevation** to emphasize information density and seriousness.

---

## 7. Button System

Buttons are defined by **role**, not appearance.

* **Primary**: Main action (Create shipment, Accept delivery, Confirm)
* **Secondary**: Alternative or less prominent actions
* **Ghost / Tertiary**: Low-emphasis actions
* **Danger**: Destructive actions (Admin use cases)

Each button role supports:

* Default state
* Hover state
* Disabled state
* Loading state

Buttons must not be visually redefined per page.

---

## 8. Forms & Inputs

Forms follow a global, consistent pattern across the application.

Defined globally:

* Input height and spacing
* Label placement
* Error message style
* Focus and validation states

This ensures:

* Predictable user experience
* Reduced user errors
* Faster form completion

---

## 9. Theming & Future Scalability

The design system is **theme-ready by design**.

* Light theme is the default
* Dark mode and brand variations can be added later
* Semantic tokens allow theme changes without modifying components

This approach future-proofs the frontend without increasing current complexity.

---

## 10. Scope & Enforcement

This design system applies to:

* All new components
* All pages and dashboards
* All future features

Page-level or component-level visual overrides are discouraged unless explicitly justified.

---

