# AI product manager for data, energy and cloud platforms

I'm Taresa. I take products from customer discovery to rollout, and I publish the code for what I build with Claude Code.

## Projects

**[Save the Noms](https://save-the-noms.vercel.app)**: a food rescue coordination app that takes surplus food from donor to dispatcher, driver and food provider.

- Three AI features: reading donation messages, suggesting destinations and drafting messages. A person checks what each one produces before it's used.
- Volunteer sign-up, shifts, attendance and hours.
- Phone alerts through [OneSignal](https://onesignal.com) when a provider is asked to take a load, plus "help needed" alerts so drivers can offer to take one.
- Delivery reports and metrics you can export.
- Evals that drove the model choice: I kept the stronger model as the default although the cheaper one costs about 40 times less, because it still miscounted combined quantities.

It's a portfolio demo with invented data, not affiliated with any organization shown. [View the code](https://github.com/Taresa/save-the-noms).

**[Trailhead Club](https://mountaineers.vercel.app)**: a trips, sign-ups and membership app for an invented outdoor club.

- Members filter events or describe an outing in their own words, join waitlists and bring a guest who signs their own waiver.
- Trip leaders run rosters, group leaders approve events and officers review membership applications.
- Calendar views, activity groups, chat, picture sharing and notifications.
- Three AI features: plain-language search, help answers that cite their articles and a reader for partner event pages. AI assists and suggests; people decide.
- Model choice: I directed a test of a much cheaper model, five runs per input against an answer key. A full pass cost about 1 cent, against 37 cents. I chose it for search and partner imports: search passed 37 of 40 runs, and imports matched 114 of 115 dates and times.

It's a portfolio demo with invented people and events. I'm now working with a local nonprofit on its website as a separate project. [View the code](https://github.com/Taresa/mountaineers).

## How I work

I explain the trade-offs and the reason for each decision to the teams building the product.

[taresa.github.io](https://taresa.github.io) · [LinkedIn](https://www.linkedin.com/in/taresa)
