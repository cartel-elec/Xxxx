# CARTEL MULTI-ENGINEERING LTD — Website

A responsive, static multi-page company website ready for GitHub Pages, Netlify, Cloudflare Pages or any static web host.

## Pages
- `index.html` — Home
- `about.html` — Company profile
- `services.html` — Services
- `projects.html` — Project portfolio
- `contact.html` — Contact form and Kigali map
- `payment.html` — Card, Mobile Money, cryptocurrency and bank transfer request options

## Contact information currently configured
- Email: roi.nipatrick@gmail.com
- Phone / WhatsApp: +250 788 725 620
- Map reference: Kigali, Rwanda

## Publish on GitHub Pages
1. Extract the ZIP.
2. Create a public GitHub repository.
3. Upload the contents of this folder (not the ZIP itself).
4. Open repository Settings → Pages.
5. Select Deploy from a branch → `main` → `/(root)` → Save.

## Payment integration status — important
The payment page is a payment-inquiry interface only. It does NOT currently process or confirm card, Mobile Money or cryptocurrency payments. No card data, PIN, password, private key or wallet secret is collected.

Before enabling live payments:
- Card payments: connect a supported payment gateway account and use its hosted checkout / secure tokenized integration.
- Mobile Money: integrate a licensed provider or aggregator (for example, a supported MTN MoMo / Airtel Money merchant collection service) and configure merchant credentials securely on a server.
- Cryptocurrency: decide which assets and network(s) are accepted, configure a business-controlled wallet or regulated processor, and display verified invoice-specific payment details.
- Add server-side payment verification/webhooks and issue receipts only after confirmed settlement.

Never place secret API keys in frontend JavaScript or publish them in a public GitHub repository. Do not accept payments to unverified wallet addresses or personal numbers.

## Customization
- Replace project images in `assets/` if you have higher-resolution approved project photographs.
- Update the Kigali map query in `contact.html` if you later provide the exact public business address.
- Update phone/email consistently in HTML and `script.js`.
