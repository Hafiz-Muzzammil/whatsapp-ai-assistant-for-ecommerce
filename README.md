# AUREL — AI WhatsApp Sales & Order Assistant (E-commerce)

An n8n workflow that turns a WhatsApp number into a 24/7 sales and order assistant for an online store. Built by **Hafiz Muzzammil** (Innovexa Digital) as his own project.

> This is a cleaned public copy. All private values (URLs, emails, sheet IDs, credential IDs, secrets) have been replaced with placeholders — fill in your own before activating.

## What it does

### For customers
- Replies 24/7 on WhatsApp and understands text, voice notes (transcribed), images (described) and PDFs (text extracted)
- Shows products with prices and stock, and sends product photos
- Lets customers place, track, change and cancel orders inside the chat
- Editable order summary before payment — quantity can change without re-entering name/address, totals update automatically
- Sends the store location pin on request
- Buffers rapid-fire messages and replies once; duplicate messages are ignored
- Remembers the conversation history

### For the store owner
- Email alerts for new orders, order changes, cancellations, refunds, complaints and payment proofs
- Payment screenshot checking: the amount in the screenshot is compared with the order total, and a mismatch is flagged instead of marking the order paid
- Signed **Payment received / Payment NOT received** buttons in the payment email
- Unknown questions are emailed to the owner with a signed **Answer this customer** button — the owner writes the answer in a form and it is sent to the customer from the chatbot number (within WhatsApp's 24-hour free-message window)
- Automatic follow-up to customers who chatted but did not order (configurable timing and message, sent once, only inside the 24-hour window)

### Safety by design
- The AI never writes to the order sheet directly. It only reads the catalog and the customer's own orders, then requests an action.
- Code validates name, address, served city, payment method, product, quantity and stock before an order is saved.
- Prices come from the sheet, delivery charges from config. If the total shown differs from the real total, the customer must confirm the corrected total first.
- Stock is reduced on order and restored on cancel. Edits/cancels only apply to the customer's own orders in allowed statuses.

## Setup

1. **Import** `aurel-whatsapp-assistant.json` into n8n (Workflows → Import from File). It imports inactive.
2. **Create and select credentials** on the nodes that need them:
   - WhatsApp Cloud API (Meta) — send nodes
   - WhatsApp Trigger — incoming messages
   - OpenAI — chat, transcription, image/PDF understanding
   - Google Sheets (OAuth2) — catalog and orders
   - Gmail (OAuth2) — owner/team email alerts
   Every credential reference in this copy is a placeholder (`REPLACE_WITH_YOUR_CREDENTIAL_ID`).
3. **Prepare a Google Sheet** with your product catalog and orders tabs, and copy its ID.
4. **Fill the `Set Configuration Parameters` node** (see placeholders below).
5. **Run `Initialize Tables Manually` once** to create the n8n data tables (messages, unanswered questions, follow-ups).
6. **Point Meta's WhatsApp webhook** at the workflow's WhatsApp Trigger production URL. Your n8n instance must be reachable over public HTTPS.
7. **Test** with your own number: browse products, place an order, send a payment screenshot, ask a question the bot cannot answer, then publish/activate.

## Config placeholders to fill

In the `Set Configuration Parameters` node:

| Key | Placeholder in this copy | What to put |
|---|---|---|
| `googleSheetId` | `YOUR_GOOGLE_SHEET_ID` | ID of your catalog/orders Google Sheet |
| `publicBaseUrl` | `https://your-n8n-domain.example.com` | Public HTTPS base URL of your n8n instance (used for the signed email buttons) |
| `paymentActionSecret` | `CHANGE_ME_TO_A_LONG_RANDOM_SECRET` | A long random string only you know — signs the email action links |
| `teamEmail` | `owner@your-store.example.com` | Owner/team email for alerts and unknown questions |

Also review the demo business values in the same node — `businessName`, `assistantName`, `businessInfo`, `currency`, `deliveryCharge`, `freeDeliveryAbove`, `servedCities`, `paymentMethods`, `paymentInstructions`, `returnPolicy`, store location, and the follow-up switches (`followUpEnabled`, `followUpAfterHours`, `followUpMessage`) — and set them for your store.

## Notes

- WhatsApp free-form replies only work within 24 hours of the customer's last message; outside that window Meta requires an approved template message (paid).
- Keep your real workflow export private: it contains your URLs, emails, sheet ID and secret. Only share a scrubbed copy like this one.
- Built with n8n, Meta WhatsApp Cloud API, OpenAI and Google Sheets.

## Author

Hafiz Muzzammil — Full-Stack Developer | AI Automation Specialist
Innovexa Digital — https://innovexadigital.com
