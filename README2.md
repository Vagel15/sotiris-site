# Sotiris Hatzinikolaou – online shop (Next.js + Supabase)

OVERLAY: copy this folder on top of the Next.js project from phase 1
(replace files when asked). Phase 2 adds the catalog, customer login and the owner's admin panel.

## What is new in phase 2
- /shop (products, categories, search) and /shop/<slug> (product page with sizes, materials, stock)
- /login (sign in / sign up), /account, sign out. Email confirmation is required.
- /admin (owner only): products, categories, sizes/materials/stock, photo upload
- Session refresh (src/proxy.ts), security headers (next.config.ts), input validation (Zod)
- The header search box, category button and account icon now work. The cart is a placeholder.

## 1. Update the project
1. Copy this folder over your existing `sotiris-shop` project (replace files).
2. `npm install zod @supabase/supabase-js @supabase/ssr server-only`
3. Check your Next.js version: `npx next --version`
   - 16 or newer: keep `src/proxy.ts` as it is.
   - 15 or older: rename `src/proxy.ts` to `src/middleware.ts` and rename the function `proxy` to `middleware`.
     (Without this, logins expire after about an hour.)
4. In `.env.local` use the NEW variable names from `.env.example`
   (`NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` replaces `..._ANON_KEY`, and add `NEXT_PUBLIC_SITE_URL`).

## 2. Supabase setup
1. SQL editor: run `supabase/migrations/0002_categories.sql` (0001 was run in phase 1).
2. Authentication -> URL configuration: set Site URL to your site address
   (http://localhost:3000 while testing) and add it to the redirect URLs.
3. Authentication -> Email templates -> "Confirm sign up": change the link to
   `<a href="{{ .SiteURL }}/auth/confirm?token_hash={{ .TokenHash }}&type=email">Confirm your email</a>`
4. Supabase's built-in email sender is limited. Before launch, connect a real SMTP provider
   (Authentication -> SMTP settings).

## 3. Make the owner an admin
1. Run the site, open /login and sign up with the owner's email, then confirm the email.
2. In the SQL editor run (use the real email):
       update profiles set is_admin = true
       where id = (select id from auth.users where email = 'OWNER-EMAIL');
3. Open /admin. Non-admins see a 404 there.

## 4. Test checklist
- Add a category, add a product, add a size/material variant, upload a photo.
- Open /shop and the product page; try the search and the category buttons.
- Sign out and check that /admin shows 404.
- Sign in with a normal (non-admin) account and check that /admin shows 404.

## Security notes
- Prices, stock and every product change are handled on the server. The service-role key is only used in
  `src/lib/supabase/admin.ts` after an admin check.
- Row Level Security stays ON for every table (migration 0001).
- Put Cloudflare (free) in front of the site for DDoS protection and rate limiting on /login.
- Not done yet (phase 3 or later): cart, checkout and payments, order emails, a strict Content-Security-Policy,
  automated tests.

## Next: phase 3
Cart, checkout with a hosted payment page, payment webhook, order confirmation emails, order history.
