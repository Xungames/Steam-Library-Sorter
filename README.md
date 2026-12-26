<p align="center"><img src="images/logo.svg" alt="" width="110"></p>

<h1 align="center">Steam Library Sorter</h1>

<p align="center">A free Windows tool that sorts your Steam library into clear categories, by genre. Steam calls them “collections”.</p>

![Home page: games to categorize, library figures, current free offers and genres](images/home.png)

## Download

**[Download the latest version](https://github.com/Xungames/Steam-Library-Sorter/releases/latest)**: take `Steam-Library-Sorter.exe`, then open it. There is nothing to install.

The first time, Windows may show a blue “Windows protected your PC” window: the app is new and not signed with a paid certificate. If you downloaded the file from this page, click “More info”, then “Run anyway”.

## What it does

- **Suggests a category for each game**, based on its Steam tags and on the categories you already have.
- **Shows how sure it is.** You keep each suggestion or change it.
- **Lets you choose how to organize your games.** Two separate choices, which you can combine as you like:
  - the style: “With subcategories”, where numbers set the order and imitate subcategories, which Steam does not have, or “Without subcategories”, in alphabetical order with no numbers;
  - where each game goes: “In a single category”, where it fits best, or “In several categories”, up to three main genres.
- **Finds games that may be misplaced**, and categories full enough to be split.
- **Shows your library at a glance**: play time, installed games, highly rated games you never played, and purchases per year, valued at current store prices, not at what you paid.
- **Opens the full list behind the home page charts.** Click a magnifier to sort and search the games. For installed games, it also shows the space each one takes and, if you have several Steam library folders, which one it is in.
- **Lists paid games and DLC that are free to keep for a limited time**, with the time left, straight from the Steam store. You can turn this off in the settings.
- **Lets you undo.** Your categories are backed up before every change. In the settings, you can delete the saved states you no longer need, except the original one. Once a saved state is deleted, the layout applied right after it, and anything done before, can no longer be undone.
- **Follows the Steam account that is signed in.** If several accounts use the same PC, each one keeps its own backups, history and corrections.
- **Tells you when a new version is out.** Click “Update” on the home page: the app downloads the new version from here, checks that it is the published file, installs it and reopens. No update is downloaded until you click, and you can turn this notice off in the settings.

Nothing changes in Steam until you confirm. Your dynamic collections and favorites are left alone.

## Screenshots

**Follow the steps, the first time**

![Help tab, “Getting started” panel: the eight steps in order, each one showing where to go and whether Steam changes](images/help.png)

**See your library at a glance**

![Bottom of the home page: games bought per year and their current store value, recent games, largest installed games, time spent and studios](images/home-more.png)

**Open the full list**

![Window listing the installed games with their size, time played, last played date and location](images/details.png)

**Review the suggestions**

![List of games with a suggested category and a confidence level](images/to-sort.png)

**Choose how to organize your games, then compare**

![“Preview” panel: choice of style and of one or several categories for each game, above three columns side by side: your categories, your categories plus new ones, and categories rebuilt from scratch](images/simulation.png)

**Adjust the order and the names**

![“Adjust and apply” panel: category list next to “Result in Steam”](images/organization.png)

*The screenshots show a sample library.*

## What you need

- Windows 10 or 11, 64-bit
- Steam, installed and signed in

The tool is available in twelve languages: English, French, German, Spanish, Brazilian Portuguese, Italian, Polish, Russian, Turkish, Simplified Chinese, Japanese and Korean. If you use a language other than English, a setting lets you keep the category names in English.

## Good to know

- **Steam restarts in developer mode** when you set the “Changes in Steam” switch to “Allowed”. It is the only mode in which the tool can change your categories. Close your games first, then set the switch back to “Blocked” when you are done. If you forget, the app asks what to do when you quit and remembers your answer. You can change it in the settings.
- **Your library stays on your PC.** No password or API key is needed. The tool contacts only two services:
  - Steam, for images, store pages, prices, free offers and missing genres. It sends game numbers or titles, your language, and a country for prices and offers, never your account.
  - GitHub, to check for a new version, and to download it when you click “Update”. It sends nothing about your Steam account or your games.

## A problem or an idea?

[Open an issue](https://github.com/Xungames/Steam-Library-Sorter/issues) and say what you were doing, what happened, and which version you use (it is shown next to the title). When an unexpected error appears, “Report this problem” prepares a text with these details: read it, add what you were doing, then paste it into the issue. Issues are public, and you need a free GitHub account to post. You can also report a translation mistake: tell us the language, the text you see and what it should say. English and French are both welcome.

## Support

Steam Library Sorter is developed by [Xunga](https://steamcommunity.com/id/xungames/). If you like it, you can support it on [Ko-fi](https://ko-fi.com/xungames).

---

© 2026 Xungames. All rights reserved. The source code is not published.<br>
Independent tool, not affiliated with Valve. Steam is a trademark of Valve Corporation. Game images belong to their respective owners.
