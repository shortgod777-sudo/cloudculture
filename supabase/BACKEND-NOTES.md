# Cloud Culture backend notes (Supabase)

Production backend = Supabase project `ywzlvmhohdjyaiqwzpou` ("Cloud Culture Demo" is
only the project's display name). Storefront + staff tools call one RPC:
`POST /rest/v1/rpc/cloudculture_demo_rpc` {action, payload}, which delegates to
`cloudculture_demo.handle_request(action, payload)` (plpgsql, SECURITY DEFINER).

## 2027-01-01: demo gates removed, order emails live (Mitchell: "it's not a demo anymore, it's live")

Changes applied directly to `cloudculture_demo.handle_request` in the database
(original + intermediate definitions backed up in table
`cloudculture_demo._backup_20270101`, rows: handle_request, handle_request_pre_email,
handle_request_pre_shipmail):

1. Checkout contact email no longer restricted to `@example.com`
   (now a general email pattern). Same fix in the contact-form (`message`) action.
2. Pickup fulfilment unblocked (was hard-rejected with "Pickup is coming soon").
3. Demo wording removed from validation messages.
4. Order confirmation email: on successful checkout the function queues a Resend
   send via pg_net (`net.http_post`) with the order lines, totals, and payment
   instructions for the chosen method (e-transfer / PayPal / USDC). Wrapped in an
   exception handler so an email failure can never fail an order.
5. Shipped email: when `order_update` first moves an order to `shipped`, the
   customer gets a Resend email with carrier + tracking number + carrier tracking
   link (mail orders) or a local-courier note.

Email plumbing:
- pg_net extension enabled (2027-01-01).
- Resend API key "Cloud Culture order emails" (sending access, domain
  auth.cloudculture.ca) stored in Supabase Vault as secret `resend_api_key`.
  The function reads it from `vault.decrypted_secrets`.
- Sender: `Cloud Culture <orders@auth.cloudculture.ca>`.
- Auth emails (signup confirmations etc.) go through Supabase Auth SMTP
  (smtp.resend.com, sender accounts@auth.cloudculture.ca) — separate path, works.
  Note: Resend rejects `example.com` recipients with a 422; that is expected.

Verified 2027-01-01 end to end: real signup + confirmation email delivered;
checkout with real contact details saved order CC-DD7DA64002484840; second order
CC-E0D9CFBBFFEA4341 triggered the confirmation email (Resend id
01a2d050-85b0-71e2-837a-86f5c619b421, delivered).

Still open:
- Footer shows "BC LCRB Retail Licence No. [PLACEHOLDER]" — needs the real number.
- Test artifacts in production data: orders CC-DD7DA64002484840 and
  CC-E0D9CFBBFFEA4341 (test account delivered@resend.dev) — cancel from the staff
  dashboard when convenient.
