# Sahbi: clickable prototype

"Sahbi" is a working name. This is a demo of a Moroccan super-app: a wallet with chat built in.

Open `index.html` in any browser. It runs on its own with sample data and moves no real money.

## What works in the demo

- **Chats**: 1:1 and group chats, voice-note bubbles, and auto-replies in Darija
- **Money in chat**: the "DH" button sends money inside a conversation; pay requests have a pay button
- **Wallet**: balance computed from a transaction ledger, plus send, request, QR scan and top-up (card, bank transfer, Wafacash/Barid cash)
- **Daret (savings circle)**: pay your share, remind late members, release the pot, and move to the next round
- **Services**: Inwi, Orange and Maroc Telecom recharge; Lydec, Maroc Telecom and ONEE bills; Taxi, ONCF and diaspora transfers marked "Phase 2"
- **Hanout mode**: day's sales, shop QR code, and a digital karn (credit notebook) with reminders
- **KYC tiers** with per-transaction limits of 1,000, 5,000 and 20,000 DH, enforced on every payment
- **Three languages**: Darija, French and Arabic, with right-to-left layout for Arabic

State is saved in the browser's localStorage. Use "Reset demo" on the Me tab to start over.

## Next build steps (from prototype to real MVP)

1. Move to Flutter (Android first) and keep these screens as the design reference
2. Backend: a double-entry ledger service (Go or Kotlin) with PostgreSQL, and chat over WebSocket
3. Auth: phone number + SMS OTP, then a CIN check through a KYC vendor
4. Payments: integrate the partner bank's or payment institution's API (sandbox first)
5. Run a pilot with about 20 hanouts and one real daret group

See the case study doc for the market, regulation and budget analysis.
