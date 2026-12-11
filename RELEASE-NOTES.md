# Auto-Dasher release notes

## v2.42 (version code 54)
- Fixed: the watcher notification could get stuck on "Trial ended" after you had already unlocked. The notification is a snapshot, and the app only re-asked Google Play whether you own the unlock when the watcher reconnected, which can be days apart — so a change on Play's side (Play cancels test purchases on its own 14-day schedule, for one) left the old text standing long after it stopped being true. The watcher now re-checks your unlock with Google Play every hour, opening the app re-checks too, and the notification is re-posted from the fresh answer each time. Once Play says you own it, the trial ended message clears itself and the regular watching notification comes back.
- Nothing else changes: same verdicts, same rules, same delays. No new permissions in any build. The Play build still has no internet permission at all.

## v2.41 (version code 53)
- New: Instacart mode. If you also run Instacart, flip the Instacart switch in settings and batch offers in the Instacart Shopper app get judged too, by their own rules: a collapsible Instacart section appears under the switches with four sliders — minimum $/hour ($10 to $50, default $25), max distance, max items, and max units (each 1 to 1000, default 1000, so the caps are off until you tighten them). The $/mile side judges off the same going rate and floor rate you already keep in System Check — there is no separate Instacart rate to maintain.
- Most Instacart cards print no time estimate, so the $/hour is figured from the workload when the card does not print one: one minute per unit plus two and a half minutes per mile. When a card does print an "Est." time, that figure is used exactly. Distances printed in kilometres are converted to miles for judging and display.
- Instacart gets an auto-accept and nothing else automatic: a GOOD batch accepts itself in the auto-accept mode, on your usual accept delay. Everything else — a cap over your max, a $/hour or $/mile under your marks — is a CLOSE call on the amber banner with the reason spelled out, and it is never auto-declined, in any mode. Declining an Instacart batch is always your tap. Add-on offers ("Add to current batch") are accepted on their own button. Heavy pay and the photo task bonus ride the banner as chips when a card carries them.
- With the switch off, the Instacart app is ignored completely. DoorDash judging is unchanged. No new permissions in any build. The Play build still has no internet permission at all.

## v2.40 (version code 52)
- New: cash on delivery gets its own banner. If an offer card says "Collect cash", Auto-Dasher shows a purple COD banner instead of the usual verdict banner — whatever the numbers say, even on an offer the math would have taken or killed. Collecting cash is the driver's call: the COD banner never auto-accepts and never auto-declines, in any mode. It stays up for 30 seconds or until you tap it, shows exactly once per offer like the CLOSE banner, and comes down on its own if you take or pass the offer on the card itself. There is no new setting: the banner only exists when a card says "Collect cash", which only happens if you have cash on delivery turned on in the Dasher app.
- No new permissions in any build. The Play build still has no internet permission at all.

## v2.39 (version code 51)
- New: DashLink mode. DoorDash's DashLink package routes get their own rules, behind their own switch in settings (off until you turn it on). A collapsible DashLink section appears under the switches with six sliders: minimum $/hour ($10 to $100, default $25), max hours (1 to 20 in half-hour steps, default 4.5), max distance (default 75 mi), max orders and max items (default 500 each), and max stops (default 200). The $/mile side judges off the going rate and floor rate you already keep. A route over the miles, orders, items or stops cap, or under the floor rate, is a SKIP with the reason on the banner. A route under the $/hour minimum or the going $/mile rate is a CLOSE call with the miss spelled out. A route that clears everything is GOOD.
- The hours cap has a 30-minute grace: an estimate up to 30 minutes over the cap is a CLOSE with the overage on the banner, not a hard kill, because the estimate is DoorDash's guess and plenty of dashers finish these routes with time to spare. Past the grace it is a SKIP like any other cap.
- GOOD auto-accepts and SKIP auto-declines in the automatic modes, and CLOSE never auto-declines and shows once per offer, exactly as with regular offers. With the switch off, DashLink cards are ignored completely.
- No new permissions in any build. The Play build still has no internet permission at all.

