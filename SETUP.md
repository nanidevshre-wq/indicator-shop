# Setup (phone friendly)
1. Supabase: create project > SQL Editor > paste supabase/migrations/001_init.sql > Run.
2. Supabase > Project Settings > API: copy Project URL and the service_role key.
3. GitHub: create a private repo, upload these files (Add file > Upload files).
4. Vercel: Add New Project > import that repo > Environment Variables. Add every name in .env.example:
   SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY, SITE_URL (your https://...vercel.app), PRICE_MONTHLY (e.g. 29), PRICE_LIFETIME (e.g. 199),
   PAYMENT_MODE=demo, WEBHOOK_SECRET (any long random text), ADMIN_PASSWORD (long), ADMIN_SESSION_SECRET (different long random text).
5. Deploy. Open /admin, sign in. Buy a test order on the home page, then press "Test: mark paid" and "Mark granted".
6. Going live: pick the payment provider, add its call in lib/payment.ts, set PAYMENT_MODE=live, give the provider the URL
   https://YOUR-SITE/api/webhooks/payment and put its webhook secret in WEBHOOK_SECRET. Redeploy.
Never paste keys in chat.
