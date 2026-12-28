# VibeTeams plan

**Goal:** find out in 8 weeks whether solo AI-assisted developers who don't know each other can form teams, keep working together, and ship.

Numbers and time limits here are starting proposals. Change them before launch if they don't suit you.

## 1. Main decisions

| Decision | Why |
|---|---|
| **Creators own their repositories.** VibeTeams never hosts member code. | It is the strongest protection available, and nobody has to trust the server owner with their work. |
| **Discord is for talking, not for secrets.** | Server administrators can see private channels. |
| **Members sign agreements with each other,** not with VibeTeams. | It keeps you out of their disputes. You supply templates only. |
| **Quiet projects are archived, not deleted.** | It clears clutter without punishing people for having a life. |
| **One always-on bot, for playtesting only.** | Holding reports until payment needs it. Discord's own features cover the rest of the trial. |
| **The bot holds reports, never money.** | Members pay each other directly, which keeps VibeTeams out of handling payments. |

### What "protected" can honestly mean

An NDA discourages copying and gives someone a basis for a claim. It does not prevent copying, and enforcing one across countries is costly. Anyone given access to code can keep a copy after access is removed.

So never promise that work is safe. Promise that creators control access, and teach them to share in stages:

1. **Public pitch:** nothing confidential.
2. **Small first task:** needs no private code.
3. **Signed agreement:** real names, both sides.
4. **Read access,** then write access once trust is earned.

## 2. Discord layout

### Roles

| Role | How you get it | What it allows |
|---|---|---|
| Creator | Chosen on joining | Post in #looking-for-members and request a project space |
| Contributor | Chosen on joining | Labels you as available to join projects |
| Moderator | Appointed | Handle reports, remove posts, time people out |
| Admin | You only | Everything |

People can choose both Creator and Contributor, and change later.

### Channels

| Category | Channel | Who can post |
|---|---|---|
| Start here | #rules | Admin |
| | #announcements | Admin |
| Community | #introductions | Everyone |
| | #general | Everyone |
| | #help | Everyone |
| | #show-off (forum) | Everyone |
| Team up | #looking-for-members (forum) | Creators |
| | #looking-for-projects (forum) | Everyone |
| Playtesting | #playtesting (forum) | Everyone |
| | #playtest-orders | Nobody directly: the bot opens a private thread for each order |
| Voice | Co-working | Everyone |
| Staff (hidden) | #reports, #mod-log | Moderators |

All text channels except Staff are shown to newcomers by default. This satisfies Discord's onboarding requirement of [at least 7 default channels, 5 of which everyone can post in](https://docs.discord.com/developers/resources/guild#modify-guild-onboarding).

### Project spaces

Each approved project gets its own category, which works as the creator's folder:

- **#updates:** visible to everyone for public projects, or only to the team for private ones.
- **#team-chat:** visible to the team only.

You give the creator **Manage Permissions** on their category, so they can add and remove people without asking you.

