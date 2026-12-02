# Thivyanand Digital

Standalone responsive service website built with HTML, CSS, and vanilla JavaScript. There is no build step.

## Configure before launch

In `app.js`, set the verified KYC values in `BUSINESS` exactly as they appear in the merchant account: full physical address, support email, support phone, live domain, and jurisdiction. The UI displays a pending-details message until each value is supplied. Those pending values are not sufficient for Razorpay verification.

Paste each live Razorpay Payment Link URL into the corresponding `PAYMENT_LINKS` entry (`starter`, `growth`, or `pro`). Empty links are disabled and show a support message.

Set `WEB3FORMS_ACCESS_KEY` to the access key from the Web3Forms dashboard. The contact form then posts to Web3Forms, shows a sending state, and reports success or a support fallback. The key is used in browser-side code, as required by Web3Forms; configure domain restrictions and spam controls in the Web3Forms account.

## Deployment and route refresh

Serve `index.html`, `styles.css`, and `app.js` from the site root. `_redirects` provides the Cloudflare Pages / Netlify SPA fallback. `vercel.json` rewrites all paths to `index.html` on Vercel. These rules cover direct visits and refreshes for the policy routes and other clean paths. Confirm the rewrite behavior after deploying to the selected host; it cannot be verified against the live domain from this source-only workspace.

The font loads from Google Fonts with system sans-serif fallbacks. No payment transaction is handled by this site itself; configured Razorpay links open on Razorpay.
