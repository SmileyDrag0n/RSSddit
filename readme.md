<!-- # RSSddit
 -->
![Title](img/header.png)

[![License](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-important)](https://creativecommons.org/licenses/by-nc-sa/4.0/) [![GitHub release (latest by date including pre-releases)](https://img.shields.io/github/v/release/SmileyDrag0n/RSSddit?include_prereleases)](https://github.com/SmileyDrag0n/RSSddit/releases) [![GitHub issues by-label](https://img.shields.io/github/issues/SmileyDrag0n/RSSddit/bug)](https://github.com/SmileyDrag0n/RSSddit/issues?q=is%3Aissue+is%3Aopen+label%3Abug) [![GitHub commits since latest release (by date including pre-releases)](https://img.shields.io/github/commits-since/SmileyDrag0n/RSSddit/latest?include_prereleases)](https://github.com/SmileyDrag0n/RSSddit/commits)

This is a simple and minimalistic Rainmeter skin with Reddit RSS feed, Karma meter, Twitch live and some add-ons

>[!CAUTION]
>**RSSddit is discontinued.**
>
>In November 2026 Reddit shut down its RSS feeds, including private ones, and offered no replacement. This skin was built entirely around those feeds, so there is nothing left for it to read.
>
>**Why not just fix it?**
>- **It's not a format change.** The feeds are gone, so a new parser wouldn't help.
>- **The `.json` pages now require a login**, which Rainmeter's WebParser doesn't support. The Karma meter relied on one of these pages too.
>- **The API is closing.** Reddit stopped accepting new access requests on October 31, 2026, and public access ends in March 2027.
>- **Scraping or using login cookies** would be fragile and could get your account blocked.
>
>The Twitch Live panel doesn't depend on Reddit, so this change doesn't affect it. It will be moved to the project of its own.
>
>*It may be possible that I'll rewrite the RSS using WebView2 plugin, but it will be unofficial way of reading feeds and will require login. For now, I don't have time to work on this.*
>
>The code stays here for anyone who finds it useful. I may come back to the idea in a different form someday. Thanks to everyone who used it, and especially to [@hiimkir](https://github.com/hiimkir) for all the testing!

## Features

- Clean-looking Karma meter
- RSS feed with easy navigation to posts and subs
- Twitch Live panel that shows top 4 active streamers from your follow list
- Dark and light mode support through user actions in Rainmeter
- All settings can be tweaked via one user-friendly settings skin by right-clicking on any skin and choosing **Settings**
- Even more on the way!

## Installation

- Download [latest version](https://github.com/SmileyDrag0n/RSSddit/releases)
- Install the downloaded **.rmskin** file
- By default, setting will open. Change all neccesary parameters to your liking there. More about each setting you can find [here](https://github.com/SmileyDrag0n/RSSddit#settings-and-variables)
- You're all set!

## Authorizing in Twitch Live panel

- If you haven't entered the OAuth token, or it has expired, Live panel will ask you to generate a new one
- In the opened skin, click **Get token** button
- Authorize on the Twitch website
- After authorization, you will be redirected to unresponding localhost. **This is completely normal.** Copy your newly generated token after *&access_token=* from the URL field of your browser, it should look like this:

```url
localost:3000/&access_token=COPYME&scope=user...
```

- Paste the token (COPYME in the example above) into corresponding field in the skin and **press enter**
- Click **Log in**
- If you've done everything correctly, Twitch Live panel will now show active streamers

## Settings and variables

All settings can be accessed through each skin's context menu (Right-click on the skin -> Settings), or via new **user-friendly** GUI skin! It is loaded as a default skin when installing the suite.

### Settings file variables

**Username** - change to your Reddit username

**URL** - set this to your custom Reddit feed you wish to pull RSS data from

**OAuth** - set this to your Twitch API token. More on how to generate it [here](https://github.com/SmileyDrag0n/RSSddit#authorizing-in-twitch-live-panel)

**URLSingle** - set this to your custom image-only feed for RSS-Single skin (currently in development)

**Font** - changes feed font

**EntrySpacing** - changes vertical spacing between entries

**LineSpacing** - changes sub name and title spacing from vertical line

## Reddit RSS tips and tricks

Written by [@hiimkir](https://github.com/hiimkir)

- 'www.' in URL is optional
- Add 'old.' to your RSS URL for your links to open in classsic reddit
- 'https://' is requred for rss to work

### Public feeds

- Just add .rss to ***almost*** any reddit page url
- Doesn't matter if it's '.rss' or '/.rss' unless it's front page
- Search results don't work for some reason ([#23](https://github.com/SmileyDrag0n/RSSddit/issues/23))
- Only **posts** will be displayed in widget, so no point in trying to use comment-only feeds (may be fixed)
- **Every** reddit page under this criteria should work, if it doesn't then consider [creating an issue](https://github.com/SmileyDrag0n/RSSddit/issues)
- r/pan, settings and wikis **obviously** won't work

### Private feeds

- Obtainable [here](https://reddit.com/prefs/feeds/)
- Private subreddits and multifeeds won't work

## Special thanks

**[@hiimkir](https://github.com/hiimkir)** - sigmatester
