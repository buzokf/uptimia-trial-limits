# Uptimia Free Trial: How Long Does It Last, Do You Need a Card, and What's Left After Day 30? (Trial Limits vs. Free Plan, Plus Full Pricing)

Uptimia's free trial runs 30 days, asks for no credit card, and treats your account as the highest plan the company sells for the entire period. Day 31 produces no charge. The account drops to the Free plan automatically, and the first uptime monitor and first API monitor you built keep checking.

If you are here because you want to know whether the trial is a stripped demo and whether it will quietly bill you, the answers are no and no. What the trial actually hands you is a specific ladder of limits, and what survives the expiry is a specific set of rules. Both are written down in Uptimia's help center. Most pages competing for this query skip them. Here are the numbers, the day-31 mechanics, and the four places new accounts get stuck before they ever see a check result.

> **Most people should just take the trial.** It costs nothing, takes no card, and gives you the top plan's features for 30 days, which is enough to test 30-second checks, browser transactions and escalation ladders on your own site. If you only need basic uptime, SSL and domain checks on a handful of sites, Basic at $9/mo covers it and a one-minute interval will not hurt you. Teams that want 30-second intervals, more than one seat or escalation policies start at Professional, $39/mo.
>
> 👉 [Start the 30-day trial — no card required](https://uptimia.com/signup?via=li-dcdd2a)

## All four plans side by side

Prices below are written exactly as the pricing page displays them, as `$9`, `$39` and `$199` per month. The page carries a "PAY YEARLY (Best price)" / "PAY MONTHLY" toggle, and annual billing is described as saving up to 13%. No card details are needed for any of them until you place a paid order.

| Plan | Price (as displayed) | Uptime checks & fastest interval | History / seats | Best for | Start |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | 1 uptime + 1 API monitor, 5 min fastest | 7 days / 1 | One small site plus one endpoint, basic availability only | [Compare Free limits](https://uptimia.com/pricing?via=li-dcdd2a) |
| Basic | $9/mo | 10 uptime checks, 1 min interval | 90 days / 1 | A small site or a handful of URLs; single operator | [Try Basic free for 30 days](https://uptimia.com/signup?via=li-dcdd2a) |
| Professional | $39/mo | 100 uptime checks, 30 sec interval | 12 months / 10 | Teams that need fast checks, escalation and branded alerts | [Try Professional free for 30 days](https://uptimia.com/signup?via=li-dcdd2a) |
| Enterprise | $199/mo | 1,000 uptime checks, 30 sec interval | 24 months / 100 | Large estates, many domains, many responders | [Try Enterprise free for 30 days](https://uptimia.com/signup?via=li-dcdd2a) |

Two things worth knowing before the table above gets read as a feature ladder. Every plan, including Basic and Enterprise, is checked from the same 171+ probe locations, and every failure is re-tested from other regions before anyone is paged. The plan changes how many monitors you run and how often they run, never where the probes sit. Alert channels work the same way: Slack, SMS, email and PagerDuty reach you identically on the trial, on Basic and on Enterprise.

The real ladder is in the quota families. Basic gives you 1 advanced check total, shared between page-speed and browser transactions, plus 1 API check, 1 server, 1 Security URL, 1 status page and a single user. Professional moves those to 10 advanced checks, 30-second intervals, escalation policies, full branding on reports and alert emails, 10 status pages and 10 users. Enterprise multiplies the counts again but keeps the same per-monitor 30-second floor, because 30 seconds is as fast as Uptimia sells.

## What the 30-day trial actually includes

The trial is not a cut-down edition. Wherever a feature is gated by plan, the trial counts as the top plan, so escalation policies, incident grouping, alert acknowledgment, branded scheduled reports, branded alert emails, owner-only Security checks on verified domains and availability impact overrides on incidents are all switched on. Check frequency gets the same treatment: the trial runs at the 30-second tier.

The quantities are the part most people get wrong. The trial does not pool everything into one allowance of 500. Each monitor family has its own ceiling, and the 500 applies only to uptime monitors. Every other family gets 50.

| Pool | Trial | Free |
| --- | --- | --- |
| Uptime monitors | 500 | 1 |
| Advanced checks (Speed and Transaction share one pool) | 50 | 0 |
| API monitors | 50 | 1 |
| SSL monitors | 50 | 0 |
| Domain monitors | 50 | 0 |
| DNS zones | 50 | 0 |
| Blacklist monitors | 50 | 0 |
| Security monitors | 50 | 0 |
| Heartbeat monitors | 50 | 0 |
| Server monitors | 50 | 0 |
| Real User websites | 50 | 0 |
| RUM pageviews per month | 500,000 | 0 |
| Team seats | 50 | 1 |
| Status pages | 10 | 1 |
| SMS credits | 20, granted once at signup | 0 |
| Readable monitoring history | 30 days | 7 days |
| Fastest uptime check | 30 seconds | 5 minutes |

The SMS line deserves a note. Those 20 credits are a one-time grant at signup. The monthly refill only starts on a paid plan, so if you burn through 20 text messages during the trial you are done with SMS until you subscribe.

To watch consumption, click the bar-chart Usage button in the top bar and open Plan Usage. It carries a "Trial expires in N days" banner and bars for seven pools only: Uptime Monitors, SSL Monitors, Domain Monitors, Security Monitors, Real User Monitors, SMS Credits and Users. The avatar menu shows the same countdown as "Trial · N days left". For the rest, you have to read the Plan Limits and Quotas documentation.

One more trial rule that rarely gets mentioned: if day 30 lands on a weekend, or on 24–26 December or 1 January, the trial rolls to the next working day. The longest possible trial is 35 days. The countdown inside your account carries the exact date, so trust that over any article, including this one.

## What happens to your account on day 31

The system sweeps for expired trials every 10 minutes. When yours is found, four things happen at once. The account moves to the Free plan and the SMS credit balance is set to 0. Every monitor above the Free limit for its family is suspended. The account owner gets an email. Any uptime monitor checking faster than 5 minutes is rewritten to 5 minutes, and any Speed monitor faster than 10 minutes is rewritten to 10 minutes.

Which monitors survive? Uptimia keeps the oldest monitors in each family and suspends the rest. On Free you get one uptime monitor and one API monitor, so your first uptime monitor and your first API monitor keep running and everything else stops. A team monitoring eight sites will feel that on the same day.

Suspended is not deleted. A suspended monitor keeps its configuration, its alert recipients, its probe locations and its history. Uptimia flags it Suspended and pulls it out of the check queue, and the dashboard shows Suspended rather than Paused so you can tell a plan-driven stop from one you triggered yourself.

The frequency rewrite is the detail that catches people out. It is permanent. The stored interval is changed, so upgrading later lifts the floor but does not restore the value you had before. If you had a monitor on 30 seconds during the trial and let it expire, upgrading to Professional gives you the ability to set 30 seconds again, but you have to reopen each monitor and set it yourself. Nothing restores it for you.

Readable history drops from 30 days to 7. The older rows stay in storage and simply stop being served. Upgrade and the window widens immediately, older days included.

The expiry email has a subject line you can recognise: if any monitors were stopped, it reads "ACTION REQUIRED | Uptimia.com trial ended - subscribe to continue monitoring your websites" and lists every stopped monitor grouped by family. If nothing was over the Free limit, the subject is "ACTION REQUIRED | Uptimia.com trial ended - subscribe to use Uptimia without restrictions". The same stopped-monitors email exists for failed payments, cancellations and downgrades with different subjects, so check that yours actually mentions the trial.

## Do the things you built during the trial survive?

It depends on how the feature is gated, and the two categories behave differently.

Escalation policies, incident grouping, alert acknowledgment, branding themes and availability impact overrides are gated at creation, not at run time. Anything you built during the trial keeps working on Free. An escalation policy attached to a monitor keeps firing its ladder and stays editable. A branding theme keeps rendering on the reports and alert emails already using it. An availability impact override set on an incident keeps applying to your downtime figures. What stops is creating new ones: the editor refuses with "Escalation policies are available on the Professional plan and above."

Owner-only Security checks are gated the other way, checked against your plan on every scan. The moment the trial ends they stop, and they only come back on Professional or above. If domain verification and owner-only security scanning was the reason you were trialling, that is the one feature that goes dark immediately.

## Does it need a card, will it auto-renew, can you get money back?

No card is taken at signup, and a free trial does not automatically convert into a paid subscription. If you never place a paid order, the account reverts to the Free plan and no contract for a paid plan comes into being. There is nothing to charge and no action required from you. Uptimia also sends a reminder email a few days before the trial ends.

If you do pay later, the refund position is narrow but real. Consumers resident in the EEA have a 14-day statutory right of withdrawal, and Uptimia explicitly does not ask for the waiver consent at checkout that would cut that right short. The 14-day window therefore applies in full even if you have already used the service, and the company refunds all payments made regardless of how much you consumed. Cards, SEPA direct debit and PayPal all go back to the original instrument, with card refunds initiated within 5 working days of approval plus another 5–10 working days for the issuer to post it. The primary billing currency is the euro, so non-EU customers who check out in USD get refunded in USD.

What does not exist is a 30-day money-back guarantee. Uptimia states plainly that there is no satisfaction guarantee or goodwill refund, and that the 14-day statutory window is the refund window, full stop. Business customers acting in the course of trade have no statutory withdrawal right at all. Ordinary cancellation takes effect at the end of the paid period and does not refund the unused remainder. Cancellation runs through a public form at the company's cancel-contract page, which issues a receipt ID and a confirmation email.

The practical read for a trial user: none of this matters until you pay, because the trial takes no money. It matters on the day you decide to subscribe, and it means you have two weeks to change your mind with a full refund rather than a month.

👉 [Check the current plan prices and start the trial](https://uptimia.com/pricing?via=li-dcdd2a)

## Four places new accounts get stuck

Signup accepts Google or GitHub, or a name, email and password. The password needs at least 8 characters, with an upper bound of 1,000. The form uses an Altcha proof-of-work widget rather than an image puzzle, which means a script blocker or a corporate proxy can stop it loading and the form rejects with "Verification is still loading. Please wait a moment and try again." Allow uptimia.com scripts and reload.

Verify your email before you build anything. While the address is unverified, saving an Uptime, Speed, SSL, Domain, Security or Real User monitor is rejected with "Please verify your email address", every queued incident notification is skipped on all channels, scheduled reports skip the account, and payments are refused. The verification email can be resent three times an hour.

The setup screen appears exactly once, and only for trial accounts that have not yet created an uptime monitor. It takes up to five websites and shows five toggle pills: Uptime (locked on, tooltip "Always included"), Speed, SSL, Domain and Security, all on by default. Each URL times each selected pill produces one monitor. Paid and Free accounts never see this screen again, so the five-site limit applies only to that first pass. The remaining monitor types — Transaction, API, Real User, DNS, Heartbeat, Server and Blacklist — have to be created by hand from their own editors, which is where a first-time user wonders why only five of the twelve families exist.

Fresh monitors show 100% up with a response time of "Checking…" until the first probe lands, and the list refreshes every 10 seconds while anything is still unchecked. That is normal, not a broken dashboard.

## Which plan to pick

Free is for one site and one API endpoint, checked every 5 minutes with 7 days of history, and it excludes transaction, page-speed and real-user monitoring entirely. Take it if that is genuinely all you need, and skip the trial.

Basic at $9/mo is the right call for a single operator running a small site or a short list of URLs. Ten uptime checks, one-minute intervals, 90 days of history, one seat. What you give up is escalation policies, branding and any second user, so a team of two cannot work on it.

Professional at $39/mo is where the 30-second interval starts, and it is the first plan with escalation policies, full branding, 10 seats and 10 status pages. If your reason for trialling was fast detection or an on-call rotation, this is the floor.

Enterprise at $199/mo is for a thousand monitors, a hundred users and 24 months of history. Most readers will never need it, and there is a custom option above it if the numbers still do not fit.

Two things to confirm before you place an order. First, whether you need 30-second checks at all, because Basic caps at one minute and that difference sets the price jump from $9 to $39. Second, who owns the account: only the Owner and Accounting/Billing seats can reach Plans & Billing. Admins, Editors and Read-only members have no route to billing and need the owner to complete the purchase.

When you upgrade, suspended monitors come back oldest first up to the new plan's limit for each family, and monitors you paused yourself stay paused. Then reopen anything the expiry slowed down and set the interval you actually want, because that rewrite does not undo itself.

👉 [Start with 30 days free, no card, full platform](https://uptimia.com/signup?via=li-dcdd2a)
