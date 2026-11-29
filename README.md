# Bolta Khata — بولتا کھاتہ

**Voice-first bookkeeping and inventory SaaS for small retail and grocery shops in Pakistan.**
Shopkeepers simply speak an entry in Roman Urdu or English (for example *"2 kilo cheeni becha 300 rupay, 100 naqad baqi udhaar, Ahmed"*) and Bolta Khata writes it into the right sheet, updates stock, tracks customer credit (udhaar) and builds a daily report.

🔗 **Live app:** https://bolta-khata.netlify.app
🌐 **Built by Digital Venture:** https://digital-venture-pk.pages.dev
👩‍💻 **Developer:** Sadaf Nalain — [GitHub](https://github.com/sadafnalain-hs) · [Contra](https://contra.com/sadaf_nalain)

---

## Screenshots (English mode)

| Dashboard | KPI cards |
|---|---|
| ![Dashboard](screenshots/01-dashboard.jpg) | ![KPIs](screenshots/02-dashboard-kpis.jpg) |

| Sales charts | Reorder list |
|---|---|
| ![Charts](screenshots/03-sales-charts.jpg) | ![Reorder](screenshots/04-reorder-list.jpg) |

| Voice entry | Sales sheet |
|---|---|
| ![Voice entry](screenshots/05-voice-entry.jpg) | ![Sales sheet](screenshots/06-sales-sheet.jpg) |

| Purchase sheet | Stock |
|---|---|
| ![Purchase](screenshots/07-purchase-sheet.jpg) | ![Stock](screenshots/08-stock.jpg) |

| Customer udhaar (credit) |
|---|
| ![Udhaar](screenshots/09-udhaar.jpg) |

## Demo video

A short walkthrough video of the app is available on request and on the [Digital Venture website](https://digital-venture-pk.pages.dev).

## Key features

- **Voice entry on every page** — free browser speech recognition (Chrome, Edge, Android, Safari) that understands Pakistani Roman Urdu and English. Entries can also be typed.
- **Smart parser** — picks out product, quantity, unit, total, cash paid, credit (udhaar), customer name and phone from one sentence.
- **Sales & Purchase sheets** — spreadsheet-style entries with time, quantity, rate, cash/credit split, supplier/customer and paid/baqi status. Returns and manual entries supported.
- **Automatic stock** — purchases increase stock, sales reduce it; reorder levels flag items as *Kam* (low) or *Khatam* (out) with a suggested buy quantity and estimated cost.
- **Customer udhaar ledger** — balance per customer, payments received, and a one-tap **WhatsApp reminder**.
- **Business dashboard** — total sales, gross profit, cash received, credit given, purchases, best-selling product by quantity and by revenue, 7-day sales chart and product-wise sales. Filter by today, 7 days, all time or any date.
- **Reports & export** — Excel download (with formulas), Print/PDF, dashboard download and WhatsApp report; a daily report opens automatically at closing time.
- **Bilingual UI** — switch between Urdu and English.
- **Secure accounts** — Google or email sign-in; every shopkeeper's data is kept separate in the cloud.
- **Mobile-first PWA** — installs on the phone like an app and works offline (voice needs internet).

## Tech stack

- HTML, CSS and JavaScript progressive web app (PWA) with service worker
- Firebase Authentication (Google + email) and Cloud Firestore (per-user data, security rules)
- Web Speech API for voice input, custom Roman Urdu / English parser
- Excel export with formulas and a print-ready PDF view
- Hosted free on Netlify

## Business model

One simple price for one year of use per shop — no hidden charges and no monthly fees. Free 5-day demo for new clients.

## Contact

Need a custom SaaS app, dashboard or data analytics solution?
**Sadaf Nalain — Digital Venture**
- Website: https://digital-venture-pk.pages.dev
- Email: sadafnalain@gmail.com
- WhatsApp: +92 314 6543538
