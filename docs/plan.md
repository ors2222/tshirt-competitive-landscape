# Project plan and GitHub issues

This board turns the current white T-shirt research into reviewable decisions. It does not copy the separate storefront project into this repository. Local source copies and private working notes belong in ignored `references/`.

## Release 1 — research board

| Issue | Work | Completion evidence |
| --- | --- | --- |
| [#1 Product facts](https://github.com/ors2222/tshirt-competitive-landscape/issues/1) | Identify the exact blank and verify fit, material, care, sizes, supplier, and measurements. | Manufacturer/source record and learner-approved product details. |
| [#2 Creative-use validation](https://github.com/ors2222/tshirt-competitive-landscape/issues/2) | Investigate paint/marker compatibility with manufacturer information and a documented sample test. | Exact garment and medium recorded; care/wash outcomes described without overstating. |
| [#3 Audience learning](https://github.com/ors2222/tshirt-competitive-landscape/issues/3) | Explore the creative-wearer hypothesis and decide whether the child/activity hypothesis remains relevant. | Actual participant notes, neutral prompts, limitations, and a decision. |
| [#4 Research board and Pages](https://github.com/ors2222/tshirt-competitive-landscape/issues/4) | Keep this VitePress board current as research changes and publish through Pages. | Successful Pages build/deploy; dated log entry; direct site review. |
| [#5 Concept review](https://github.com/ors2222/tshirt-competitive-landscape/issues/5) | Compare the Clear Basic, Creative Guide, and Point-of-View page directions using the same facts. | Review prompts, observations, interpretation, and resulting revision. |

## Current decisions and open questions

- The focus is a plain white T-shirt, with the name **Blank Theory** still a working concept.
- The primary creative wearer and secondary child/activity/gift audiences are hypotheses, not validated segments.
- The desired look is described as relaxed with a boxy silhouette, but the exact garment and dimensions are unknown.
- The learner's postmodernist-leaning hero choice is an existing project decision; wordmark and palette remain proposals pending review.
- The current comparison is dated desk research. Price snapshots are not like-for-like and the purchase flows were not completed.
- Paint/marker suitability, product fit, customer demand, and brand effects are not established.

## Review 2 — storefront and demo checkout plan

**Status:** The storefront implementation described here is merged into the [Brand Studio repository](https://github.com/ors2222/is117-brand-studio) through [PR #5](https://github.com/ors2222/is117-brand-studio/pull/5) and is live at the [Blank Theory storefront](https://ors2222.github.io/is117-brand-studio/). The work is tracked by [Review 2 issue #4](https://github.com/ors2222/is117-brand-studio/issues/4). This section is the direct Plan record for the project. Audience and product-fit assumptions remain unvalidated; classmate feedback and the learner's own keyboard and phone observations are still pending.

### Research, identity, and design

- **Shopper hypothesis:** a creative wearer looking for a way to express an individual point of view. A child/activity or gift audience is a contrasting, unvalidated hypothesis; neither is customer research.
- **Promise and archetype:** Blank Theory invites people to make the everyday white T-shirt a starting point for creativity and self-expression. The chosen character is Creator. The promise does not claim that this unverified garment is suitable for paint or other decoration.
- **Visual choice:** the learner chose the postmodernist-leaning hero because its layered panels felt distinctive and individual, while asking that styling not overshadow the shirt. The paired modernist and postmodernist explorations hold the product and copy constant. Keep the existing HTML/CSS/JavaScript architecture: it already supports the page and interactions without introducing a framework.
- **AI-drafted ethical persuasion ideas, not yet learner-approved:** a free, no-sign-up creative prompt on the Mission page (reciprocity); and an optional “Compare measurements before choosing” link to help a visitor voluntarily inspect the learner-supplied chart before deciding on a size (commitment/consistency). The link is not a purchase commitment, and selecting a required size alone is not being counted as this principle. Do not claim either approach improves sales.

### Version B color research and direction

On December 7, the learner asked for Version B to feel more colorful and to express the idea of putting thoughts and motion on stage. The Creator brand promise is a plain white T-shirt as a canvas for a personal point of view.

- [UNIQLO UT’s official magazine](https://www.uniqlo.com/us/en/contents/feature/ut-magazine/about/) frames T-shirts as messages that let wearers share interests and culture through art, music, film, and more. This supports the store’s self-expression promise.
- [Threadless artist shops](https://www.threadless.com/artists) features independent artists and describes purchases as supporting their work. Blank Theory is not an artist marketplace; the useful reference is its visible emphasis on the maker.
- [Colorful Standard’s tee collection](https://colorfulstandard.com/en-us/collections/tees) shows a simple tee offered in a wide color range, including Red Tangerine, Ultra Violet, and Kelly Green. This shows how color can give an otherwise simple garment a memorable brand presentation.

The revised Version B keeps its modernist page structure and introduces warm ivory as the canvas, deep plum for legible type and the stage backdrop, coral for bold action, teal for openness, and lime for energy. These associations are the project’s design interpretation rather than universal color meanings. The shirt remains white and visually central, and body text and primary controls keep strong dark-on-light or light-on-dark contrast. The assignment requires two comparable stores and the same purchase flow; the modernist/postmodernist labels are the project’s comparison choices, not a required style pairing.

### React documentary connection

The documentary's distinction between components and state maps to this store. The shared header/menu and footer repeat across pages and would be reusable components in a React version. The chosen size, cart contents, drawer visibility, and saved order history change as the shopper interacts; this static HTML/CSS/JavaScript version tracks those values in JavaScript and saves cart/receipt state in browser `localStorage`. The store itself does not use React. Explain this idea in your own words when presenting.

### User stories and acceptance checks

| Story | How I will tell it works |
| --- | --- |
| As a shopper, I want to find the shirt and reach Home, Mission, or FAQ from the three-line menu so I can orient myself before choosing. | Open and close the menu with keyboard controls; confirm each destination works and focus returns to the menu button after Escape. |
| As a shopper, I want to see that this is a white T-shirt, read its available product details, and compare measurements so I can make an informed size decision. | Check the product copy, all five chart rows, accessible table headings, and the clearly labeled unverified-chart note; do not treat the sample delivery range as a promise. |
| As a shopper, I want my selected sizes and quantities to remain in the demo cart after reload or reopening the browser so I do not have to rebuild it. | Add a size, reload and reopen with the same browser storage, then confirm the item and count remain until the cart is emptied. |
| As a shopper, I want to enter sample delivery details, review my quantities and fictional total, place a demo order, and find its reference and total in order history after reload so I can follow a familiar checkout journey. | Invalid ZIP input must not advance from delivery; name and address remain optional; valid sample input advances to a review step. Check that two size-M shirts total $56, Back returns to delivery without losing the ZIP, the cart empties after placing the demo order, and the same reference and total appear in browser-local order history after reload. |
| As a shopper, I want the cart icon or “View demo bag” action to open a side drawer with my product thumbnail, size, quantity, prices, and a checkout button so I can review or continue without losing my place. | Open the drawer from both triggers; check the image and line-item details, total, close button, Escape/focus return, dimmed backdrop, checkout route, and usable 375px layout. |

### Demo checkout, persistence, and privacy

The static site uses JavaScript and `localStorage` under the key `blank-theory-demo-state`. The cart drawer shows a thumbnail, grouped size/quantity, unit and line prices, and a fictional total. The state retains selected sizes and, after a fictional demo submission, a generated reference, total in cents, and sizes in browser-local order history. The journey has sample delivery details, ZIP validation, an order review step, and a demo-order action; the confirmation thanks the visitor and links to history. It does not request payment-card details. The cart remains until the visitor empties it or completes checkout; demo order history remains until the visitor clears it. The same browser profile and site origin are required, and clearing browser data removes the demo state. No backend, account, payment, real order, or shipment exists.

Name and street address are optional, temporary form fields. The ZIP is used only to validate five digits and show a fixed illustrative “5–7 business days” range; it does not call a carrier or address service. Personal fields are not written to storage or transmitted. The checkout must continue to warn visitors not to enter real personal information. The measurement table is learner-supplied and not independently verified; shipping and price are illustrative demo information.

### Accessibility, phone, and measurement plan

- **Keyboard:** test menu open/close, Escape and focus return, links, size radio controls, measurement disclosure/table scrolling, cart clearing, and checkout form/error/receipt announcements.
- **Phone:** inspect at a narrow viewport (375 CSS pixels is the automated target), verify no horizontal page overflow, reachable controls, readable chart scrolling, and a usable cart/checkout. A learner's own phone observation is still needed.
- **Privacy check:** inspect local storage after submitting sample data and observe browser requests during checkout. Only demo cart/receipt fields may persist; no real personal data or network order request should appear.
- **One useful measurement:** chart-open rate compared with product-page visits could indicate whether shoppers seek sizing help. A privacy-conscious aggregate tool such as Plausible could measure this only after reviewing its privacy settings and notice. No analytics is installed or collecting data now.

### Check status and peer feedback

The merged storefront's [main-branch GitHub Actions run #8](https://github.com/ors2222/is117-brand-studio/actions/runs/47730062105) succeeded on December 6, 2026: formatting/lint, all 7 server tests, all 24 Chromium tests, and Pages deployment. The automated checks cover keyboard menu behavior, page integrity, a narrow layout, checkout validation, totals, and browser-local order history. A Codex-performed live smoke check (not a classmate test) used a fake order: two size-M shirts totaled $56.00; an invalid ZIP was rejected; blank optional name/address fields and a sample ZIP completed the fictional checkout; after reload, reference `BT-DEMO-MXCLQVKX-DBFEBB9C` and `$56.00` appeared in order history. No real personal information was entered. The learner still needs a real classmate walkthrough, their own keyboard/phone observations, a meaningful peer-informed change, and a retest.

**Peer feedback:** Not yet received. The learner said they had not asked a real classmate to try the store before it was published; the live link is now available. Ask a classmate to explain one story and how its check would catch a bug, record what they actually do, and revise the story or check based on that feedback. Do not substitute an AI review. Review 2 is tracked by [ors2222/is117-brand-studio#4](https://github.com/ors2222/is117-brand-studio/issues/4), and the storefront change is recorded in [PR #5](https://github.com/ors2222/is117-brand-studio/pull/5).

## Revisions

Update `revisions.md` when a material page, source, or decision changes. Record what changed, why, the commit, and any limitations. Keep old research dates visible rather than silently replacing snapshots.

