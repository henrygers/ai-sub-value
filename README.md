# AI Subscription Value Calculator

A small browser-only calculator for exploring the value you might get from an AI subscription. Open it on your computer or phone and change the sample assumptions.

## Try it

1. [Download the ready-to-use ZIP (v0.1.0)](https://github.com/henrygers/ai-sub-value/releases/download/v0.1.0/ai-sub-value-v0.1.0.zip).
2. Extract the ZIP and open `index.html` in a browser with JavaScript enabled.
3. Change the assumptions and try the three editable prompt templates on a task you actually do.

No signup, API key, user account or model connection is required. The calculator runs locally without sending the values you enter to a server.

## Can 30 seconds of editing tip the balance?

Imagine a $20 monthly subscription. Twice a week, a draft saves you five minutes before corrections. You value an hour of your time at $40. Leave unused capacity at 40% and change only the rework field between runs.

| Rework | Time spent fixing each draft | Estimated net monthly value |
| --- | --- | --- |
| 30% | 1 minute 30 seconds | $0.21 |
| 40% | 2 minutes | −$2.68 |

That extra half-minute per task takes the estimate below break-even. At $40 an hour you need to save 30 minutes **after corrections** each month to cover $20. The table values time saved. It makes no prediction about cash earnings.

**Try it on one recurring task.** Time the work by hand, then time a comparable task with AI, including prompts, checks and edits. Compare results at the same quality. If you enter minutes already saved after corrections, set rework to zero so you count those edits only once. Record slower runs separately because this calculator accepts only nonnegative minutes.

## Reading the results

Enter your monthly subscription cost in USD, the number of useful tasks you expect in a week, the average time saved, the estimated share of time spent fixing or repeating work, the share of unused capacity, and an hourly value for your time.

The calculator uses 4.33 weeks per month for its scenario estimates. It estimates hours and time value after rework, subtracts your subscription cost, and shows a cost per task when there are tasks to count. The A–F grade is a heuristic based on the estimated value-to-cost ratio and rework assumptions. If the denominator is zero, a ratio may be unavailable. The amount calculated from unused capacity is illustrative, since it is derived from your assumption rather than a measurement of unused subscription money.

Use the three editable prompt templates below the calculator. They provide a starting brief, an independent review and a handover note. Try one on a recurring task that matters to you, then compare the actual time and rework. Some browser configurations block copying directly from local files; the templates can also be selected and copied manually.

## Limits

This is a scenario calculator. It does not inspect usage, quotas, prices, charges or model quality, and it does not measure savings or promise a grade or return on investment. No account information is required. All sample values are invented assumptions.

Tested in Chromium with desktop and narrow phone viewports, including zero values, fractions and invalid input. Other browsers, devices, accessibility combinations and real-world effects have not yet been independently verified. No JavaScript means no calculation.

## Credit

Created for Henry Gers with AI-assisted implementation and review by Hannibal and Pepe. The original calculation and prompt concepts were developed in Henry's own AI infrastructure work. This browser companion carries an MIT licence.
