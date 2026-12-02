# ELMO Hoops — Website Maintenance Guide

**El Modena High School Boys Basketball**  
**Website:** [www.elmohoops.org](https://www.elmohoops.org)  
**GitHub organization:** [elmohoops](https://github.com/elmohoops)

## 1. Purpose

This guide provides operational instructions for maintaining the ELMO Hoops website and transitioning responsibilities to future website managers. Most routine updates require only Google Sheets, Google Calendar, or Wix. Changes to application logic are not normally required.

## 2. Website overview

| Component | Platform | Purpose |
| --- | --- | --- |
| Main website | Wix | Navigation, homepage, registration links and program information |
| Team rosters | Google Sheets / GitHub Pages | Players and coaching staff |
| Schedule | Google Calendar / GitHub Pages | Games, tournaments and team events |
| Booster Board | Google Sheets / GitHub Pages | Board members, positions and contact information |
| Sponsors | Google Sheets / GitHub Pages | Sponsor records, visibility, levels and carousel settings; logo assets in GitHub |
| Schedule API | Google Cloud | Google Calendar API access |

The GitHub Pages applications are embedded in Wix. Changes to their underlying data generally do not require republishing Wix. Changes to Wix content, navigation or embed URLs do require publishing Wix.

### Application references

| Application | Repository | Production application |
| --- | --- | --- |
| Rosters | [rosters](https://github.com/elmohoops/rosters) | [Rosters](https://elmohoops.github.io/rosters/) |
| Schedule | [schedule](https://github.com/elmohoops/schedule) | [Schedule](https://elmohoops.github.io/schedule/) |
| Booster Board | [boosters](https://github.com/elmohoops/boosters) | [Board](https://elmohoops.github.io/boosters/) |
| Sponsors | [sponsors](https://github.com/elmohoops/sponsors) | [Sponsors](https://elmohoops.github.io/sponsors/) |

For implementation details, consult each repository's README. The [Schedule DEV application](https://elmohoops.github.io/schedule/dev/) is used to test schedule code and configuration changes before production.

## 3. Annual season rollover

Complete these tasks before the new basketball season begins:

- [ ] Confirm the active teams with the coaching staff.
- [ ] Update the season in the Wix homepage welcome message.
- [ ] Add new-season player and coaching staff records to the roster spreadsheet.
- [ ] Set `CurrentSeason` in the roster spreadsheet to the new season.
- [ ] Add new-season Booster Board records and update its `CurrentSeason` setting.
- [ ] Review the active team calendars and enter the new game schedule.
- [ ] Update Wix team navigation and homepage roster links if the team structure changes.
- [ ] Review coaching information, registration links, athletic clearance information and contact details in Wix.
- [ ] Prepare new-season sponsor records, upload new logo assets as needed, and update the Sponsors `CurrentSeason` setting. Verify active tiers, links and carousel settings.
- [ ] Verify the desktop and mobile website and publish any Wix changes.

Use the season format `YYYY-YYYY` (for example, `2026-2027`). Retain historical spreadsheet records rather than overwriting prior seasons. If the spreadsheet uses season dropdowns, add the new season to their source lists as needed.

Prepare and review new-season records before changing `CurrentSeason`, because changing that value can immediately affect the live application.

## 4. Managing active teams

### Standard team structure

| Team | Three-team season | Four-team season | Roster identifier |
| --- | --- | --- | --- |
| Varsity | Active | Active | `Varsity` |
| Junior Varsity (JV) | Active | Active | `Junior Varsity` |
| Freshmen | Active | Active | `Freshman` |
| Frosh/Soph | Inactive | Active | `Frosh/Soph` |

Frosh/Soph is the optional fourth team. Confirm the actual team structure each season rather than assuming it remains unchanged.

**Preserve inactive team pages, calendars and configuration entries.** Hide or disable them instead of deleting them. The public Wix menu uses Freshmen, while the roster application and schedule configuration use Freshman. Keep the existing internal identifiers intact.

### Step 1 — Update roster data

In the roster Google Sheet, add or update current-season records in both `Rosters` and `Coaches`. Use the exact team identifiers in the table above. Verify the affected roster directly using its application URL before publishing Wix changes.

| Team | Roster URL |
| --- | --- |
| Varsity | [Open](https://elmohoops.github.io/rosters/?team=Varsity) |
| JV | [Open](https://elmohoops.github.io/rosters/?team=Junior%20Varsity) |
| Freshmen | [Open](https://elmohoops.github.io/rosters/?team=Freshman) |
| Frosh/Soph | [Open](https://elmohoops.github.io/rosters/?team=Frosh%2FSoph) |

### Step 2 — Update Wix navigation

1. Open Wix Editor and select **Site Pages and Menu**.
2. Expand **Teams**.
3. Show the active team pages and hide inactive team pages from the menu.
4. Open each affected team page and verify its embedded website address matches the roster URL above.
5. Update the homepage **Team Rosters** card, including both the visible team names and their hyperlinks.
6. Save and preview the changes. Do not publish until the schedule and roster checks are complete.

Hiding a page from the menu does not make it private or necessarily prevent access through its direct URL. Do not place confidential information on hidden pages.

### Step 3 — Prepare Google Calendar data

Enter games in the calendar belonging to the correct team. If correcting a team assignment during a season, copy a few representative events to the correct calendar for testing, then copy the remaining affected events after the DEV test succeeds. Avoid copying the test events twice.

Check dates, times, opponents, locations, descriptions and all-day settings. Preserve the original events until the replacement schedule has been verified. Do not delete the calendar itself.

### Step 4 — Update and test Schedule DEV

Open `dev/js/config.js` in the [schedule repository](https://github.com/elmohoops/schedule). Set the `enabled` property for each team calendar according to the desired season structure:

| Calendar | Three teams | Four teams |
| --- | --- | --- |
| Varsity | `true` | `true` |
| JV | `true` | `true` |
| Freshman | `true` | `true` |
| Frosh/Soph | `false` | `true` |
| Team Events | `true` | `true` |

Do not change calendar IDs, API credentials, team colors or unrelated configuration settings for a routine team conversion.

Commit the change to `main`, wait for GitHub Pages to deploy, and open the [DEV schedule](https://elmohoops.github.io/schedule/dev/). Verify active team subscription buttons, game cards, team labels, team events and pagination. Check the complete schedule after transferring any remaining events.

DEV and PROD use shared calendar data; editing an already-active calendar can affect production immediately. DEV isolates application configuration and code, not necessarily the underlying data.

### Step 5 — Promote to production

Apply the same verified `enabled` changes to `js/config.js` in the schedule repository. Commit to `main` and wait for deployment. Verify the [production schedule](https://elmohoops.github.io/schedule/) and the Wix Calendar page.

If production fails, restore the previous configuration and verify the prior calendar data is still available before retrying.

### Step 6 — Publish and clean up

- [ ] Verify Wix desktop and mobile previews.
- [ ] Publish Wix changes.
- [ ] Test the public homepage links, Teams menu, roster pages and Calendar page.
- [ ] Remove incorrectly assigned original events only after confirming their replacements are complete.
- [ ] Keep inactive team calendars and Wix pages for future seasons.
- [ ] Notify affected families to subscribe to the correct team calendar if their team assignment changed. Existing subscriptions do not automatically switch calendars.

### Example: 2026-2027 season

The season uses Varsity, JV and Freshmen. Frosh/Soph was hidden in Wix and disabled in both Schedule DEV and PROD. Freshman was enabled, roster and coaching records were updated, and games were transferred to the appropriate calendar. The homepage roster link was updated. No application logic changes were required.

## 5. Managing rosters and coaching staff

Open the [roster spreadsheet](https://docs.google.com/spreadsheets/d/1sI8pR5-40Wqur6oGM3lsqFjGCmmPHhJKJBknfCA9amc/edit).

| Tab | Columns / purpose |
| --- | --- |
| `Rosters` | Season, Team, Order, Jersey, Player Name, Class |
| `Coaches` | Season, Team, Order, Name, Title |
| `Configuration` | Key, Value; includes `CurrentSeason` |
| `README` | Spreadsheet guidance |

Add one row per player or coach. Use the exact season and team identifiers. Use numeric `Order` values to control display order, with the head coach first in the coaching list. Jersey numbers may be left blank when unavailable. Coach titles are free text. Use consistent class labels: Freshman, Sophomore, Junior and Senior.

Review spelling, jersey numbers, class years and coaching titles before entering or changing records. Do not rename columns or tabs without coordinating a corresponding application change.

Refresh the appropriate roster application and Wix page after updates. Allow time for Google Sheets publishing or browser caching if changes are not immediately visible.

## 6. Managing the game schedule

Use the program's Google Calendar account and select the correct team calendar when creating or editing an event. Use Team Events for program-wide events rather than duplicating them across team calendars.

For games, maintain the existing event naming and description conventions. Review an existing correctly rendered event as a template; consult the schedule README for the exact parsing rules. Include the opponent, home/away designation, date, time, location and tournament or league information as appropriate. Use the established conventions for TBD times and all-day events.

Verify new or changed events on the public schedule. Game results are not part of the current website maintenance workflow. Do not introduce result tracking or change the event format without coordinating an application update.

## 7. Managing the Booster Board

Open the [Booster Board spreadsheet](https://docs.google.com/spreadsheets/d/18N0En9F24DNYvaExxIMyYtRIeeOYt-18QtWzLPhH4bM/edit).

| Tab | Columns / purpose |
| --- | --- |
| `Board` | Season, Order, Position, Name, Email |
| `Configuration` | Key, Value; includes `CurrentSeason` |

Add one row per board member. Use `Order` to control display order. Multiple members may have the same position. Leave Email blank when no public contact address is available or authorized; the application omits blank email links.

Verify the board on the Wix Addt'l Info page. If the board grows, adjust the embedded element's height in Wix desktop and mobile editors so all cards remain visible without an internal scrollbar or excessive blank space. Publish any Wix layout changes.

## 8. Managing sponsors and Wix content

### Sponsor records and settings

Use the program's Sponsors Google Sheet. The [Sponsors README](https://github.com/elmohoops/sponsors) describes its configuration; the [live carousel](https://elmohoops.github.io/sponsors/) is embedded in Wix.

| Tab | Columns / purpose |
| --- | --- |
| `Sponsors - Sponsor` | Season, Order, Active, Level, Name, Logo, Website |
| `Sponsors - Configuration` | `CurrentSeason`, `ShowSponsorName`, and level settings (`Level`, `Display Order`, `Rotation Seconds`) |

1. Add or update one row per sponsor for the appropriate season. Use numeric `Order` values within each level and select Platinum, Gold or Silver.
2. Set `Active` to `TRUE` to display a sponsor or `FALSE` to hide it without deleting its record. Only active sponsors matching `CurrentSeason` appear. Empty levels are omitted automatically.
3. Enter the sponsor name, relative logo path and optional website URL. A populated website makes the card clickable.
4. In the Configuration tab, set `ShowSponsorName` to `TRUE` or `FALSE` as desired. Adjust level display order and rotation seconds only when needed. Each level rotates independently; the spreadsheet is the source of truth.
5. Allow time for published Google Sheets changes to propagate, then refresh and verify the carousel. The initial sponsor may be selected randomly; use the navigation controls to check all sponsors.

### Adding or replacing logo files

1. Obtain the approved sponsor artwork. Existing artwork normally does not need resizing solely for display.
2. Open the [Sponsors repository assets directory](https://github.com/elmohoops/sponsors/tree/main/assets) and upload the image to the production `assets/` directory. Commit the change and allow GitHub Pages to deploy.
3. Enter the exact relative path in the `Logo` column, for example `assets/SP_Longevity.png`. Filename capitalization must match. If replacing artwork, consider a new filename to preserve historical logos.
4. Verify the image loads in the live carousel. Preserve logo files referenced by historical records.

### Sponsor season rollover and verification

Add new-season rows before changing `CurrentSeason` in `Sponsors - Configuration`. Verify the season values, active flags, tiers, logo paths and links. Retain prior seasons. Check automatic rotation, manual arrows, sponsor names and links on desktop and mobile. If the number of active levels or name visibility changes, check the Wix iframe height and publish any necessary Wix layout changes.

Routine sponsor data changes do not require Wix publishing or application code changes. New logo assets require GitHub deployment. For carousel code or styling changes, test in `dev/` before promoting to production; preserve the transparent production background and do not copy the DEV-only court background.

### Other Wix content

Preserve the site's wood-court background and established design language. The application accent palette includes cardinal `#7A1719`, gold `#D4AF37`, white `#FFFFFF` and dark charcoal `#333333`. Team schedule colors are separate identifiers; retain visible team names so color is not the only way to distinguish teams.

Keep the homepage welcome message current. Add announcements only when useful and remove expired announcements. Review registration links, social links, athletic clearance information and contact information periodically.

## 9. Testing and deployment

| Change | Test | Deployment |
| --- | --- | --- |
| Roster, board or sponsor data | Direct application and Wix page | Normally automatic from Google Sheets |
| Calendar event data | Schedule and Wix Calendar page | Normally automatic from Google Calendar |
| Sponsor logo assets | Verify deployed image and live carousel | GitHub Pages deployment from `main` |
| Sponsors code/configuration | Sponsors DEV, then PROD; verify transparent background | GitHub Pages deployment from `main` |
| Schedule code/configuration | Schedule DEV, then PROD | GitHub Pages deployment from `main` |
| Wix content/navigation/layout | Desktop and mobile Preview | Wix Publish |

Use descriptive Git commit messages. Keep DEV and PROD schedule changes synchronized after successful testing. The Schedule and Sponsors DEV directories are test applications, not separate Git branches. Do not assume the roster or board repositories have equivalent DEV environments.

After publishing, open the public website in a private browser window or refresh it to verify what visitors actually see. Check navigation, links, data, mobile layout and embedded content. For code changes, consider tagging a release after successful verification; routine spreadsheet or calendar edits do not require GitHub releases.

## 10. Troubleshooting

| Symptom | First checks |
| --- | --- |
| Missing roster or board members | CurrentSeason, exact season/team values, spreadsheet tabs and sharing/publishing settings |
| Missing sponsors | Published Sheet access, CurrentSeason, Active, level and propagation delay |
| Missing sponsor logo | Exact relative path and filename capitalization; production assets directory |
| Wrong sponsor rotation or names | Rotation Seconds, Display Order and ShowSponsorName in Sponsors configuration |
| Wrong team roster | Wix embed URL and `team` query parameter |
| Missing games | Correct calendar, enabled setting, event date and existing event format |
| Schedule stuck on Loading | Browser developer console and Network tab; check failed JavaScript or Google Calendar API requests |
| Calendar API returns 403 | Inspect response details; verify API key restrictions, allowed website origins, API enablement and calendar access |
| Application works directly but not in Wix | Embed URL, iframe sizing, Wix Preview and published version |
| GitHub Pages unavailable | Repository Pages settings, `main` branch, root publishing source and deployment status |

The previous migration to the `elmohoops` organization required updating Google Cloud API key website restrictions for the new GitHub Pages origin. If the hosting URL changes again, review those restrictions. Keep browser API keys restricted to necessary website origins and APIs; do not remove restrictions as a permanent workaround.

## 11. Website manager transition

The GitHub organization owns the application repositories so that maintenance can continue independently of any one volunteer's personal account.

- [ ] Confirm access to the Wix site, domain management and billing responsibilities.
- [ ] Invite the incoming manager to the GitHub organization using their own GitHub account and assign appropriate permissions.
- [ ] Ensure at least two trusted, authorized organization owners are available where practical.
- [ ] Confirm access to the program Google account, roster, board and Sponsors spreadsheets, and team calendars.
- [ ] Confirm authorized access to the Google Cloud project and Calendar API configuration.
- [ ] Review registration forms, sponsor assets and public contact information. Verify the incoming manager can update sponsor data and upload logo files.
- [ ] Review this guide and each application README with the incoming manager.
- [ ] Have the incoming manager complete a routine data update and verify it on the website.
- [ ] Verify account recovery methods, multifactor authentication and billing continuity before removing outgoing access.

Use individual accounts and delegated access where supported. Do not publish passwords, recovery codes, private credentials, student contact details or other confidential information in GitHub documentation. The application data sources are intended for public website information; publish only information approved for public display.

## 12. Maintaining this guide

Keep this document current when operational procedures, team structures, hosting locations or data sources change. Keep implementation details in the individual repository README files. Record organization-specific access and recovery instructions in an appropriately restricted location, not in this public repository.

Suggested location: `.github/docs/WEBSITE_MAINTENANCE.md` within the `elmohoops` GitHub organization. Link to this guide from the organization profile README and relevant application README files.
