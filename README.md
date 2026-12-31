<div align="center">

<img src="assets/icon.png" width="112" alt="">

# Business Assistant

**A private assistant for photographers and small businesses that runs on your own Mac.**<br>
It finds events and people worth contacting, and writes the drafts. You decide what gets sent.

<a href="https://github.com/AdrienVillez/BusinessAssistant_Release/releases/latest/download/Business-Assistant.dmg"><img src="assets/download.svg" width="260" alt="Download for Mac"></a>

<sub>Apple silicon · macOS 12 or later · updates itself · <a href="https://github.com/AdrienVillez/BusinessAssistant_Release/releases">all versions</a></sub>

<br>

<img src="screenshots/2-activity.jpg" width="880" alt="The Business Assistant dashboard">

</div>

## What it does

- **Finds upcoming events** near you and reads their pages to see who organizes them
- **Drafts outreach emails** that you copy and send yourself
- **Keeps track** of events, leads and contacts, with calendar files
- **Drafts social posts** and keeps an eye on competitors
- **Works overnight** if you switch that on

It never sends, posts, replies or buys anything.

## A closer look

<table>
<tr>
<td width="50%"><img src="screenshots/1-welcome.jpg" alt="The welcome screen"><br><sub><b>A short welcome</b> sets up your business</sub></td>
<td width="50%"><img src="screenshots/3-events.jpg" alt="The events list"><br><sub><b>Events</b> with dates, places and sizes where they are published</sub></td>
</tr>
<tr>
<td width="50%"><img src="screenshots/4-email-draft.jpg" alt="An email draft"><br><sub><b>Drafts</b> wait for your decision</sub></td>
<td width="50%"><img src="screenshots/5-sphere-styles.jpg" alt="Animation styles in Settings"><br><sub><b>Make it yours</b> with seven animation styles</sub></td>
</tr>
</table>

<sub>All names, events and addresses in the screenshots are invented sample data.</sub>

## Install

1. [**Download Business Assistant**](https://github.com/AdrienVillez/BusinessAssistant_Release/releases/latest/download/Business-Assistant.dmg).
2. Open the file and drag **Business Assistant** to Applications.
3. Open the app. macOS blocks it the first time, because it is not signed with a paid Apple certificate. Go to **System Settings > Privacy & Security** and choose **Open Anyway** ([Apple's instructions](https://support.apple.com/en-us/102445)).
4. Follow the welcome screens: your business, then [Ollama](https://ollama.com/download) (free), then the AI model (about 18 GB, downloaded once).

### Your first events

Add a search key in **Settings**, switch that service on, then press **Find New Events**. Several search services have a free allowance. A first search can take several hours, so keep the Mac plugged in and awake; events appear as it goes.

## What you need

| | |
|---|---|
| **Mac** | Apple silicon (M1 or later) |
| **macOS** | 12 or later; 14 or later to read pages that only appear after scripts run. Tested so far on macOS 27 only |
| **Memory** | 32 GB for the tested models. Smaller models are offered for 8 and 16 GB Macs but are untried |
| **Disk space** | About 20 GB free for the model |

## Your data

The AI runs on your Mac, and your business details and results are saved there. What leaves your Mac:

- searches, sent only to the search services you switch on
- ordinary visits to the web pages it reads
- a daily check here for a newer version
- a little usage data to find bugs, once you have pressed OK on the notice in the app: see [Privacy](PRIVACY.md)

## Updates

The app looks for a new version once a day and downloads it in the background. Press **Restart to update**, or let it restart by itself once the window has been closed for a while. To look right away, open **Settings** and press **Check now**. You do not need to download the app again.

## Good to know

- To have it open by itself after restarting your Mac, switch on Settings > **Open at login**. Otherwise open the app once so overnight work can run.
- It keeps working in the background after you close the window. If you remove the app, restart your Mac to stop it.
- Online AI models in place of Ollama are not available yet.
