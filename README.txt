MONOMAS FASHION MMS
===================
Storefront: index.html
Admin dashboard: admin.html

Supabase is configured in supabase-config.js with the Project URL and browser-safe Publishable key.
Never put a Supabase secret/service_role key in browser files.

Admin setup:
1. In Supabase Authentication > Users, create the admin user.
2. Ensure that user's UUID is registered in public.admins.
3. Confirm the product-images Storage bucket exists and is public for image viewing.
4. Upload this entire folder to the existing Netlify site.

The admin dashboard supports sign-in, product photo upload, add/edit/hide/delete.
The storefront loads active products from public.products.
The bag currently hands off an item list to WhatsApp; this is not a complete online checkout.
OPay transfers are manually verified by the store. No automatic payment gateway is connected.

For browser operation, internet access and Supabase RLS policies are required.
