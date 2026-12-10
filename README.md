# gety.ai free trial: does Gety have one, what does the Free plan actually limit, and what does Pro cost? (plans, refund rules, and the real first-year price)

Gety doesn't sell a timed free trial. Its pricing page offers two things that cover the same need: a **Free plan that never expires**, and a **7-day money-back guarantee on a first Pro purchase**. The Free plan ships every feature Gety has, but file search and AI integration each carry a monthly cap, and the number behind that cap isn't printed on the pricing page.

So the practical question isn't "can I get a trial" but "will my usage fit under the free monthly cap, and if not, what am I committing to." Below: every plan with verified prices, what the cap does when you hit it, what the refund excludes, and the details that only show up in the docs.

## The short version

> Most people should start on **Free** and watch whether they bump the monthly cap. If you search files all day or let an AI assistant query your drive repeatedly, **Pro Yearly at $6/month** ($72/year) is the cheaper of the two paid subscriptions. **Lifetime at $169** only makes sense once you're sure Gety is staying on your machine for years.

👉 [Compare the Free plan against Pro on Gety's pricing page](https://gety.ai/pricing?via=li-wen)

## All Gety plans at a glance

| Plan | What's different | Price | Billing | Get it |
| --- | --- | --- | --- | --- |
| **Free** | Every search feature, plus a monthly cap on file search and AI integration | $0 | Free forever | [See what Free includes](https://gety.ai/pricing?via=li-wen) |
| **Pro Monthly** | Removes both monthly caps | $8/month | Recurring monthly | [View the monthly option](https://gety.ai/pricing?via=li-wen) |
| **Pro Yearly** | Same as monthly, 25% lower | $6/month ($72/year) | Recurring yearly | [Start Pro Yearly at $6/month](https://app.gety.ai/buy?plan=gety-pro-yearly&via=li-wen) |
| **Pro Lifetime** | Same features and future updates, paid once | $169 | One-time | [See the Lifetime option](https://gety.ai/pricing?via=li-wen) |

All prices are in US dollars. The three Pro options are one product with three payment methods: Gety's own FAQ states that Lifetime and Subscription include the same features and future updates, and the only difference is whether you pay once or on a cycle.

### What Pro adds, including the parts that aren't finished

| Pro extra | Status on the pricing page |
| --- | --- |
| Unlimited file search | Listed with no status tag |
| Unlimited AI integration | Listed with no status tag |
| Unlimited connectors | **Beta** |
| Advanced multimodal understanding (incl. image) | **Soon** |

The Beta and Soon labels matter when you're weighing $169 against $8. Two of the four Pro selling points are not fully shipped, so buy Pro for the two unlimited caps, and treat the connector and multimodal items as things that arrive later.

## What the Free plan actually gives you

The phrase "free plan" usually implies a stripped build. Gety's Free tier isn't that. It has the same eight capabilities listed under Pro's "Everything in Free, plus":

- **Full-disk indexing.** On first launch Gety indexes your entire disk, not a folder list you configure. Files in Downloads, on the Desktop, and in deep project directories are all in scope.
- **Instant results.** Results appear in milliseconds and update on every keystroke, with no Enter press. The docs suggest a few search habits that pay off: type the last few digits of an invoice or order number, wrap a phrase in double quotes for exact matching (`contract "late fee"`), or type `@` to filter by folder, file type, or date range, including pasting a folder path after `@` to search only that directory.
- **Semantic search.** If you can't recall the keyword, describe what the file was about and Gety matches on meaning.
- **Image and PDF OCR.** Text inside screenshots and scanned PDFs becomes searchable. The OCR engine runs locally and offline, and Gety doesn't charge per page for it.
- **Advanced filters and smart ranking.** The left panel and the `@` operator narrow results by file type, folder, connector, or time range.
- **100% local and private.** Indexing and search happen on your machine, and files aren't uploaded to Gety's servers.
- **Work with AI.** The Free plan includes AI integration, subject to the same monthly cap. One-click connections exist for Claude Desktop, ChatGPT Desktop, Cherry Studio, Cursor, VS Code, Claude Code, Codex, Gemini CLI, GitHub Copilot CLI, Windsurf, and LM Studio, among others that support MCP.
- **Previews.** Clicking a result opens the original in a right-hand pane, scrolled to the matching page with your terms highlighted, so a 500-page PDF doesn't need to be opened and searched again.

None of that is behind the paywall. The paywall sits on volume.

## When the Free plan stops being enough

There are three signals worth watching, and none of them require guessing at a number Gety hasn't published:

1. **You search dozens of times a day.** File search itself is capped monthly on Free, so a heavy search habit is the first thing to hit the ceiling.
2. **You let an AI assistant query Gety repeatedly.** Every AI call is a search request. An agent drafting a quarterly review might issue several searches per task, which burns through an AI integration allowance much faster than manual searching does.
3. **You lean on connectors.** Connector queries count as searches, and unlimited connectors is a Pro item anyway.

When the cap is reached, it's a hard stop rather than a feature downgrade. Gety's API documentation lists an error code, `QUOTA_EXCEEDED`, defined as "Free plan monthly limit reached," which tells you two things: the cap is enforced at the request level, and it resets monthly rather than being a one-time allowance. Gety's blog describes its Free tier as being for "light everyday use," with Pro removing the limits.

What Gety does not publish, on the pricing page or in the quick-start or API docs, is the actual number of searches and AI requests included per month. Anyone quoting a specific figure is guessing. If your usage sits near the boundary, the honest move is to start on Free, watch where you land in the first couple of weeks, and upgrade only if you cross it.

## What Pro actually costs over time

The three purchase options differ by more than a payment schedule:

- **Monthly:** $8 × 12 = $96 in the first year.
- **Yearly:** $6 × 12 = $72 in the first year, which is the 25% discount the pricing page advertises. That's **$24 saved per year** against monthly, and the discount applies for as long as you keep renewing.
- **Lifetime:** $169 once. That equals about **2.35 years of Yearly** billing, or about **1.76 years of Monthly** billing. If you expect to still be using Gety in the second half of 2029, Lifetime comes out ahead; if you're not sure you'll keep it past two years, it doesn't.

Gety's terms state that prices are set by the pricing page and can change, with changes not affecting an existing subscription until the next renewal. That's the standard arrangement, and it's a reason the yearly rate is worth locking in if you've already decided to pay.

👉 [Lock in the $6/month yearly rate for Pro](https://app.gety.ai/buy?plan=gety-pro-yearly&via=li-wen)

## The 7-day refund is the closest thing to a trial

This is where most free-trial searches should end up. Gety's policy: a 7-day money-back guarantee for new users on their first purchase. The wording is narrow, and four situations fall outside it:

1. **Renewals.** A second year or second month isn't refundable.
2. **Plan changes.** Switching from a subscription to Lifetime isn't refundable.
3. **Previous license holders.** If you had an active license before, you're not a new user.
4. **Non-first purchases.** The guarantee covers the first purchase only, not a later re-subscribe.

The practical consequence: your first Pro purchase is a one-shot trial. Don't open with Lifetime to "save money long term" if you haven't used Pro yet, because that purchase sits outside the guarantee and a later downgrade to a subscription isn't refundable either. Buy a monthly or yearly subscription first, use it hard for a week, and only then consider switching. Gety does support that switch, with a loyalty discount, but you have to email hi@gety.ai before upgrading.

One detail the policy doesn't spell out is which event starts the 7-day clock. If the timing matters to you, ask before you pay rather than after.

👉 [Buy Pro with the first-purchase guarantee attached](https://app.gety.ai/buy?plan=gety-pro-yearly&via=li-wen)

## Three devices, any mix of operating systems

A license covers up to 3 personal devices at the same time, and you can swap devices whenever you need to. The license is tied to your account rather than to an operating system, so a Windows desktop, a MacBook, and a Linux machine count as three devices and all work under one purchase. More than three requires emailing hi@gety.ai. Linux is listed alongside Windows and macOS on the pricing page, though the Linux download is marked Experimental.

## Three things to know before you commit

**First indexing can take a while, and the estimates vary by drive.** Gety's quick start says indexing takes "just a few minutes" and that you can search while it runs. The launch post is more specific about the hard cases: with hundreds of thousands of files, the first run takes hours, or even weeks if you have a lot of scans. Both statements come from Gety and they describe different drives. A typical laptop lands near the first estimate; a machine piled with scanned PDFs and screenshots lands near the second. Indexing runs in layers, so filenames become searchable immediately, document text next, and text inside images last.

**Indexing throttles itself.** Gety watches CPU load and whether the laptop is plugged in, slowing down while you work and speeding up when the machine is idle. You can also set it to skip image recognition on battery. That's the mechanism that keeps a full-disk index from making the machine unusable, and it's also why a first index can stretch over days.

**OCR is local, and local has limits.** Gety's benchmark places its engine first among local OCR engines on multilingual accuracy, and it uses roughly a fifth of the memory of other local engines. Handwriting and very blurry photos are still recognized less accurately than cloud OCR. For a contract or a tax document, run the important pages through an online OCR service as a second check.

One connector limitation is easy to miss: the Google Chrome connector searches bookmark titles, URLs, and bookmark folders. Chrome doesn't store page content, so it can't search the text of pages you visited. Notion, Linear, Feishu, and past Claude Code and Codex conversations are indexed more fully.

## FAQ

**Does the Free plan expire?**
No. Gety's FAQ says the Free plan includes every feature and never expires. Only the monthly search and AI request caps apply.

**How many AI tools can I connect on Free?**
The plan lists AI integration as included, capped monthly. The pricing page doesn't state a separate connector count for Free; unlimited connectors is a Pro item, currently in Beta.

**Can I try Pro and get my money back?**
Yes, once. New users get 7 days on their first purchase. Renewals, plan changes, and anyone who previously held an active license are excluded.

**Can I move from a subscription to Lifetime later?**
Yes, at any time, with a loyalty discount. Email hi@gety.ai before upgrading, and note that the plan change itself isn't refundable.

**Does it work on Linux?**
Yes. The license is account-bound, so Windows, macOS, and Linux all run under the 3-device limit, with the Linux build marked Experimental.

## How to choose

- **You search a few files a day and mostly work alone:** stay on Free. You get full-disk indexing, OCR, semantic search, and AI connections without paying, and the monthly cap is the only thing you're managing.
- **You search constantly or run an AI assistant against your files:** Pro Yearly at $72/year. It costs $24 less than monthly and removes both caps, which is the whole point of upgrading.
- **You've used Pro for months and know it's staying:** Lifetime at $169, bought after you've confirmed the product fits, not before.

Before you pay, check two things on the checkout page: that the plan toggle matches what you intended (the three buttons sit at the top of the pricing page and are easy to mis-click), and that you're on a first purchase if you're counting on the refund.

👉 [Check current Gety pricing and pick a plan](https://gety.ai/pricing?via=li-wen)