Discord allows [50 categories per server](https://support.discord.com/hc/en-us/articles/33694251638295-Discord-Account-Caps-Server-Caps-and-More). The fixed layout uses 6, which leaves 44 including archived projects. Limit the trial to one project per creator and 20 active projects. Beyond that, switch to one channel per project.

## 3. How a project runs

1. **List.** The creator posts the [listing form](templates/LISTING_AND_APPLICATION.md).
2. **Approve.** You check that it states what contributors get and breaks no rules, then open a project space.
3. **Apply.** Contributors apply by the method the creator chose.
4. **Agree.** Both sign what the creator requires: the [NDA](templates/MUTUAL_NDA.md), the [collaboration agreement](templates/COLLABORATION_AGREEMENT.md), or the creator's own terms.
5. **Build.** The creator adds them to the project space and the repository.
6. **Update.** The creator posts at least every 14 days. The [rules](community/RULES.md) set out what happens if they don't.
7. **Finish.** They ship, hand over or close, and post the result in #show-off.

The collaboration agreement matters as much as the NDA. Without written terms, contributors may own the code they wrote, which can block a creator from selling or relicensing the project.

### Repository guidance for creators

| Project | Suggested setup |
|---|---|
| Public | A public repository with a licence. Contributors work through forks and pull requests. |
| Private | A private repository in a free GitHub organization owned by the creator. Start contributors on read access. |

Two GitHub limits to tell creators about:

- In a private repository under a **personal** account, [collaborators can't be given read-only access](https://docs.github.com/en/enterprise-server@3.19/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/permission-levels-for-a-personal-account-repository). Hence the organization.
- [Protected branches in private repositories need a paid plan](https://docs.github.com/en/get-started/learning-about-github/githubs-plans). On a free plan, anyone with write access can change the main branch directly.

Creators should also keep API keys out of the repository, and replace shared keys whenever someone leaves.

### How a playtest runs

Creators can pay for a test or swap tests, from day one. The [forms](templates/PLAYTESTING.md) show what each side writes.

| Step | Paid test | Swap |
|---|---|---|
| 1. Offer | The creator presses **Order a playtest** in #playtest-orders and writes a brief | Same |
| 2. Accept | The tester accepts within 3 days | The other creator accepts and writes a brief for their own game |
| 3. Report | The tester submits within the agreed 1 to 30 days | Both submit |
| 4. Preview | The creator sees the issue counts and one full issue | None |
| 5. Pay | The creator pays directly within 7 days, then the tester confirms | None |
| 6. Release | The bot releases the report | The bot releases both once both are in |
| 7. Rate | Each rates the other from 1 to 5 | Same |

When something goes wrong:

| Problem | What the bot does |
|---|---|
| The report is late | Reminds them at the deadline, and ends the order 3 days later. It shows as missed on that person's record. |
| The creator doesn't pay | Reminds them after 4 days, and records the order as unpaid after 7. Paying later clears it. |
| The tester doesn't confirm payment | Tells moderators in #reports after 3 days. It never releases a report by itself. |
| The tester says payment hasn't arrived | Tells moderators straight away |
| Someone deletes the order's thread | Cancels the order, and tells moderators if testing had started |

Moderators decide only whether to release the report, using `/playtest release` or `/playtest cancel`. They never decide refunds, and can't rule on their own orders.

Ratings come only from completed orders, and only each person's latest rating counts. They are not the "points" in the collaboration agreement, which are a right to be paid. Suggest members keep paid tests under about 50 USD during the trial, because the bot can't undo a payment reversal.

## 4. Your responsibility as the owner

The rules say that members are responsible for their own content and that VibeTeams is not a party to their agreements. That is worth saying, but it doesn't remove every duty. You still need to act on reports and follow Discord's rules, and some laws may apply whatever the disclaimer says.

Before the public launch:

- Have a lawyer review the two agreement templates and the disclaimer. If you can't, keep the "template only" warnings prominent.
- Recruit at least one moderator in a different time zone.
- Turn on two-factor authentication for yourself and all moderators.

## 5. Letting Claude set up the server

You create a Discord bot and give Claude Code its token through a local file. Claude then runs a setup script, kept on the owner's computer and not in this repository, which builds the layout in your existing server.

The script only adds things. It doesn't edit or delete the channels and roles you already have, except to give all members basic permissions they lack, such as reading message history. It can be run again safely.

### What you do

1. In the [Discord Developer Portal](https://discord.com/developers/applications), create an application named "VibeTeams Setup".
2. On its **Installation** page, set the install link to **None** and save. Then, on the **Bot** page, turn off **Public Bot**, so only you can add it to servers.
3. Still on the **Bot** page, choose **Reset Token** and copy the token. Paste it into the `.env` file in this project folder, after `DISCORD_BOT_TOKEN=`. If there is no `.env` file, copy `.env.example`.
4. On the **General Information** page, copy the **Application ID**. Put it into this link in place of `APP_ID`, then open the link and add the bot to your server:

   ```text
   https://discord.com/oauth2/authorize?client_id=APP_ID&scope=bot&permissions=1494917180464
   ```

   The link asks for only these permissions: Manage Channels, Manage Server, View Channels, Send Messages, Manage Messages, Read Message History, Manage Roles, Manage Threads, Create Public Threads, Create Private Threads, Send Messages in Threads, Time Out Members, Embed Links, Attach Files.
5. Tell Claude Code it's ready. Claude shows you the planned changes, then makes them once you agree.
6. In **Server Settings**, turn on **Community**. Choose #rules as the rules channel and #mod-log for community updates.
7. Tell Claude Code again. The second run adds the forum channels and the question about roles.

### Run the playtest bot

The playtest bot uses the same Discord application and token. Unlike setup, it must keep running: while it is off, its buttons and commands don't work. Orders are saved, and time limits are applied when it starts again.

1. Run the setup script first, so the channels exist.
2. Test it on your computer with two accounts: one full paid order and one swap.
3. Before announcing it, move it to a small always-on host that keeps its files between restarts. Run only one copy.
4. Back up its database, which holds unreleased reports. Keep backups private, and delete them within 30 days.

### Keep it safe

**Never paste the token into a chat, a Discord message or this repository.** Anyone holding it controls the bot. The `.env` file is already excluded from Git. If the token leaks, reset it in the portal.

Don't share your Discord password or have Claude operate your personal account. Discord doesn't allow automated user accounts.

### Who does what

| Task | Who |
|---|---|
| Roles, channels, permissions and onboarding questions | Claude, by script |
| Posting the rules, and updating them when RULES.md changes | Claude, by script |
| Creating a project space | Claude, by script, when you ask |
| Giving a creator Manage Permissions on their space | You, because Discord limits this to administrators |
| Listing projects that are overdue an update | Claude, by script, when you ask |
| Approving projects, handling reports and banning people | You and moderators |
| Posting to Reddit | You, from your own account |

Claude only works while you are running it. It is not a round-the-clock moderator. The playtest bot runs without Claude.

## 6. Timeline

| When | What | Move on when |
|---|---|---|
| **Set up** | Add the new layout to the existing server. Test it with a second account as a Creator, a Contributor and an outsider. | An outsider can't see private spaces, and a creator can add someone unaided |
| **Before launch** | Post the [discussion post](promo/POSTS.md). List your own project first. | 5 creators have agreed to join |
| **Weeks 1–2** | Soft launch with those creators and people they invite. | 2 teams have formed, or you know why not |
| **Weeks 3–6** | Public launch. Hold one live demo session every 2 weeks. | |
| **Weeks 7–8** | Pause new projects, interview members, publish results. | |

Don't open to the public with empty channels. Contributors who find no projects won't come back.

## 7. What to measure

Record these weekly:

| Measure | Target by week 8 |
|---|---|
| Members who picked a role | 50 |
| Projects listed | 10 |
| Teams formed (2 or more people, with work started) | 5 |
| Teams that posted an update in the last 14 days | 3 |
| Projects shipped (something other people can use) | 1 |
| Playtests completed, paid and swapped | 10 |
| Paid reports that ended unpaid | Under 1 in 10 |

Member count matters least. The key measure is how many teams are still active.

Ask everyone who leaves a team, and every creator at the end:

1. What nearly stopped you from joining or sharing your project?
2. Did you use an agreement? Did it help?
3. Why did the team continue or stop?
4. Would you do it again?

**At week 8:** continue if at least 3 teams are active. Change the format if teams formed but faded. Close it if fewer than 2 teams ever formed, and publish what you learnt either way.

## 8. Main risks

| Risk | Response |
|---|---|
| Someone copies a project | Share in stages, sign first, ban offenders, use the host's copyright complaint process |
| Malware disguised as a project or test task | Rule 6, quick removal, immediate ban |
| Many ideas people, few contributors | Ask creators to contribute to one other project. Favour listings with something already built. |
| A creator doesn't pay, or a tester denies being paid | Held reports, visible records, moderator release, low prices |
| Teams fade after a week | Small first tasks, teams of 4 or fewer, 14-day updates |
| Arguments over money or ownership | Listings must state both. Agree terms in writing before work starts. |
| Too much work for you | The 20-project limit, moderators, then a bot if needed |

## 9. Ideas for later

Add these only if the trial shows a need:

- a bot for applications, update reminders and archiving
- a build weekend, where strangers pair up for 48 hours
- a "completed a project" role, as a simple form of reputation
- a public web page listing open projects
