# Sahbi design notes

## v4: dark premium (current)

Based on a reference the founder shared: pure black, a glossy graphite wallet card, a bento grid of rounded #1a1a1c tiles, grey secondary text, small bursts of colour.

- **Tabs:** Home, Daret, Chats, More. The profile opens from the avatar, as in the reference.
- **Home:** search bar, glossy wallet card, Spending tile with a colour bar by category, Daret tile with member dots, quick actions, a "start a daret" promo, recent activity.
- **Brand mark:** a saffron 8-point star, used on the wallet card and on payment cards in chat.
- **Type:** Outfit, with Noto Sans Arabic for Arabic.
- **Contrast:** #9b9ba1 secondary text on #1a1a1c tiles is 6.3:1; tab labels #8a8a90 on black are 5.9:1.
- v3 (Moroccan colours) is still in git history if we want to borrow from it.

---

## v3: Moroccan identity

## v3: Moroccan identity (current)

v2 followed Apple's guidelines but looked like any iOS app. v3 keeps v2's accessibility fixes and adds a point of view taken from Morocco:

- **Khatam (8-point zellige star)** is the shape for people: every avatar, the daret members, the logo mark.
- **Bab (arch doorway)** frames money: the wallet balance, the daret pot, the hanout's daily sales.
- **Souk-sign colour blocks:** each tab owns one colour. Chats = Majorelle blue #3b3bd6, Wallet = ink #15122e, Daret = mint tea #12a874, Services = Marrakech pink #ff6b8b, Me = saffron #ffb800.
- **Payment tickets:** saffron, tilted, with a "DH" star stamp; requests are dashed until paid.
- **Sticker buttons:** 2px ink outline and a hard offset shadow that presses down on tap.
- **Type:** Unbounded for titles and amounts, Rubik for text (Latin and Arabic), Lalezar for Arabic titles.
- **Contrast (checked):** white on Majorelle 7.5:1, ink on saffron 10.5:1, ink on mint 6.0:1, ink on pink 6.7:1.

---

## v2 review (Apple HIG pass)

Review of the v1 prototype using the `apple-design` skill (`.claude/skills/apple-design`), and the decisions behind v2.

## What v1 got wrong

| Severity | Finding | Guideline | Fix in v2 |
| --- | --- | --- | --- |
| Critical | Dark-mode buttons: white on #6b88ff = 3.19:1, below 4.5:1 | `accessibility.md`, `dark-mode.md` › contrast | Filled buttons use #2747c7 in both modes (7.47:1) |
| Critical | Text at 9.5–10.5 px (badges, timestamps) | `typography.md`: 11 pt minimum | Smallest text is 11 px (tab labels); body is 17 px, set in rem so it scales with system text size |
| High | One blue meant brand, buttons, my messages and tags | `color.md` › "Avoid using the same color to mean different things" | Blue = tap only; saffron = money; green = money in; red = alerts |
| High | Brand colour on every card and on the page background | `branding.md` › "Apply your app's accent color judiciously" | Brand lives in content: the money slip and the wallet card only |
| High | Sheets had no grabber and no Cancel | `sheets.md` › "Provide an alternative to the Done button" | Grabber, swipe-down to dismiss, Cancel, Escape key |
| Medium | Reset demo had no confirmation | `SKILL.md` Lens 4: destructive actions get a warning | Confirmation sheet with Cancel |
| Medium | Feedback toast covered the title bar | `feedback.md` | Status banner above the tab bar, announced to screen readers |
| Medium | English strings mixed into Darija/French/Arabic | `writing.md` | Every string localised |
| Medium | Outline tab icons, tab bar not floating | `tab-bars.md` › "Prefer filled symbols" | Filled icon on the selected tab; floating translucent tab bar |
| Medium | Arabic mirrored numbers ("DH 580,10") | `right-to-left.md` | Amounts and phone numbers isolated as left-to-right text |

## v2 tokens

| Role | Light | Dark | Contrast |
| --- | --- | --- | --- |
| Label | #000000 | #ffffff | 21:1 |
| Secondary label | #6c6c70 | #a1a1a6 | 4.69:1 on #f2f2f7 / 6.61:1 on #1c1c1e |
| Accent (tap) | #2747c7 | #7d95ff | 7.47:1 / 6.17:1 |
| Money (saffron) | #f5b301 with #241a00 text | same | 9.27:1 |
| Money in | #1b7a46 | #4cd98a | 5.36:1 / 9.4:1 |
| Alert | #d70015 | #ff6961 | 5.38:1 / 6.03:1 |

Type: system UI font for everything; a rounded face (SF Pro Rounded, Nunito fallback) only for amounts.

Signature: the saffron money slip with punched edges. It appears wherever money moves: payments in chat, open requests (dashed outline until paid), the wallet card, the receipt after paying, and the daret progress ring.

Also respected: reduced motion, reduced transparency, keyboard focus rings, and 44 pt touch targets for primary controls.
