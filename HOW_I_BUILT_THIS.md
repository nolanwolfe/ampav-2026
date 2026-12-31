# How I built this

## The problem

I ran IT for the American Pavilion at the Cannes Film Festival in 2024, 2025, and 2026. In 2024 the card readers were unreliable. In 2025 a Stripe S700 worked, but the interface was confusing for non-technical staff and too slow for a busy bar, so I recommended a custom build. For 2026 I built a point-of-sale system for the pavilion restaurant and bar.

## My role

I decided what the bar needed and directed the build: a tap-first cuisine and drink menu, two readers on one screen, student-discount and staff-void modifiers, a daily rapport page, refunds, receipts, and CSV export. During the festival I kept changing the live menu as items and prices shifted, and I added a Queer Night tab for day-of drink tickets. [CONFIRM: which of these product decisions were yours, and which came from pavilion staff?]

## What Claude Code did

Most commits list Claude Sonnet 4.6 as co-author. I used Claude Code to write and revise the Flask routes, the POS and rapport pages, the Stripe Terminal charge, cancel, and refund flow, and the Cloudflare tunnel helper scripts. I reviewed the result and asked for follow-up fixes, including a crash when a guest name was missing and Queer Night metadata that was not reaching the charge endpoint. Seven commits from 11–12 May 2026 do not carry the co-author line.

## Decisions and tradeoffs

The menu lives in `menu.json`, so prices could change without rewriting the UI. Orders sit in SQLite on the machine, which kept sales local, with one database per install. The POS polls Stripe every two seconds instead of using webhooks, which is simpler to run behind a Cloudflare tunnel. I started with HTTP basic auth on the rapport page, then removed it, and later removed it from CSV export, refunds, and receipt sending. [CONFIRM: was removing auth a deliberate on-site decision?] Cancel still talks only to the first reader ID, even if the second reader took the payment. Tunnel notes still mention `/ampav/log`, while the app serves rapport at `/rapport`.

## How it was used at the event

From my sales export for 10–22 May 2026, the system recorded 1,443 paid orders and 1,864 items. The busiest day was 17 May, with 237 orders. There were 4 refunded orders, across 5 POS devices. [CONFIRM: were those 5 devices each running this app?]

## What went wrong and what I'd do differently

Auth came off the sales pages during the event. I would not do that again on a system that can refund cards and export customer emails. I would make cancel use the reader that started the payment, keep the rapport URL consistent with the tunnel notes, and never ship a default admin password in the repo. [CONFIRM: what broke or slowed staff down during service that is not visible in this repo?]
