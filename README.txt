GENTLE BUILDING POS

LOCAL USE
1. Install Node.js 18 or newer.
2. Open PowerShell in this folder.
3. Run: npm start
4. Open http://localhost:3000
5. Sign in as the shop owner with username gentle and the password you supplied. The Owner can change these in Settings.
6. The Owner creates individual employee accounts in Settings. Public sign-up is disabled.

FEATURES
- Construction supplies catalogue; sand and stone are not listed.
- Unit costs and prices; owner-only product sales and profit report.
- Employee accounts, password sign-in, account settings to change username/password, and password-confirmed sign-out.
- Itemized receipts show the day's customer number and employee name.
- Customer numbers increment during the Accra day and restart at 0001 the next day.
- Stock additions and completed sales adjust inventory.
- Returns stay pending in a separate list until the Owner verifies them; only then are they added to inventory.
- Data persists in data/gentle-building.json. Back up that file regularly.

For local laptop use, start with START-GENTLE-BUILDING.bat and open http://127.0.0.1:3002. For online use, follow DEPLOY-ONLINE.txt. The online service and laptop installation keep separate data files.

This is a starter POS. MoMo is recorded as a payment method; it does not initiate a mobile-money payment. Prices are starter estimates and should be replaced with the shop's actual costs and selling prices before use.
