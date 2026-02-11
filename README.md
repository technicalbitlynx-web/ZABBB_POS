# Zabbb Phone Accessories POS

A full-featured Point of Sale system built with React and Electron for Zabbb Phone Accessories.

## Features

- **POS Terminal** — Barcode scanning, cart management, receipt printing
- **Inventory Management** — Batch tracking, FIFO costing, expiration alerts, ABC analysis
- **Sales Analytics** — Revenue, profit, employee performance, date-range filtering
- **Credit Management** — Customer credit tracking with payment history
- **Supplier Management** — Purchase records, payment tracking
- **User Management** — Manager/Teller roles with access control
- **Data Tools** — JSON backup/restore, CSV export, bulk operations

## Quick Start

### Run in Browser (localhost)

```bash
npm run serve
```

Then open [http://localhost:3000](http://localhost:3000) in your browser.

### Run as Electron Desktop App

```bash
npm install
npm start
```

### Build for Windows

```bash
npm install
npm run build
```

## Default Login

| Role    | Username | Password |
|---------|----------|----------|
| Manager | admin    | admin    |
| Teller  | 1        | 1        |

## Project Structure

```
├── index.html          # Main POS application (React SPA)
├── main.js             # Electron entry point
├── package.json        # Project configuration
├── lib/                # Vendor libraries (offline)
│   ├── react.development.js
│   ├── react-dom.development.js
│   ├── babel.min.js
│   └── tailwind.js
├── assets/
│   ├── images/         # Logos, backgrounds, media
│   └── icons/          # Application icons
└── archive/            # Legacy and draft files
    ├── drafts/         # Experimental versions
    └── legacy/         # Previous versions
```

## Tech Stack

- **Frontend:** React 18 (JSX with Babel), Tailwind CSS
- **Desktop:** Electron
- **Storage:** localStorage (CSV format)
- **Build:** electron-packager

## License

ISC — Bitlynx Controls Ltd
