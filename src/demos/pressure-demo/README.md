# zenvorp â€“ Premium Pressure Washing & Exterior Cleaning Website

A custom-designed, conversion-optimized, responsive website for **zenvorp**, an American pressure washing and exterior cleaning company. Features interactive before-and-after transformation comparisons, 8 specialized service modules, an interactive photo gallery with lightbox, and direct WhatsApp quote request integration.

---

## ðŸ“ Project Structure

```text
zenvorp/
â”‚
â”œâ”€â”€ index.html                   # Semantic HTML5 with SEO & Schema.org LocalBusiness metadata
â”‚
â”œâ”€â”€ css/
â”‚   â””â”€â”€ style.css               # Design tokens, responsive grid, animations & before-after slider CSS
â”‚
â”œâ”€â”€ js/
â”‚   â””â”€â”€ script.js               # Vanilla JavaScript: drag slider, accordion, carousel, lightbox & validation
â”‚
â”œâ”€â”€ assets/
â”‚   â”œâ”€â”€ images/                 # High-resolution pressure washing photography
â”‚   â”‚   â”œâ”€â”€ pw-hero.jpg
â”‚   â”‚   â”œâ”€â”€ pw-about.jpg
â”‚   â”‚   â”œâ”€â”€ pw-why.jpg
â”‚   â”‚   â”œâ”€â”€ pw-cta-bg.jpg
â”‚   â”‚   â”œâ”€â”€ service-driveway.jpg
â”‚   â”‚   â”œâ”€â”€ service-house.jpg
â”‚   â”‚   â”œâ”€â”€ service-roof.jpg
â”‚   â”‚   â”œâ”€â”€ service-deck.jpg
â”‚   â”‚   â”œâ”€â”€ service-patio.jpg
â”‚   â”‚   â”œâ”€â”€ service-commercial.jpg
â”‚   â”‚   â”œâ”€â”€ service-gutter.jpg
â”‚   â”‚   â”œâ”€â”€ service-parking.jpg
â”‚   â”‚   â”œâ”€â”€ ba-driveway-before.jpg
â”‚   â”‚   â”œâ”€â”€ ba-driveway-after.jpg
â”‚   â”‚   â”œâ”€â”€ ba-concrete-before.jpg
â”‚   â”‚   â”œâ”€â”€ ba-concrete-after.jpg
â”‚   â”‚   â”œâ”€â”€ ba-patio-before.jpg
â”‚   â”‚   â”œâ”€â”€ ba-patio-after.jpg
â”‚   â”‚   â”œâ”€â”€ ba-house-before.jpg
â”‚   â”‚   â”œâ”€â”€ ba-house-after.jpg
â”‚   â”‚   â”œâ”€â”€ ba-deck-before.jpg
â”‚   â”‚   â”œâ”€â”€ ba-deck-after.jpg
â”‚   â”‚   â”œâ”€â”€ gallery-driveway.jpg
â”‚   â”‚   â”œâ”€â”€ gallery-house.jpg
â”‚   â”‚   â”œâ”€â”€ gallery-roof.jpg
â”‚   â”‚   â”œâ”€â”€ gallery-patio.jpg
â”‚   â”‚   â”œâ”€â”€ gallery-deck.jpg
â”‚   â”‚   â”œâ”€â”€ gallery-sidewalk.jpg
â”‚   â”‚   â”œâ”€â”€ gallery-commercial.jpg
â”‚   â”‚   â””â”€â”€ gallery-equipment.jpg
â”‚   â””â”€â”€ icons/                  # Crisp inline SVG icons
â”‚
â””â”€â”€ README.md                   # Project documentation & local setup instructions
```

---

## ðŸŽ¨ Brand Identity & Design System

- **Business Name**: zenvorp
- **Industry**: Pressure Washing & Exterior Cleaning Services
- **Design Aesthetic**: Premium American home-service company; powerful, modern, clean, and reliable.
- **Color Palette**:
  - **Primary Navy**: `#0B1F3A`
  - **Deep Navy**: `#071426`
  - **Electric Blue**: `#1677E8` (Primary CTAs & highlights)
  - **Aqua Accent**: `#21C7D9` (Accents & badges)
  - **White**: `#FFFFFF`
  - **Light Background**: `#F4F8FC`
  - **Text**: `#243447`
  - **Muted Text**: `#66758A`
  - **WhatsApp Green**: `#25D366`
