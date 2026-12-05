# Routing and restaurant research

Use this standard whenever TravelMaker creates or materially changes an itinerary or recommends places to eat. Travel times, business status, booking rules and ratings are time-sensitive and require live research.

## Validate every route leg

For each pair of consecutive stops:

1. Search the exact venues, not only their neighbourhood names. Confirm that similarly named branches are not confused.
2. Check the intended travel date and approximate departure time in a live map or transit planner.
3. Record the realistic door-to-door range: walking to the station, waiting, transfers, exit-to-venue walking and a modest buffer. Add luggage or crowd buffer when relevant.
4. For airport transfers, reserved transport, sparse rural buses, ropeways, boats, last trains or opening-time-sensitive legs, cross-check the operator's official timetable or access page.
5. If services for the future date are not published, label the result as an estimate based on the currently published timetable and schedule a recheck.

Reject or revise a route when transit consumes the experience, requires a fragile connection, arrives after last entry, or creates avoidable backtracking. Tell the user when a desired place is better omitted.

## Build meal opportunities from the route

- Identify breakfast, lunch, café and dinner windows that do not yet have a specific restaurant.
- Choose the search area from the previous stop, next stop, hotel or transfer corridor. State only the useful area in the user-facing shortlist unless detailed logistics are requested.
- Consider cuisine variety across the whole trip. Avoid repeating already scheduled restaurants, rejected restaurants, excluded ingredients or formats the traveller does not want.
- Offer roughly 3–5 strong candidates per decision point, then let the traveller choose before mutating the itinerary or external services.

## Restaurant evidence standard

A recommendation must pass all of these checks:

- **Existence and current operation:** confirm the exact branch, current address and recent operating status. Prefer the official site or official social account for hours, holidays, booking method and temporary closure.
- **Independent quality evidence:** compare at least two credible discovery / review sources when available. For Japan, useful sources include Tabelog plus Google Maps, Michelin, a respected local publication or a reservation platform with verified diner feedback. Do not treat social-media popularity as sufficient evidence.
- **Review quality, not score alone:** consider review count, recency, repeated comments about food quality, service consistency, queues and value. A high score with very few or old reviews is weak evidence.
- **Trip fit:** verify meal service hours, last order, expected queue / booking need, price range, dietary constraints and travel time from the surrounding itinerary.
- **Booking reality:** a future date appearing in a calendar does not prove booking is open. Confirm that a valid time slot can actually be selected; `×`, disabled or missing times mean unavailable / not yet open.

Present why each candidate is credible, the cuisine, approximate price, booking need and source links. If evidence conflicts or is too thin, label it uncertain or omit it. Never invent a rating, booking window, opening hour or restaurant attribute.

## Screen tourist experience vs food quality

Use this screen for food-first recommendations, and more strictly when the traveller asks to avoid tourist-oriented restaurants. It works in any destination: use Google Maps and the destination's credible local dining platform when available (Tabelog in Japan), plus the restaurant's own menu and recent ordinary-diner reviews.

1. Verify that ratings, review counts, menu and operating history refer to the **same branch**. Record when each was checked. If a platform is unavailable, say so; do not fill the gap from a stale aggregator.
2. Read a small, varied sample of recent detailed reviews, including ordinary and lower-rated visits. Separate evidence about the actual dishes, ingredients, execution, portions and value from comments about décor, staff performance, photos or novelty. Check whether criticism about food or price recurs rather than relying on one complaint. On Tabelog, treat reviews tagged as tastings, pre-opening or other non-ordinary use separately from regular customer visits.
3. Inspect the current menu and the venue's own positioning, then compare two or three nearby peers of the same cuisine and price range. Tourism-centred marketing, staging or multilingual service is **not** disqualifying by itself. Flag a possible experience-first fit only when several independent signals converge—for example, promotion and most review detail focus on spectacle while food-specific evidence is thin, or ordinary diners repeatedly question value relative to peers.
4. Use the combined evidence to label the candidate **food-first fit**, **experience-first / only if desired**, or **insufficient evidence**. Exclude the latter two from a food-first shortlist unless the traveller explicitly wants that experience; offer stronger alternatives. State the reason briefly with links, the two platforms' scores **and review counts**, and the check date. Do not accuse a business of manipulated reviews without direct evidence.

Do not subtract or compare Google and local-platform scores as if they share a scale. Google displays an average of published ratings; Tabelog uses a weighted calculation and says its sub-3.5 group includes many new and little-known restaurants. A large gap or sparse local-platform reviews triggers closer reading, not an automatic rejection; a rigid Tabelog 3.5 cutoff would discard many viable places. See [Google's score explanation](https://support.google.com/business/answer/4801187), [Google's review policy](https://support.google.com/contributionpolicy/answer/7400114), [Tabelog's scoring explanation](https://tabelog.com/help/score/) and [Tabelog's review guidance](https://tabelog.com/help/review_guide/).

## Preferred sources by claim

- Official restaurant / operator: hours, closure, menu, access and booking rules.
- Mapping / transit planner: route and door-to-door time.
- Local review platform: food quality, value, queue pattern and consistency.
- Reservation platform: currently selectable dates / times and cancellation terms.
- Editorial guide: specialist context only; verify operational facts elsewhere.
