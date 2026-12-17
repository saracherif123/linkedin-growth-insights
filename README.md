# LinkedIn Growth Insights

A free, private year-in-review for your LinkedIn account. Drop in your LinkedIn data export and get a detailed report on how your presence has grown since you joined.

Everything runs in your browser. Your file is never uploaded or saved anywhere.

## What you get

- **Network growth**: total connections month by month since you joined
- **Posting rhythm**: posts per month alongside new connections per month
- **Year by year**: posts, average post length, new connections, comments and reactions for each year
- **Your topics**: what you post about each year (AI and tech, data, career, learning, events, business, sustainability, community, milestones)
- **When you post**: posts by weekday and hour
- **Who reaches out**: connection requests you received vs sent
- **How LinkedIn rates you**: the inferred credibility and notability scores LinkedIn includes in your export, first reading vs latest
- **Topics LinkedIn links you to**: your top knowledge topics according to LinkedIn
- **Where your connections work**: top companies in your network
- **How you engage**: reactions you gave, by type
- **Your posts**: a searchable list of every post with its opening line, themes and word count
- **Automatic findings**: up to 10 plain-language insights, such as your strongest growth year, your posting consistency and whether posting months grow your network faster, with a button to copy them

## How to get your LinkedIn export

1. On a computer, open LinkedIn and click **Me**, then **Settings & Privacy**.
2. Go to **Data privacy**, then **Get a copy of your data**.
3. Select the **larger data archive** and click **Request archive**.
4. Wait for LinkedIn's second email (it can take up to 24 hours) and download the zip.

## How to use it

1. Open the tool.
2. Drop in the zip, the unzipped folder, or the CSV files from it.
3. Read your report.

No export yet? Click **See a sample report** to see how it works.

## Privacy

The tool is a single HTML page. Your export is read and analysed locally in your browser with JavaScript. Nothing is sent to a server, stored, or tracked. You can check this yourself: the full source is in `index.html`.

## Limitations

LinkedIn's data export does not include follower counts, impressions, or reactions received on your posts. The report reads your growth from your network, inbound requests, your own activity, and LinkedIn's inferred scores. For follower history, use LinkedIn's own analytics: **Analytics**, then **Followers**, then **Export**.

Topics are matched by keywords, so treat theme counts as a guide. Posting times are shown in UTC, as LinkedIn records them.

## Run it yourself

No build step and no dependencies to install. Download `index.html` and open it in a browser, or host it anywhere that serves static files.

To host it on GitHub Pages:

1. Fork or copy this repository.
2. Go to **Settings**, then **Pages**.
3. Under **Source**, choose the `main` branch and the root folder, then save.

## Built with

- Plain HTML, CSS and JavaScript
- [JSZip](https://stuk.github.io/jszip/) to read the export zip
- [Papa Parse](https://www.papaparse.com/) to parse the CSV files

## Author

Built by **Sara Saad, MSc**, AI consultant. Sharing what I learn along the way.

Feedback and ideas are welcome. Open an issue or reach out on LinkedIn.
