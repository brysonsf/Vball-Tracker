# Setlist
Vibe coded for the love of the game (and the occasional spreadsheet-free Tuesday).

A simple volleyball dues tracker: add your crew, log who played, and keep tabs on payments. The default game fee is **$5 per player per game** and can be changed in the app.

## Get started

The app uses Firebase Authentication and Cloud Firestore in the browser. It needs an internet connection and must be served from an HTTP(S) origin; opening `index.html` as a `file://` URL will not support Firebase sign-in.

1. In the Firebase console for the configured `setlist-volleyball-manager` project, enable **Email/Password** and **Google** under **Authentication → Sign-in method**.
2. Create a **Cloud Firestore** database.
3. Publish the rules in [`firestore.rules`](./firestore.rules). In the console, open **Firestore Database → Rules**, replace the starter rules with this file, and publish. Alternatively, deploy with Firebase CLI after selecting the project: `firebase deploy --only firestore:rules`.
4. Add `localhost` and the production site hostname to **Authentication → Settings → Authorized domains**. Google sign-in also needs the OAuth consent/support email configured in Firebase/Google Cloud.
5. Run `npm run preview` to test the Worker locally. For deployment, run `npm run deploy`; Wrangler uses [`wrangler.jsonc`](./wrangler.jsonc) and publishes only `public/`.

The Firebase web config is in [`public/firebase-config.js`](./public/firebase-config.js). It is browser-visible client configuration, not a service-account secret. Never put a service-account key or private key in this app.

## Accounts and data

Create the main-admin account with email/password or Google sign-in. Password reset is available from the sign-in screen. After authentication, a new admin creates a group by entering its name and default per-player game fee (pre-filled as $5). The main admin can invite co-admins and players from **Manage access**. Invitations are email-bound, copyable links; send the link to the same email address entered in the invitation. Invitees sign in or create an account with that email to join.

Co-admins can manage group records and invite/remove players, but only the main admin can invite/remove co-admins or change ownership. Players have a separate, restricted portal: they can see their own combined balance, public scheduled games, games they registered for, and the calendar. Future games are public by default; admins can hide a scheduled game in its editor. The main tracker remains private to admins. Player balance and schedule summaries are stored separately so player accounts cannot read payments, invoices, or other players’ records. Publish the updated [`firestore.rules`](./firestore.rules) before creating invitations or using shared access.

### Platform admin overview

Group owners and co-admins can open **Admin overview** from the settings menu to preview their own group. A platform admin can preview every group and can also open the overview from the player portal. Choose **Group owner**, **Group admin**, or a player to see that role’s interface. The platform admin can additionally preview the platform-admin view. Changes made in a preview remain in memory only and are discarded when the preview ends; group access management is unavailable in previews.

Platform-wide access is granted only by the trusted Firebase Admin SDK, never by a setting in this browser app. In a trusted server or one-off admin environment, assign the `platformAdmin: true` custom claim to the platform administrator’s Firebase Authentication UID (Bryson’s UID):

```js
const auth = getAuth();
const user = await auth.getUser(uid);
await auth.setCustomUserClaims(uid, { ...user.customClaims, platformAdmin: true });
```

Keep the Admin SDK and its credentials out of `public/` and never expose them to the browser. Have the administrator sign out and back in after setting the claim so Firebase refreshes the ID token. The claim grants read-only access to group metadata and tracker data; all group writes remain restricted to that group’s owner and co-admins. Re-publish [`firestore.rules`](./firestore.rules) after enabling this feature.

On first sign-in, if this browser has existing local tracker data and the account has no cloud document, the app imports it into that account instead of creating a new group. The local copy is removed only after Firebase confirms the import was saved. Returning accounts load from Firestore, which syncs updates between their signed-in devices. Internet access is needed to sign in and save; a failed save is reported and the in-memory change is not applied.

## Using it

