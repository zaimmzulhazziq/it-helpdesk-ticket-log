# IT Helpdesk Ticket Resolution Log

## 🎯 Objective

Build a portfolio of structured IT support tickets in proper ITSM format, demonstrating L1 Service Desk skills: first-contact triage, diagnosis, resolution, root-cause identification, and clear documentation.

## 🛠️ Approach

Document real troubleshooting you've done (your own devices, family, friends) as formal tickets — same structure a Service Desk Analyst would log in a tool like ServiceNow or BMC Remedy. If you want extra depth, set up a free VM (VirtualBox + a Windows/Linux ISO) and simulate 2-3 additional common issues from scratch.

## 📋 Steps

1. **Recall or find 5-8 real troubleshooting cases** — password/account access issues, Wi-Fi/VPN connectivity, printer/driver problems, application crashes, slow performance, email/collaboration tool issues, basic hardware issues.
2. **Log each one as a ticket** using the template in `docs/TICKET_TEMPLATE.md` — one markdown file per ticket in `tickets/`.
3. For each ticket, be specific about:
   - What the user reported (in their words, not yours)
   - Your diagnosis steps *in order* — what you checked first and why
   - The actual fix
   - Root cause (not just "it worked after restart" — why did restarting fix it?)
   - What would prevent this recurring
4. **(Optional, for extra depth)** Spin up a free VM and simulate 2-3 issues you haven't personally hit before — e.g. a fresh account lockout, a broken network adapter driver, a misconfigured VPN client. Document the same way.
5. **Summarise** in this README: how many tickets, common categories, and what patterns you noticed across them (e.g. "60% of issues were resolved at diagnosis without escalation" — this maps directly to a real Service Desk KPI).

## 🎫 Ticket Index

*(List each ticket here once written, e.g. `[TCK-001] Wi-Fi drops intermittently on shared laptop`, linking to `tickets/TCK-001.md`.)*

## 📚 Lessons Learnt

*(What's the most useful troubleshooting habit you reinforced doing this? Any case where your first guess at the cause was wrong?)*
