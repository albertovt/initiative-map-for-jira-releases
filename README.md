<p align="center"><img src="images/icon.png" width="96" alt=""></p>

<h1 align="center">SprintMap for Jira</h1>

<p align="center">See your team's Jira initiatives, epics and tickets as a mind map, and plan sprints and due dates by dragging tickets.</p>

<p align="center"><i>Formerly called Initiative Map.</i></p>

![SprintMap showing initiatives, epics and sprint buckets](images/map.png)

## Download

Pick your computer, download one file, then follow the steps for it below.

| Your computer | Download |
| --- | --- |
| **Mac** (any Mac from the last 10 years, Apple chip or Intel) | [**SprintMap-mac.dmg**](https://github.com/albertovt/initiative-map-for-jira-releases/releases/latest/download/SprintMap-mac.dmg) |
| **Windows 10 or 11** | [**SprintMap-Setup-windows.exe**](https://github.com/albertovt/initiative-map-for-jira-releases/releases/latest/download/SprintMap-Setup-windows.exe) |
| **Ubuntu or Debian Linux** | [**SprintMap-linux.deb**](https://github.com/albertovt/initiative-map-for-jira-releases/releases/latest/download/SprintMap-linux.deb) |
| Other Linux | [SprintMap-linux.AppImage](https://github.com/albertovt/initiative-map-for-jira-releases/releases/latest/download/SprintMap-linux.AppImage) |

You need a **Jira Cloud** account (your Jira address ends in `.atlassian.net`). SprintMap doesn't work with self-hosted Jira Server or Data Center.

Older versions and release notes are on the [Releases page](https://github.com/albertovt/initiative-map-for-jira-releases/releases).

### Coming from Initiative Map?

SprintMap is the new name of Initiative Map. Your Jira connection, views and colors carry over.

- **Mac**: quit Initiative Map first. Install SprintMap as below; it goes next to the old app rather than replacing it. Once SprintMap opens with your map, drag **Initiative Map** from Applications to the Trash.
- **Windows**: run the new installer. It replaces Initiative Map, and the shortcut is now called SprintMap.
- **Linux**: install the new .deb (it replaces the old one), or use the new AppImage and delete the old one.

---

## Install on a Mac

1. Open the file you downloaded, **SprintMap-mac.dmg**. A window opens.
2. Drag **SprintMap** onto the **Applications** folder in that window.
3. Open your **Applications** folder and double-click **SprintMap**.

**The first time, your Mac blocks the app.** SprintMap isn't registered with Apple (registration costs money), so macOS shows a warning such as *"Apple could not verify 'SprintMap' is free of malware"*. This happens only once:

4. Click **Done** (or **OK**) to close the warning.
5. Open the **Apple menu** (top-left corner) → **System Settings** → **Privacy & Security**.
6. Scroll down to **Security**. Next to *"SprintMap" was blocked…*, click **Open Anyway**.
7. Enter your Mac password (or use Touch ID), then click **Open Anyway** once more.

From now on, SprintMap opens normally. You'll find it in Applications and Launchpad; to keep it in the Dock, right-click its Dock icon → **Options** → **Keep in Dock**.

> On macOS 14 (Sonoma) or older you can instead right-click (or Control-click) **SprintMap** in Applications, choose **Open**, then click **Open**.

## Install on Windows

1. Open the file you downloaded, **SprintMap-Setup-windows.exe**.
   - If your browser says the file *isn't commonly downloaded*: click **⋯** (or the arrow) next to it → **Keep** → **Show more** → **Keep anyway**.
2. If a blue box says **"Windows protected your PC"**: click **More info**, then **Run anyway**. (SprintMap isn't registered with Microsoft, so Windows shows this once.)
3. It installs by itself (no administrator password needed) and opens. A shortcut is added to your desktop and the Start menu.

## Install on Linux

**Ubuntu or Debian (.deb):** double-click **SprintMap-linux.deb** and click **Install** (in App Center or Software). Or, in a terminal:

```bash
sudo apt install ./SprintMap-linux.deb
```

Then open **SprintMap** from your applications.

**Other Linux (.AppImage):** right-click **SprintMap-linux.AppImage** → **Properties** → **Permissions** → tick **Allow executing file as program**, then double-click it. If nothing happens, install `libfuse2` (for example `sudo apt install libfuse2`), or use the .deb.

---

## First start: connect to your Jira

The first time SprintMap opens, it asks for three things. Have your Jira open in your browser to copy them.

![The setup screen: Jira site, email and API token](images/setup-connection.png)

1. **Jira site**: your Jira address, for example `your-company.atlassian.net`. Copy it from your browser's address bar when Jira is open.
2. **Jira email**: the email you sign in to Jira with.
3. **Jira API token**: a password-like key that lets SprintMap read Jira as you. To get one:
   1. Open [id.atlassian.com → Security → API tokens](https://id.atlassian.com/manage-profile/security/api-tokens) and sign in.
   2. Click **Create API token**. Use this one, **not** *Create API token with scopes*.
   3. Give it a name, such as `SprintMap`, choose an expiry date and click **Create**.
   4. Click **Copy**. Jira shows the token only once.
   5. Paste it into **Jira API token** (⌘V on a Mac, Ctrl+V on Windows and Linux).

   The **How do I get a token?** link in the app shows these steps too, and the eye button shows or hides what you pasted.
4. Click **Test and continue**. SprintMap checks the details with Jira. Nothing is saved until Jira accepts them.

Next, choose what to show:

![Choosing the project, teams and board](images/setup-scope.png)

5. **Project**: the Jira project your team works in.
6. **Teams**: tick your team (or several). Tick none to see the whole project.
7. **Space (board)**: your team's scrum board, whose sprints the app shows.
8. Click **Save and open the map**.

You can change all of this later with the **⚙** button in the top-right corner.

## Using SprintMap

- **Initiatives** (top bar) chooses which initiatives are on the map. Besides your team's own, it lists initiatives in **other projects** and of **other teams** that hold your team's epics, showing how many of your epics each holds. New views start with the active ones; **Reset to default** goes back to that. Click the number button on a bubble to show its epics, and on an epic to show its tickets.
- **Bugs with no epic**: your team's bugs that aren't under any epic are listed in **Initiatives** as **Bugs with no epic**. Tick it to add it to the map. It opens into three groups by age (created in the last 60 days, 61–120 days ago and 121–180 days ago), and each opens into its bugs. Bugs older than 180 days aren't shown. To use another issue type or turn it off: **⚙ → Jira scope → Issue types → Bugs with no epic**.
- **Rest the pointer** on an initiative, epic or ticket to see its full title, its status and who it's assigned to in a large card.
- **Drag** any bubble to arrange the map. Positions are saved.
- **Compact** (top bar) shrinks every epic and ticket to one line so more fit on the screen; switch it off to bring them back. Point at a single epic or ticket to shrink or expand just that one.
- **Hide** a ticket you don't need to see: point at it and click the crossed-out eye. Its parent then shows a small numbered circle; point at the circle to see the hidden tickets and click **Show** to bring one back. Hiding only affects your view, not Jira.
- **Click** an initiative or epic for its details and an **Open in Jira** link.
- **Click a ticket** (on the map or the Sprint calendar) to open it in a large window: its summary, status, description, story points, assignee, reporter, sprint, labels and comments. Click a field to change it; each change is saved to Jira right away. The description has a formatted editor (bold, lists, links and more); a description with tables or images is shown but edited in Jira. Add a comment in the box above the comments. If someone changed a field in Jira since you opened the window, nothing is changed and the window shows what Jira has. Fields Jira doesn't let you change can't be clicked.
- **Sprint mode** lines your tickets up in sprint columns. Click a sprint column's title to open that sprint on the Sprint calendar.
- **Edit mode** lets you change sprints in Jira by dragging tickets: into a sprint, to another sprint, to **Other · backlog** to take a ticket out of its sprint, or up and down to change its order. Each change is saved to Jira right away, with an **Undo** button. Your Jira account needs permission to schedule and edit issues.
- **Sprint calendar**: click the calendar icon at the left of the top bar (the network icon goes back to the map), or a sprint column's title in Sprint mode. It shows one sprint, which you choose in the top bar: every ticket in it (except sub-tasks) as a bubble joined to its epic, next to a month calendar with the sprint's start and end marked. Tickets with a due date sit on their day; **To be scheduled** lists the whole sprint in the same order as in Jira: tickets without a date, plus faded placeholders for the ones already on the calendar. Drag a ticket or placeholder up or down there to **reorder the sprint** in Jira. **Drag a ticket onto a day** to set its due date in Jira, or from a day back onto **To be scheduled** to clear it. Each change is saved to Jira right away, with an **Undo** button. Rest the pointer on a ticket or epic to see its full title, its status and who it's assigned to in a large card. To **mark a day** (someone out, a holiday, a meeting), point at the day and click **+ Note**, type a short note and press Enter; set **Until** for a note that lasts several days. Notes show as thin amber bars at the top of their days, above the tickets. Click a note to change or delete it. Notes are saved on your board in Jira, so your team sees them too; only the board's admins can add or change them. Click an epic to highlight the lines to its tickets. **Compact** (on at first) shows every ticket as one line; turn it off to see tickets full size, with their status and more of the title. Turn off **Weekends** to show Monday to Friday only: a ticket due on a weekend then shows on the Friday before, with a small Sat or Sun tag, and keeps its date unless you drag it. Your Jira account needs permission to edit issues.
- **Colors**: each initiative, its epics and its tickets share a color. Click the palette icon on an initiative to change it. To give one epic a different color, click the palette icon on the epic (shown when the epic is full size, not shrunk to one line); its tickets take the new color too, and **Back to the initiative's color** undoes it. **⚙ → Colors** switches between dark and light colors.
- **Views** (top left) save different setups, such as "Q4 review" or "Planning".

## Updating

When a new version is out, a blue bar at the top of the app says so. Click **Download**, then install it the same way as the first time:

- **Mac**: drag the new SprintMap onto Applications and choose **Replace**.
- **Windows**: run the new installer.
- **Linux**: install the new .deb or replace the AppImage.

Your Jira connection, views and colors are kept.

## Your data and privacy

- Everything SprintMap saves (your Jira site, email and token, your views and colors) stays **on your computer**, in a file only your user account can read:
  - Mac: `~/Library/Application Support/SprintMap`
  - Windows: `%APPDATA%\SprintMap`
  - Linux: `~/.config/SprintMap`
  - If you used the app when it was called Initiative Map, it keeps using the `Initiative Map` folder in the same place.
- SprintMap talks only to **your Jira site**, and once or twice a day to **GitHub** to check for a new version. There are no accounts, ads or tracking.
- It can't change anything in Jira except: in Edit mode, which sprint a ticket is in and its order; in the Sprint calendar, a ticket's due date and its order in the sprint; in the ticket window, a ticket's summary, description, story points, assignee, reporter, labels, status and sprint, and new comments; and the Sprint calendar's notes, which it keeps in one setting on your board. It never deletes tickets or comments.

## Uninstalling

- **Mac**: drag **SprintMap** from Applications to the Trash.
- **Windows**: **Settings** → **Apps** → **Installed apps** → **SprintMap** → **Uninstall**.
- **Linux**: `sudo apt remove initiative-map-for-jira`, or delete the AppImage.

To also remove your saved settings, delete the data folder listed above. You can also revoke the API token at [id.atlassian.com](https://id.atlassian.com/manage-profile/security/api-tokens).

## Something not working?

| What you see | What to do |
| --- | --- |
| *"Jira rejected the email or API token"* | Check the email matches your Jira account, or create a new token (the plain **Create API token**, not the one *with scopes*) and paste it in **⚙ → Jira connection**. |
| The map is empty | Check **⚙ → Jira scope**: the project and team must be ones you can see in Jira. Then pick initiatives from the **Initiatives** menu. |
| Your team isn't in the Teams list | The list shows teams on recently updated issues. Paste the team's id in **Not listed? Paste a team id**. |
| **Edit mode** is greyed out | Choose a board in **⚙ → Jira scope**, and wait for tickets and sprints to load. |
| The Mac says the app *"is damaged"* | Download it again, then follow the **Open Anyway** steps above. |
| Anything else | In the app, open **Help** → **Show the log file** (on Windows and Linux, press **Alt** to show the menu), and send the file to the person who shared SprintMap with you. |