1. **Create a group** by entering its name and default fee after signing in. The default fee starts at $5 and can be changed later.
2. **Add players** to your roster and set their primary and optional secondary position: Setter, Left, Right, or Middle. Their color-coded position profile appears in its own roster column and can be updated with **Edit**. Sort the roster by name, position group, balance, or most recent attendance; optionally show each player's total paid. When you select a player for a game, their primary position is filled in automatically (or their secondary position if no primary is set); you can still change the game-specific assignment. Use **Edit** beside a player to correct their name later; this keeps their existing games, payments, and invoices attached to the same player. Use the trash-can button to delete a player from the active roster without erasing their history. Balances are green at zero, red when up to three default game fees are due, and a stronger warning above three fees; invoice balances count toward these indicators. Select multiple players by tapping their row or checkbox, then choose **Collect one fee each** to record a game-fee payment for each selected player.
3. **Set the game fee** with “Change game fee.” The current fee is captured when you record each game, so updating it won’t change past sessions.
4. **Record or plan a game** from the dashboard or Games tab. “Record a game” keeps the quick flow for a game today; use “Plan a game” to choose a future date. Future games are public by default; uncheck **Public scheduled game** in the editor to hide a game from player accounts. A future game can be saved with no players, then gradually filled in from the dashboard with its “Add players” button. Use **Add team** to create additional teams for games with three or more sides. Assign players to teams and optionally select their position (setter, left, right, or middle) in the game dialog. For a public upcoming game, **Register new player** creates a roster player and adds them to the registered list, while **Register existing player** adds a roster player without assigning a team. Players choosing **Register** can select **Pay at the game** (the organizer records the offline payment) or **Book now, pay later** (due by the game date). This records the chosen plan only; online checkout is not connected. Admins see overdue balances beside registrations and can reject a player for overdue dues; this removes them from the game lineup and marks the registration declined. Overdue means unpaid past-game fees plus unpaid invoices whose due date has passed. Drag a registered player onto any team to add them to the lineup; the team-level add controls are hidden for these games to emphasize drag and drop. For games without open registration, team-level controls remain available to add or create players. Saving lineup changes keeps player registrations in sync. The position choices appear once each; a full six-player lineup has one setter, two lefts, one right, and two middles. Future-dated games do not add dues until their date; they automatically move into previous games on that date. Select games in the Games tab, Calendar, or activity feed to edit their date, fee, teams, and positions.
5. **Record a payment** from a player balance. Choose game dues or an unpaid invoice, then accept the suggested one-game-fee amount or enter a different amount. Invoice payments are applied only to the selected invoice; payments cannot exceed the amount outstanding in that category. Use **Edit** or **Delete** beside a payment in recent activity to correct its player, amount, date, or allocation, or remove it; the updated balance is saved with the group.
6. **Create an invoice** for an individual player when they owe a separate amount. Add a type, name, amount, due date, and description; record invoice payments separately from game dues.
7. **Set up a tournament** from the Tournaments tab. Enter the event name, date, invoice due date, and team entry amount. Tournaments can be created with no teams; add teams now or later from the tournament details. Choose a captain for each team; no team name or player roster is required at setup. The team name defaults to “{Captain’s Name} Team.” Each team creates one lump-sum invoice for its full entry amount to its captain. Open a team and choose **Edit roster** to assign teammates later; they are included without an additional tournament entry charge. Captains' invoices can be paid from the tournament page or the regular invoice list. Tournaments also appear on the calendar on their event date. A player can only be assigned to one team in the same tournament.
8. **Invite group members** from the settings menu (`···`) → **Manage access**. Add the roster player to invite, choose Player or Co-admin, and create a link to share with that email address. Co-admins can invite players only. The main admin is the only account that can grant or revoke co-admin access. Players land on their **Calendar**, can browse scheduled games and register, and see only their registered games under **My games**. Under **My positions**, players can set their primary and secondary positions; these update their roster preferences and lineup defaults. **My balance** shows their own game fees, invoices, payments, and financial outlook. Group admins retain the complete roster and group-wide financial view.
9. Use the settings menu (`···`) in the top bar to rename the group. The name is saved with the group data and syncs across signed-in devices. The menu is available on both desktop and mobile.
10. Use the **Overview**, **Players**, **Games**, **Tournaments**, **Calendar**, and **Activity** navigation tabs to switch between the dashboard and isolated views. The Games tab lists planned and previous games; the Calendar shows games by date. Select a game in either view to edit teams and game details. Recent activity includes games, roster additions/renames/removals, invoices, and payments. Select an activity item to open its details; use **Show all activity** to browse older items. Player balances are shown prominently above the payment summary.
11. Choose **Dark mode** from the settings menu, player portal, or sign-in screen to switch themes. Your preference is saved in this browser and applies across the app.

