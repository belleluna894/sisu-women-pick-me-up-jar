Quick Home Services - Deployment & Webhooks Guide
================================================

Contents:
- Render deploy example (render.yaml included)
- Heroku Procfile included for convenience
- Paystack webhook: use /payments/paystack/webhook (configure in Paystack dashboard). Verify HMAC SHA512 signature using PAYSTACK_SECRET.
- Flutterwave webhook: use /payments/flutterwave/webhook (configure in Flutterwave dashboard). Verify 'verif-hash' header equals your FLUTTERWAVE_SECRET.
- Seed Delta location: run server/seed/seed.js
- Postman collection included: QuickHomeServices_Postman_Collection.json

Render deployment notes:
1. Create a Render web service, connect your GitHub repo, set branch to main.
2. Add env vars in Render settings: MONGO_URI, JWT_SECRET, PAYSTACK_SECRET, FLUTTERWAVE_SECRET.
3. Set start command to: npm run start (ensure package.json start script exists)

Local testing with ngrok:
1. npm run dev (start server)
2. ngrok http 5000
3. Use ngrok URL for webhooks in Paystack/Flutterwave dashboards.