- **Typography**:
  - Headings: `Plus Jakarta Sans`
  - Body: `Inter`

---

## ðŸš€ Key Website Features

1. **Three Dedicated Demo Banners**:
   - **Top Demo Banner**: Displays `"DEMO WEBSITE | You're viewing a demonstration website for zenvorp."` above navigation.
   - **Middle Demo Banner**: Post-services banner reading `"SEE WHAT A PROFESSIONAL WEBSITE CAN DO FOR YOUR BUSINESS."` with a WhatsApp CTA.
   - **Bottom Demo Banner**: Pre-footer banner with `"Ready to Bring Back Your Property's Shine?"` and a `"Chat With Us"` CTA.
2. **Fixed WhatsApp Bottom Banner**:
   - Floating widget anchored to viewport bottom-right corner.
   - Displays WhatsApp icon and phone number: `+1 (412) 796-3968`.
   - Links directly to `https://wa.me/message/RVTZQMFL7I6OH1`.
   - Mobile-optimized compact pill with clearance padding.
3. **Hero Section with Water Droplets Effect**:
   - Split layout with headline: *"Restore the Beauty of Your Property."*
   - Dual CTAs: *"Get a Free Quote"* and *"Explore Our Services"*.
   - 3 trust indicators: Residential Cleaning, Commercial Cleaning, Exterior Surface Cleaning.
   - Floating commercial power wash badge and subtle floating water droplet animations.
4. **Trust Indicators Bar**:
   - 4 core capabilities: Professional Equipment, Attention to Detail, Flexible Service Options, Customer-Focused Approach.
5. **8 Pressure Washing Services**:
   1. Driveway Pressure Washing
   2. House Washing
   3. Roof Soft Washing (specialized low pressure)
   4. Deck and Fence Cleaning
   5. Patio and Sidewalk Cleaning
   6. Commercial Pressure Washing
   7. Gutter and Exterior Cleaning
   8. Parking Lot and Concrete Cleaning
   - Each card features a relevant photo, description, and WhatsApp prefilled quote request button.
6. **Interactive Before-and-After Transformation Slider**:
   - 5 selectable surface transformations: Driveway, Concrete Walkway, Patio, House Siding, Wooden Deck.
   - Draggable slider handle with BEFORE / AFTER labels. Supports mouse drag, click, and mobile touch swipe.
   - Clearly labeled illustrative demonstration content.
7. **Why Choose zenvorp & How It Works**:
   - Two-column advantage layout with commercial equipment photo and 6 benefits.
   - 4-step timeline: Get in Touch â†’ Discuss Your Property â†’ Request Your Quote â†’ Enjoy a Fresher Property.
8. **Our Work Gallery with Lightbox**:
   - 8 high-resolution photos categorized by surface type with interactive category filters and keyboard-navigable modal lightbox.
9. **Customer Testimonials Carousel**:
   - Sample demonstration reviews with 5-star ratings, touch swipe, auto-slide, pause on hover, and pagination dots.
10. **Interactive FAQ Accordion**:
    - 7 questions addressing pressure vs. soft washing, roof safety, surface types, and quote requests.
11. **Lead Generation Contact Form**:
    - Validation for name, email, phone, service required, property type, and message.
    - Encodes all fields and automatically opens a formatted inquiry in WhatsApp.

---

## ðŸ“ž Verified Business Information

- **WhatsApp & Phone**: `+1 (412) 796-3968`
- **WhatsApp Link**: `https://wa.me/message/RVTZQMFL7I6OH1`
- **Email**: `info@zenvorp.com`
- **Location**: `*`

---

## ðŸ’» Running Locally

Open `index.html` directly in any web browser:
```powershell
Start-Process "c:\Users\HP\Desktop\Templates\zenvorp\index.html"
```
Or run with Python or Node:
```bash
python -m http.server 8000 --directory c:\Users\HP\Desktop\Templates\zenvorp
```