The layout adapts to mobile, with bottom navigation and touch-friendly controls.

## Data and limitations

The main admin’s roster, games, tournaments, invoices, payments, and roster activity history are stored in the group’s private tracker document. Access roles, invitations, player-specific financial views, and registrations are stored in separate Firestore documents with role-specific rules. A registration stores `paymentPlan` (`at-game` or `pay-later`), `status` (`registered` or `rejected`), and rejection metadata; existing registrations without these fields are treated as registered/pay-later. Players can read only their own financial detail and registered games; group admins can view all players and group-wide finances. Scheduled game details are shared only for public games. There is no built-in backup/export or support for multiple groups per account. The tracker document remains subject to Firestore’s 1 MiB per-document size limit.

### Payment processing and reminders

The current payment flow is manual: admins record received payments in the tracker. Registration choices are saved so a checkout provider such as Stripe can be added later without treating a booking as paid. A future checkout should create a pending payment record, confirm it from a trusted server webhook, and link the confirmed payment to its player and game/invoice before updating balances. Never trust a browser success redirect as proof of payment.

Weekly overdue-payment emails are not active yet. The intended structure is a Cloudflare scheduled Worker that finds overdue balances (past-game fees and invoices past their due date), sends one concise reminder per player, and records the last reminder week in a server-only reminder log to prevent duplicate sends. The Worker should use a configured email provider and protected secrets, and should not run from the browser or Firestore client rules.

New groups use the name and default game rate entered during setup. Existing saved data without a group name keeps working and starts with the legacy name “Wednesday night.” The chosen name and rate are stored alongside the tracker data. The group default can be changed in the app, or overridden for an individual game; each game stores its own rate, so later changes do not alter recorded games. One-off player invoices can include a type, name, amount, due date, and description. Tournament setup creates one full team-entry invoice for each designated captain. Invoice payments are kept separate from game-dues payments.

## Tests

Requires Node.js 18 or newer; no test packages need to be installed.

```sh
npm test
```

The test suite uses Node's built-in test runner. It has no test framework or browser-driver dependencies.

| Scope | Command | What it covers |
| --- | --- | --- |
| Unit | `npm run test:unit` | Empty state; group name and default-fee validation; player add/rename validation and history retention; balance severity including invoice balances; name/balance/recent-attendance sorting; one-game-fee collection; custom partial invoice payments; correcting and deleting payments; player ID validation; real calendar dates; duplicate and out-of-roster attendance; immutable updates; default and per-game fee snapshots; fee validation; cent rounding; dues, invoices, and summaries; payment allocation; invoice ownership; activity ordering; state integrity. |
| Integration | `npm run test:integration` | Local-storage legacy migration; first group creation and duplicate protection; Firebase owner-scoped reads/writes, live snapshots, auth guards, and account isolation; preservation of imported group settings; malformed data; mixed game/invoice payment persistence; corrected/deleted payment persistence; history surviving player removal. Firebase is mocked for repeatable offline tests. |
| System | `npm run test:system` | Firebase SDK load order; auth UI and first-group setup flows; UID-restricted Firestore rules; cloud load/save/sync wiring; tested production core; player sorting, one-tap and batch game-fee collection, invoice-aware player payments, and payment correction controls; default and per-game fee controls; invoice controls; responsive UI requirements; public asset paths; Wrangler asset-directory configuration. |
| Acceptance | `npm run test:acceptance` | Organizer workflows: create a named group with a chosen default fee, create and rename players while preserving history, sort balances and collect fees for one or multiple players, make custom invoice payments, correct and remove recorded payments, record games with default or one-off fees, make partial/full payments, reopen saved data, change future defaults, and charge/pay a separate team-expense invoice. |

Run an individual scope with its command above, or run all scopes with `npm test`. Test files are in `tests/`.

System tests are dependency-free wiring and responsive-style smoke checks, not automated browser screenshots. For a release, also exercise the app in target desktop/mobile browsers, including native date/number controls and dialogs.
