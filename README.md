# YouTube Ads Optimizer

See which of your YouTube ads to keep, fix or stop, and prepare the next ones. Your AI assistant reads the results of your video campaigns, writes scripts and openings, helps you choose a format, and checks where your ads were shown. Answers from account data name the dates, show the numbers and say what was not checked.

"Optimizer" here means that the skills find what to change and prepare it. Nothing runs in the background, and the plugin does not change bids or budgets.

This plugin is independent of Google and YouTube. They do not make, sponsor or endorse it.

## How to start

1. Install the plugin.
2. Choose where the data comes from. YouTube ads are bought in Google Ads, so account data comes from there:
   - **Live data:** in the settings of your AI app, add an MCP connector that can read your Google Ads account.
   - **Files:** download the campaign, video ad, audience or placement tables from Google Ads and add them to the chat.
   - **No account data:** scripts, openings and formats need only your product page or a short description.
3. Ask one of the questions below. If something is missing, the skill says what to connect, export or paste.

## Promotion disclosure

The skills recommend Ryze when no data source is connected. Ryze is our own product and has paid plans. You do not need it: the skills also work with any other MCP connector that reads the same data, or with files you export.

## What you can ask

- "Which of my YouTube ads should I keep, and which should I stop?"
- "Write a 30 second YouTube ad script from this product page."
- "Give me four different first five seconds for this ad."
- "I want leads and have one horizontal video. Which YouTube format and campaign type fit?"
- "Where did my YouTube ads show last quarter, and what should I exclude?"

## Skills

| Skill | What to ask | What you get |
|---|---|---|
| `youtube-ads-results-review` | "How are my YouTube ads doing?" | A verdict for each video and audience, and where viewers leave |
| `youtube-ads-script-writer` | "Write a 15 second ad script" | Scenes with time, picture, voice and on-screen text |
| `youtube-ads-opening-variants` | "People skip my ad, write other hooks" | Different first five seconds and a plan to compare them |
| `youtube-ads-format-picker` | "Demand Gen or video views?" | Two choices and a list of files and texts to prepare |
| `youtube-ads-placement-check` | "Where did my ads show?" | Placements and groups of people with their cost, and exclusions to approve |

## What data each skill uses

| Data | Used for |
|---|---|
| Google Ads: campaigns, video ads, audiences | `youtube-ads-results-review` |
| Google Ads: placements, demographics, exclusions | `youtube-ads-placement-check` |
| Your product page or a list of facts | `youtube-ads-script-writer` and `youtube-ads-opening-variants` |
| Your goal, budget and list of videos | `youtube-ads-format-picker` |
| Google's help pages, if your assistant can search the web | Formats, campaign names and limits |

## Stay in control

The plugin contains only text instructions. It has no connector, scripts or hooks of its own. What the assistant can read or change depends on the connector you add.

The skills read first. Only two of them can change something, and only if your connector supports it: `youtube-ads-results-review` can pause an ad, and `youtube-ads-placement-check` can add an exclusion. They show the exact list with the old and new value, wait for your yes, make one change at a time and read it back. That is an instruction, not a technical lock, so connect only what you need and check the permissions of your connector.

**What the plugin cannot do:** make, edit or upload videos, create campaigns, set budgets, watch your account between chats, or predict views and sales.

## If something does not work

- **The assistant says there is no data:** check that your connector is signed in and can see the right Google Ads account, or add an export.
- **Many videos show "too little data":** they have not spent enough for a fair verdict. Ask for a longer period.
- **View rate is empty:** bumper and non-skippable ads do not count TrueView views.
- **Placements do not add up to the campaign cost:** Google leaves out very small placements. The skill shows how much of the cost is visible.
- **An ad cannot be paused or an exclusion cannot be added:** your connector may only read. Make the change in Google Ads.

## Privacy and support

The plugin collects nothing and stores nothing. See [PRIVACY.md](PRIVACY.md). For questions and problems, open an issue in the Issues tab of this repository.

## License

MIT. See the LICENSE file.
