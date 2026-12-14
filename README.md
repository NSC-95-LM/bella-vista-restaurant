# Bella Vista Restaurant — Authentic Italian Cuisine

A responsive, single-page restaurant landing page built with semantic **HTML5** and **CSS3**. Designed to showcase *Bella Vista*, an authentic Italian restaurant founded in 1985, featuring a full-viewport hero banner, curated menu display, brand story, interactive reservation form, and multi-column footer.

---

## ✨ Key Features

- **Fixed Navigation Bar**: Sticky top header with brand logo, tagline, and smooth-anchor navigation links (`Home`, `Menu`, `About`, `Contact`).
- **Full-Viewport Hero Section**: `100dvh` hero banner with a dark gradient overlay over background photography, welcoming headline, and dual call-to-action buttons (*View Menu* & *Make Reservation*).
- **Curated Menu Section**: Structured menu layout with category headers, dish descriptions, superscript pricing badges, and hover lift effects.
- **About Us Section**: Two-column layout pairing the restaurant's heritage story (est. 1985 by the Rossi Family) with interior photography.
- **Contact & Reservation Form**: Split-grid layout displaying location/contact details alongside a reservation form (Full Name, Email, Contact Number, Date, Time, Guest Count, and Special Requests).
- **Multi-Column Footer**: Responsive auto-fit grid featuring brand summary, quick links, opening hours, social media links, and copyright notice.
- **Responsive Design & Animations**: Mobile-first media queries (`768px` and `480px` breakpoints) and CSS keyframe animations (`fadeInUp`) for smooth visual entry.

---

## 🛠️ Tech Stack & Design System

| Category | Details |
| :--- | :--- |
| **Markup** | HTML5 (Semantic tags: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) |
| **Styling** | CSS3 (Custom Properties / CSS Variables, Flexbox, CSS Grid, `@keyframes`) |
| **Color Palette** | Primary `#e74c3c` · Secondary `#2c3e50` · Accent `#3498db` · Warm Backgrounds (`antiquewhite`, `bisque`) |
| **Typography** | `Arial, Sans-Serif` with responsive font scaling |
| **Assets** | Local favicon (`images/favicon.ico`) & Unsplash photography |

---

## 📁 Project Structure

```text
001. bella-vista/
├── images/
│   └── favicon.ico       # Site favicon
├── index.html            # Main HTML5 document
├── style.css             # Complete stylesheet, animations & media queries
└── README.md             # Project documentation
```

---

## 🚀 Getting Started

No build tools or dependencies are required. To view the project locally:

1. Clone or download the repository.
2. Navigate to the `001. bella-vista` folder.
3. Open `index.html` directly in any modern web browser, or serve it with a local development server (e.g., VS Code **Live Server**).

---

## 📝 Notes

- The reservation form currently uses client-side HTML5 validation (`required` attributes) and is ready to be wired to a backend endpoint or form service.
- External images are loaded via Unsplash URLs, so an active internet connection is recommended for full visual rendering.
