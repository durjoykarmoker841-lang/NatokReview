# Durjoy YT Pro — Credit System

বাংলা single-page video editor + Supabase login/wallet + 100 welcome credits + custom credit requests + manual admin approval.

## Project contents
- `index.html` — আপনার আপলোড করা Durjoy YT Pro HTML-এর উপর ভিত্তি করে মূল editor, login/signup, wallet, custom payment request এবং admin approval UI যুক্ত করা হয়েছে।
- `supabase/migrations/001_credit_system.sql` — database schema, RLS policies, one-time welcome bonus, atomic credit debit এবং approval RPC.
- `supabase/functions/` — authenticated Edge Functions: wallet, consume, request-payment, admin-approve.
- `docs/DEPLOYMENT_BN.md` — বাংলা deployment guide.
- `docs/SECURITY_AND_TESTING.md` — security and test checklist.

## Fixed decisions
- New verified account: **100 credits once**.
- Credit packages: **custom** — buyer enters BDT amount and requested credits; owner checks agreed rate before approving.
- Admin approval: **manual only**.
- Suggested initial costs in code: TTS 8 credits, completed video export 20 credits, ZIP export 3 credits. Change in `supabase/functions/consume/index.ts` and keep the client display in sync if you revise these.

## Important
1. The Supabase URL and anon/publishable key in `index.html` are public frontend config. Never put the `service_role` key there.
2. Each user supplies their own Gemini/Cartesia key. The original app stores those keys in browser `localStorage`; this is not encrypted storage. API provider charges are separate from Durjoy YT Pro credits.
3. The app uses browser Canvas/MediaRecorder and is not guaranteed to export on every mobile browser/device. Test Chrome Android and desktop Chrome with real videos.
4. Credit billing is currently an access/feature fee. Gemini/Cartesia API usage is billed separately by those providers to the user's own API account.
5. This is a deployable starter project, not a payment-gateway integration. No automatic bKash/Nagad verification is included.