## v2.38 (version code 50)
- Fixed: the second decline tap could aim at the wrong thing. Declining takes two taps — the card's Decline, then the confirm screen's "Decline offer". The hunt for that second button took the first thing on the screen that mentioned declining, which is the confirm screen's own headline ("Are you sure you want to decline this offer?"), so its taps could land on the sheet around the button instead of the button itself: the confirm screen sat there un-pressed until it timed out and the offer survived. The hunt now scores every candidate on the screen and taps the actual button; if asking the button to click itself still does not take after three tries, it taps the button's centre by coordinates instead. The System Check diary now also records the hunt as it goes — when it started, each tap and what it hit, and whether the decline completed — so if a decline ever fails again, the diary says why.
- No new permissions in any build. The Play build still has no internet permission at all.

## v2.37 (version code 49)
- Fixed: the Skip List now ignores punctuation when it matches. In 2.35 and 2.36, "Lowes" on your list did not catch an offer from "Lowe's" — the apostrophe broke the match, and the offer judged on its numbers. Now the apostrophes, hyphens and spaces do not matter: "Lowes" catches "Lowe's", "McDonalds" catches "McDonald's", "7 Eleven" catches "7-Eleven". Your list itself is unchanged; only the matching got smarter.
- No new permissions in any build. The Play build still has no internet permission at all.

## v2.36 (version code 48)
- New: Keep screen on while dashing. While the Dasher app is in front, the screen stays awake — no more timing out mid-offer or mid-delivery. Leave the Dasher app and your regular screen timeout takes over again on its own; a 30-second grace means a quick hop to another app and back does not drop it. It is a switch in settings, on by default, and it never changes your phone's timeout setting: the hold exists only while the app holds it.
- No new permissions in any build. The Play build still has no internet permission at all.

## v2.35 (version code 47)
- New: the Skip List. Add a business name in the app and every offer from that business is a SKIP, whatever it pays — and in the automatic modes it declines like any other SKIP. Matching is forgiving: "Walmart" also catches "Walmart Supercenter", in any mix of upper and lower case. The banner and the spoken verdict tell you which name on your list fired. An empty list changes nothing.
- No new permissions in any build. The Play build still has no internet permission at all.

## v2.34 (version code 46)
- The CLOSE banner now shows exactly once per offer. Tap it, let the 30 seconds run out, or take or pass the offer on the card itself: the banner is gone and it does not come back for that offer. No repeat pop-ups while a card sits on screen.
- If you press Accept or Decline on the offer card while the CLOSE banner is up, the banner dismisses itself the moment the card leaves the screen.
- No new permissions in any build. The Play build still has no internet permission at all.

## v2.33 (version code 45)
- CLOSE calls no longer decline themselves. The amber banner counts down 30 seconds and then simply goes away; tap it and it goes away now. The offer is never touched and stays on your card for you to decide. Auto-decline now applies to SKIP offers only; GOOD auto-accept is unchanged.
- The CLOSE countdown now reads as what it is, the time until the banner clears ("Clears in Ns… tap to dismiss"), and the stacked note reads "Stacked offer — your call" in every mode.
- No new permissions in any build. The Play build still has no internet permission at all.

## v2.32 (version code 44)
- Shopping offers are now judged per order, not combined. A stop that says "Shop for 2 orders (44 items, 50 units)" is weighed as two orders of 22 items and 25 units, and the item and unit caps judge the largest single order on the card. One combined list no longer fails an offer that is really two reasonable shops.
- When a dash ends, the app takes a single screenshot of DoorDash's own Dash summary card (online time, offers accepted, earnings) and saves it with your offer screenshots, if screenshots are on. Once that card disappears it can never be seen again; now you keep it.
- No new permissions in any build. The Play build still has no internet permission at all.

## v2.31 (version code 43)
- Daily History is removed. Its totals only ever covered the offers the app happened to witness, and they never reconciled with DoorDash's own dash summary, so the page argued with the real numbers. The verdicts, delays, and auto actions are unchanged.
- No new permissions in any build. The Play build still has no internet permission at all.

