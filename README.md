# silver-dossier
key added
The **Mission Wallet** is a phone web app for The Silver Dossier party game: each agent enters a shared Mission Code and their own agent number, gets four secret missions, marks each one Accomplished or Cover blown, and files a scored debrief. It is one HTML file with no server, accounts or sign-up, so anyone with the link can play. It is based on the physical 'Mission Wallet' device in the background party game 'Don't Get Got' but has missions unique to the Silver Dossier game. 

---

## Files

The repository holds four files, all in the top folder.

| File	| What it is |
| ----- | ---------- |
| index.html | The whole app: pages, styles, code and the 144-mission library |
| preview.png |	The 1200 × 630 image shown when the link is shared in WhatsApp, iMessage or social apps |
| icon.png |	The icon shown when a player adds the app to their phone’s home screen |
| README.md	| This page |

## Running the game

The host reads out one Mission Code for everyone and gives each agent (player) a different number from 1 to 33.

* Agents open the link, tap Yes, and enter their agent name (the app adds “Agent”).
* On the briefing page they type the Mission Code and their own number, then tap Deal my missions.
  ** If a player wants to re-deal a mission, make them reload the app and select another number (but keep the same Mission Code). This only works if there fewer players than agent numbers.
* They swipe through four missions and mark each Accomplished or Cover blown. Easy scores 1 point, medium 2 and hard 5, out of 10.
* Once all four are marked, File final report locks the results and shows the debrief, ready to screenshot.
* For another round, agents tap Play again on the debrief. It keeps their agent name and returns them to the briefing page, and the host reads out a new Mission Code. The old code would deal the same missions again.

Each phone saves its own game, so closing the browser or refreshing doesn’t lose progress.

## Updating the mission library

The missions are one list near the top of index.html, under “MISSION LIBRARY”. Each entry has an id, difficulty, title and description.

* Never change or reuse an id: the deal sorts by id. A new mission takes the next free id, currently m148, and a removed mission’s id is retired.
* Keep at least 30 easy, 60 medium and 30 hard missions so 30 agents can play; the app works out its agent limit from the counts.
* Raise LIBRARY_VERSION by one, just above the list, so the label at the foot of the briefing page shows which version each phone has.
* Never edit the library during a game: phones on different versions deal different missions.

## Known limits

* Two agents who enter the same number get the same missions, and the app can’t detect it, so the host hands out the numbers.
* The mission list can be read in the page’s code by anyone who looks for it, as with any website.
