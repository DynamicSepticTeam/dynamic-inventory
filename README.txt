DYNAMIC SEPTIC SERVICE — INVENTORY PROTOTYPE v0.1

WHAT THIS TEST DOES
- Sample parts catalog with septic-related fittings and supplies
- Search by part name, SKU or barcode
- Phone camera barcode scanning in supported browsers (Chrome on Android is a good first test)
- Shop + Truck 1 + Truck 2 + Truck 3 quantities
- Inventory transfers between locations
- Record parts used against a job reference
- Low-stock flags and a simple activity log
- Installable PWA experience when served from an HTTPS website

IMPORTANT LIMITATIONS
- This is a single-device prototype. Data is stored in that browser's local storage.
- It is NOT yet shared across employee phones or computers.
- It is NOT connected to Jobber.
- Do not use it as the official inventory record or enter critical business data.
- Barcode camera support varies by browser/device. Manual barcode/SKU entry is available as a fallback.

HOW TO TEST
1. Host the contents of this folder on an HTTPS static website.
2. Open the website in Chrome on your phone.
3. Use the browser menu and choose “Add to Home screen” or “Install app”.
4. Test adding parts, searching, scanning, transfers, and job usage.

NEXT STEP FOR A SHARED COMPANY APP
A production version needs employee authentication and a central database (such as PostgreSQL), audit history, backups, and then a Jobber API integration. This prototype deliberately does not create hosting resources or connect to Jobber.