## v2.30 (version code 42)
- Bug fix: an auto-decline could die on DoorDash's confirmation screen. The second tap, the "Decline offer" button, sits behind its own countdown and could wake up after the app had stopped looking, and a tap that landed wrong could silently do nothing while the app believed the decline was done. The confirmation screen then timed out and DoorDash cancelled the decline, leaving the offer alive.
- Now the app keeps hunting for that button for a full 45 seconds, and after a tap it checks that the confirmation screen is actually gone before it counts the decline as done. If the screen is still up, it presses again. A decline is only recorded in Daily History once the screen has disappeared.
- No new permissions in any build. The Play build still has no internet permission at all.

## v2.29 (version code 41)
- Bug fix: a CLOSE offer's 30-second countdown could restart before it finished. The app re-checked the card every few seconds and, 20 seconds in, treated the same offer as brand new, so the banner restarted its countdown at the 10-seconds-left mark and the offer never declined itself. Now, while any auto action is counting down, the same offer is left alone until the action lands.
- No new permissions in any build. The Play build still has no internet permission at all.

## v2.28 (version code 40)
- Auto-decline pacing fix: the second tap, the "Decline offer" button on DoorDash's confirmation screen, now lands 2 to 4 seconds after the first decline tap, every time. A steadier, more human rhythm between the two presses, with no setting to fiddle with.
- Nothing else changes: same verdicts, same delays you set for the first tap, same Daily History. No new permissions in any build. The Play build still has no internet permission at all.

## v2.27 (version code 39)
- Daily History now uses YOUR mileage rate. A slider on the history page sets your cost per mile anywhere from $0.10 to $0.76, and every day on the page refigures the moment you move it: expense, actual earned, and cost saved.
- The default is still the federal rate of $0.76 a mile, and the page says which rate it used, federal or yours. Nothing is stored any differently; the rate is applied when the page figures your days, so your existing history picks it up instantly.
- No new permissions in any build. The Play build still has no internet permission at all.

## v2.26 (version code 38)
- Daily History now figures the cost of the miles, at the federal mileage rate of $0.76 a mile. Each day adds an expense line — the taken miles at that rate, and your actual earned: what the taken offers paid minus that expense. A hard day can show a negative actual earned, and it will, honestly.
- The passed side gains a total savings: the driving cost of the miles you did NOT drive by passing those offers, at the same rate. The rate used is printed right on the history page.
- Nothing else changes: the same witnessed-outcome counting, the same 20 days, the same phone-only records. No new permissions in any build — the Play build still has no internet permission at all.

## v2.25 (version code 37)
- New: Daily History. A DAILY HISTORY button on the main screen opens the last 20 days of offers Auto-Dasher handled: how many you took, what they paid and how far they ran, against how many you passed, what they would have paid ("given up") and the miles you saved by passing them. Pay is the offer's stated pay, the figure on the card when you decided.
- Only offers whose outcome the app actually saw are counted: one it accepted or declined itself, one you grabbed off the CLOSE banner, or one where it watched you accept or decline by hand. An offer that disappeared before its outcome isn't counted either way — the page says exactly that, because the numbers are only worth anything if they're honest.
- Private, like everything else in this app: the records live on your phone only. No account, no network, no export — the Play build still has no internet permission at all.

## v2.24 (version code 36)
- The free trial is now impossible to miss (Play Store build): the first time you open the app, a welcome message tells you the 14-day free trial has started and that keeping the app afterwards costs $4.99 once. Under the app name there is now a big TRIAL button counting down the days left, with "Click to purchase for life" printed under it — tap the button any time to buy. It turns red for the last 3 days.
- When the trial ends, a banner at the top of the screen says so and offers the purchase right there. Close it with the X and it simply comes back the next time you open the app, until you purchase. Once you purchase, the button and the banner disappear for good. Your settings are never touched either way.
- The same banner also appears over the DoorDash app itself when an offer comes in after the trial has ended, right where the verdict banner would normally be — so you can stop and either purchase or stop using the app. Its X closes it for that offer only; it returns on the next offer, and purchasing makes it disappear for good. While the trial is over the watcher stays paused: no verdicts, no auto-accept or auto-decline, no screenshots — the purchase banner is the only thing that shows.

