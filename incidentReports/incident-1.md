# Incident: 2026-12-02 18-16-36

## Summary

From 18:16 to 19:14 UTC (11:16 AM to 12:14 PM Mountain) on December 2, 2026, every pizza order on JWT Pizza failed with a 500 error. The JWT Pizza Factory, the outside service we call to make each pizza, started rejecting every order.

A Grafana alert paged me 91 seconds after the first failed order. I found the factory's `reportUrl` in the logs, opened it in my browser, and that ended the chaos. Orders started working again at 19:14 UTC.

The link was https://pizza-factory.cs329.click/api/support/64cdb9e31b624ee6b0da33f34794a4bd/report/e6m7wt7k

I'd call this high severity, since ordering is the main thing JWT Pizza does and it was down for almost an hour. The only traffic at the time was a synthetic check placing one order per minute, so no real customers were affected.

## Detection

The **Factory Chaos Detected** alert fired at 18:17:30 UTC, and Grafana OnCall paged me at 18:18:07 by email and phone notification. That alert is a Loki rule that looks for factory responses with a `reportUrl` in the last 5 minutes.

Two other alerts didn't fire:

- **Order Check Failing** stayed Normal. It was watching `probe_success`, but in a k6 scripted check a failed `check()` doesn't fail the whole run, so `probe_success` stayed at 1 even though the order was failing every minute. I fixed this after the incident.
- **Server Error Spike** (more than 5 errors per minute) didn't fire, which makes sense. With one order a minute there was only about 1 error per minute. This was fine.

Running the synthetic check more often, or from a second location, would cut detection time down even more.

## Impact

All 58 orders placed during that time failed with `500 Failed to fulfill order at factory`. This happened over 58 minutes, or one per minute. These all came from the synthetic check. Logging in, viewing the menu, and everything else still worked, and there were no support tickets.

## Timeline

All times UTC.

- _Dec 1, evening_ - Chaos requested from the Pizza Factory vendor portal.
- _Dec 2, 03:42_ - Synthetic check `jwt-pizza-order` starts placing one order per minute.
- _18:15:35_ - Last successful order.
- _18:16:36_ - **First failed order**. Factory responds `500 {"message":"chaos monkey","reportUrl":"..."}`.
- _18:17:30_ - Factory Chaos Detected alert fires.
- _18:18:07_ - OnCall page sent (email at 18:18:08, push at 18:18:13).
- _18:54:18_ - I acknowledge the page.
- _~19:11_ - Found the `reportUrl` in the Factory Service Logs.
- _19:13:35_ - Last failed order. I open the `reportUrl` right after.
- _19:14:35_ - **First successful order**.
- _19:17:06_ - Alert group resolved.
- _19:25_ - Fixed the Order Check Failing alert rule.

## Response

I got the page at 18:18 UTC and acknowledged it at 18:54, 36 minutes later. This was delayed because I was in a work meeting at the time and did not look at my phone immediately. The do not disturb feature prevented the sound, which I thought was disabled but actually wasn't. This is something I could improve for next time.

After acknowledging, I opened the Factory Service Logs panel on the Pizza Dashboard. Every recent factory response was a 500 with `"message":"chaos monkey"` and a `reportUrl`. No code change or deploy was needed. I opened the `reportUrl`, watched the next synthetic order succeed, and then resolved the alert.

## Root cause

The Pizza Factory returned a 500 for every order because of an injected chaos test. This was known and planned. JWT Pizza calls the factory directly for each order with no retry or fallback, so when the factory fails, the order fails.

## Resolution

Opening the `reportUrl` from the factory's error response told the factory to stop the chaos. Order #2030 at 19:14:35 UTC went through and the factory logs looked normal again.

Most of the downtime was the 36 minutes before I acknowledged the page. Finding and fixing the problem took about 20 minutes after that. Items 2 and 3 below would cut that down a lot.

## Prevention

This is the first incident caused by the Pizza Factory. The same thing would happen any time the factory is down or slow, not only during chaos testing.

I updated the **Order Check Failing** alert so it catches this next time. It now looks at `probe_check_success_rate` (the result of each individual check, like `order 200`) instead of only `probe_success`:

```
min(min_over_time(probe_check_success_rate{job="jwt-pizza-order"}[3m])) * min(min_over_time(probe_success{job="jwt-pizza-order"}[3m])) < 1
```

I replayed the incident data against the new rule, and it would have fired on the first failed order.

## Action items

1. **Done:** Fix the Order Check Failing alert.
2. Make the OnCall escalation chain re-page every 5 minutes until someone acknowledges. If there were more engineers on call, we could have escalated to someone else.
3. Put the latest `reportUrl` in the alert notification so I can fix it right from my phone.
4. Add a retry with backoff around the factory call in `createOrder`.
5. Turn off the `jwt-pizza-order` synthetic check after chaos testing to save on usage.
6. Fix my do not disturb notifications on my phone.
