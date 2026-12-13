---

## Frontend Prototype - Indivora Global Dashboard

A polished responsive single-page application has been added as a frontend prototype that can be hosted as a static site.

### Features

- **Dashboard Overview**: KPI cards with clearly marked demo/sample data
- **Buyer Discovery**: Search and filter interface with sample buyer cards
- **Buyer Pipeline**: Visual pipeline statuses (Lead, Qualified, Negotiation, Closed)
- **AI Inquiry Draft Generator**: Generates editable draft email text locally (never sends emails)
- **Farmer Procurement Form**: Local in-page demo interactions for adding procurement entries
- **Onion Price Tracker**: SVG-based price chart with sample/demo data

### How to Run Locally

1. Clone or download this repository
2. Navigate to the repository folder
3. Open `index.html` in any web browser (double-click the file)
4. No build tools or server required - it runs as a static HTML file

```bash
git clone https://github.com/shingadeanil/indivora-global-ai-onion-export-buyer-finder.git
cd indivora-global-ai-onion-export-buyer-finder
# Open index.html in your browser
```

### How to Deploy as a Static Site

This prototype requires no build tools. Deploy `index.html`, `styles.css`, and `app.js` to any static hosting:

**GitHub Pages:**
```bash
# Enable GitHub Pages from Settings > Pages
# Or use a GitHub Actions workflow
```

**Other Hosts:**
- Upload all three files to Netlify, Vercel, AWS S3, or any web server
- Serve the files from a simple Python server:
  ```bash
  python3 -m http.server 8000
  # Visit http://localhost:8000
  ```

### File Structure

- `index.html` - Main dashboard page with all sections
- `styles.css` - Complete responsive styling
- `app.js` - Interactive functionality (search, filters, form handling, email draft generation)

### Demo Data Notice

> All data displayed in the frontend prototype is **demo/sample data** for demonstration purposes only. This includes:
> - Buyer information and contact details
> - KPI metrics and export volumes
> - Onion price data and trends
> - Pipeline stages and statuses
> - Procurement entries

> **No real AI integrations, live buyer data, real market prices, database persistence, or email sending are implemented.** The email draft generator creates text locally in the browser only.

---

## Project Overview

**Indivora Global** is an AI-
