# OTA Guest Care

Guest care for hosts and small hotels selling on **Airbnb, Agoda Homes, Booking.com and Expedia** (incl. Hotels.com).

## What it does
- **Guest messages** – reads every unanswered thread in full, sorts it (info request, availability/price, complaint, refund/change request) and drafts a warm, accurate reply.
- **Critical reviews** – finds reviews with no host response, drafts a public reply that thanks the guest, owns the issue, states what was actually fixed, and invites future guests to book with confidence.
- **Reviewing guests (Airbnb)** – rereads the whole conversation of each checked-out guest; clean stays get a 5-star review written for that stay, anything with a dispute, damage or refund request is held for the host.

## How it stays safe
- Drafts are shown as one batch; nothing is sent, posted or reviewed until the host approves.
- Scheduled runs only draft and report, unless the host has pre-approved a specific kind of action.
- Never refunds, discounts, cancels, changes prices or settings, and never types passwords, codes or payment details.

## First run
The skill asks for a short host profile (property names, check-in/out times, contact channels, house rules, tone, languages) and uses only those facts in replies. See `skills/ota-guest-care/references/host-profile-template.md`.

## Requirements
- Claude with a browser tool (built-in browser or Claude in Chrome), signed in to each host/partner portal you use.
- Works with any subset of the four channels.

## Data handling
- The plugin has no server of its own and stores nothing outside Claude.
- It reads guest names, booking details, messages and reviews in the host's own Airbnb, Agoda YCS, Booking.com Extranet and Expedia Partner Central accounts, through the browser the host is signed in to.
- The only data it sends anywhere is the replies, review responses and guest reviews the host approves, posted back to those same platforms.
- The host profile (property facts, contacts, rules) is kept wherever the host chooses (for example Claude memory or a file of their own).
