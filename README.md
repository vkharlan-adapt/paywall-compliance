# paywall-compliance: Claude Skill

Check a paywall, an onboarding or a purchase screen against App Store and Google Play review
rules and subscription consumer law before you submit the build.

Give Claude screenshots of your screens, a design, a screen recording, a store rejection message,
or the app's own paywall code (SwiftUI, UIKit, Jetpack Compose, Flutter, React Native), and ask
whether it will pass review.

## What you get back

A report in five sections, each only when it has something in it:

- **Fix before you submit** — missing mechanisms that are facts about the screen: no Restore, no
  Terms of Use and Privacy Policy links, no way out of the paywall. These are rejected under App
  Store 3.1.1 and 3.1.2.
- **Has drawn rejections** — shapes that have been rejected before: a free-trial toggle, a
  per-week price louder than the billed amount, a Skip beside a permission prompt, a sign-up
  wall, an exit offer on close.
- **Consumer law** — what US, UK and EU regulators act on when a subscription is sold: renewal
  terms as visible as the offer, a "free" that is free, a personal plan that is personal.
- **Tell me, and I can check** — the rows a screenshot or the code could not show, with the one
  thing needed for each. A row that could not be checked is never reported as a pass.
- **What developers report lately** — recent rejections developers write about, matched to your
  screens.

Each finding comes with a fix and the guideline or law it cites.

## What it does not do

- **It does not certify a pass.** Store review is done by people and changes without notice: a
  clean check is not an approval, and a finding is not a rejection.
- **It is not legal advice.** Consumer-law findings name what regulators act on; whether a law
  applies to you is a lawyer's call.
- **It is not conversion advice.** What a store will accept, never what will convert.
- **It does not change your code on its own.** The skill is read-only; a code change happens only
  on your yes.

Four things it cannot see at all, and where you check them yourself: whether your products are
approved in App Store Connect, whether Terms and Privacy are linked in the store listing as well
as in the app, whether prices match the listing and your marketing, and whether the reviewer
reaches the paywall at all.

## Install

### Claude.ai (web, desktop)

1. Download [`paywall-compliance.zip`](https://github.com/vkharlan-adapt/paywall-compliance/raw/main/paywall-compliance.zip).
2. In Claude, go to **Customize > Skills**.
3. Click **+**, then **Create skill**, then **Upload a skill**, and select the ZIP.

Skills need **Code execution and file creation** turned on under **Settings > Capabilities**.

### Claude Code

```bash
git clone https://github.com/vkharlan-adapt/paywall-compliance.git ~/.claude/skills/paywall-compliance
```

## What's inside

- [`SKILL.md`](SKILL.md) — how the check runs and how the report is built
- [`references/screens-and-code.md`](references/screens-and-code.md) — every store rule, written
  for a screenshot and for the app's code
- [`references/consumer-law.md`](references/consumer-law.md) — what regulators act on
- [`references/app-level.md`](references/app-level.md) — rules about the app around the screens:
  the onboarding, sign-in and account deletion, AI and chat apps, crowded categories
- [`references/developer-reports.md`](references/developer-reports.md) — where developers write
  about rejections, and how to read them

More on what the stores look at: [Prepare your app for store review](https://adapty.io/docs/prepare-your-app-for-store-review).

## About Adapty

[Adapty](https://adapty.io) helps subscription apps grow revenue: build onboarding flows and
paywalls without code, A/B test them, and target them by country, user attributes or acquisition
source, all without an app release.

## License

MIT. See [`LICENSE`](LICENSE).