## v2.23 (version code 35)
- New: your own timing for the auto actions. Under the Auto-accept switch there is now an Auto-accept delay pair — a Minimum and a Maximum in seconds, anywhere from 2 to 30 — and the same pair under Auto-decline. The app picks a random moment inside your range, so no two offers are handled alike; set both points to the same number for a fixed delay. Dragging Minimum past Maximum pushes Maximum along, so the pair can't cross. Defaults are the old timing (accept 2–4s, decline 5–15s), so nothing changes until you move them. CLOSE offers still get their flat 30 seconds.
- Removed: the Check for Updates button on the System Check page is gone from the Play Store and Safe builds — Google Play (or your download page) handles updates there, and the button did nothing. It stays in this full build, which still updates itself from this page.

## v2.22 (version code 34)
- Correction to v2.21: the separate Shop & Deliver units slider is gone. Shopping and Shop & Deliver are the same thing, so there is one pair of load caps now, side by side: Max items and Max units.
- New: Max items slider, directly above Max units. An item is a product; units are how many of it the order carries ("Shop for 2 items (13 units)"). A card that states more items than your max is a SKIP, same as the other caps. It starts at 200, which is effectively no cap, so nothing changes until you set it.
- The Max total time slider from v2.21 stays exactly as it was.

## v2.21 (version code 33)
- Screenshot fixes (from a tester's night of dashing): offer screenshots now fire only for a confirmed offer card, so browsing DoorDash (earnings, ratings) no longer triggers stray shots — and a real offer's screenshot can no longer be eaten by an earlier one. Back-to-back offers each get their own capture, and a capture that fails once retries instead of giving up.
- New: Max total time slider. Cap an offer's stated total minutes; over the cap is a SKIP, same as the other caps. Off until you set it.
- New: Max units (Shop & Deliver) slider. A units cap of its own for Shop & Deliver offers, independent of the general shopping units cap. Off until you set it.
- The Max units (shopping) slider now runs 1–200 (it used to stop at 20).

## v2.19 (version code 30)
- New in the System Check menu: going-rate and floor-rate sliders. The $1.50 going rate and the $1.00 floor are yours to set now, and the menu warns you if the floor ever crosses the going rate (the CLOSE band disappears when it does). The main screen is unchanged.
- Spanish: pick English or Español in the System Check menu. The whole app, the banners (BUENA / CERCA / PASAR), the spoken verdicts, and the watcher switch together, and the watcher reads Spanish offer cards too, US and metric formats alike.
- Kilometres: a miles/kilometres switch in the same menu. Distances, caps, and rates convert together, so your verdicts come out exactly the same in km.

## v2.16 (version code 27)
- Updates now come from this GitHub repository instead of Google Drive. Same app, same rules, same verdicts; the download address is the only thing that changed. Drive links could stall or make you download twice; these are permanent links that just serve the file.
- If you are updating from v2.14 or earlier, this one update still arrives the old way (through Drive or the file you already use). Every update after this one comes from here.

## v2.14 (version code 25)
- GOOD now requires the going rate: at least $1.50 per mile. $1.00 to $1.50 per mile is CLOSE, under $1.00 is SKIP.
- CLOSE offers get a flat 30 seconds, then they decline themselves. Tap the banner to grab one instead.
- Stacked offers (2 or more stores AND 2 or more dropoffs) are always CLOSE, never auto-accepted. Two stores with one dropoff is one customer with two orders and is judged on the numbers.
- Auto-decline taps both of DoorDash's Decline buttons, the one on the card and the one on the confirm screen.
- One screenshot per offer, taken the moment the offer lands.
