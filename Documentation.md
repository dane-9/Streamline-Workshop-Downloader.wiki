## Table of Contents

- [Installation](#installation)
- [User Interface Overview](#user-interface-overview)
- [Basic Usage](#basic-usage)
  - [Adding Mods to Queue](#adding-mods-to-queue)
  - [Downloading Mods](#downloading-mods)
  - [Managing Downloaded Content](#managing-downloaded-content)
- [Other Features](#other-features)
  - [Steam Accounts](#steam-accounts)
  - [AppID Management](#appid-management)
  - [Queue Management](#queue-management)
  - [Download Providers](#download-providers)
  - [Settings and Customization](#settings-and-customization)
- [FAQ](#faq)

---

## Installation

1. **Download the Executable OR Source Code**

   - Download the latest version of `Streamline.exe` from the [Releases](https://github.com/dane-9/Streamline-Workshop-Downloader/releases) page.
   
   **OR**
   
   - Download the `Source Code (zip)` and use the Virtual Environment setup from the [Releases](https://github.com/dane-9/Streamline-Workshop-Downloader/releases) page.

2. **Extract the Files**

   - Extract the contents of the downloaded `.zip` file to your desired installation directory.
   - Launch the `Run Setup.bat` file.

---

## User Interface Overview

The main interface consists of several key areas:

### Top Bar
- **Settings** button
- **Steam Accounts** button
- **AppIDs** button
- Steam account selection dropdown

### Input Area
- URL/ID input field
- **Download** button
- **Add to Queue** button

### Queue Management
- Search bar with regex and case sensitivity options
- Import/Export queue buttons
- Queue display showing **Game**, **Mod ID**, **Mod Name**, **Status**, and **Provider**

### Action Buttons
- **Start Download / Cancel Download**
- **Open Downloads Folder**

### Logs Area
- Displays operation logs and status updates

### Provider Selection
- **Queue Entire Workshop** button
- Download Provider dropdown (Default, SteamCMD, SteamWebAPI)

---

## Basic Usage

### Adding Mods to Queue

There are multiple ways to add mods to the download queue:

- **Individual Mods:**
  - Paste a Steam Workshop mod URL or ID into the input field.
  - Click **"Add to Queue"** (or **"Download"** to add and immediately start downloading).

- **Collections:**
  - Paste a Steam Workshop collection URL or ID into the input field.
  - Click **"Add to Queue"** (all mods in the collection will be added).

- **Entire Workshop:**
  - Click **"Queue Entire Workshop"**.
  - Enter the AppID of the game.
  - All workshop items for that game will be added to the queue.

- **Clipboard Detection:**
  - When enabled in settings, the application will detect Steam Workshop URLs in your clipboard.
  - Optionally, it can automatically add detected URLs to the queue.

### Downloading Mods

1. Add mods to the queue using any of the methods above.
2. Click **"Start Download"** to begin processing the queue.
3. The application will download mods in batches based on your settings.
4. Progress and status updates appear in the logs area and in the Status column.
5. Click **"Cancel Download"** to stop the current download process.

### Managing Downloaded Content

- Click **"Open Downloads Folder"** to access your downloaded content.
- Downloads are organized in the following structure:
  - `Downloads/SteamCMD/{AppID}/{ModName or ModID}/` for SteamCMD downloads
  - `Downloads/SteamWebAPI/` for SteamWebAPI downloads
- You can also open specific mod folders by selecting a mod in the queue and clicking **"Open Downloads Folder"**.

---

## Other Features

### Steam Accounts

Streamline supports logging in with Steam accounts to access restricted workshop content:

- Click the **Steam Accounts** button in the top bar.
- Click **"Add Steam Account"**.
- Enter your Steam username.
- SteamCMD will launch in a separate window and prompt for your password(the password won't visibly be shown when typing it).
- After successfully logging in, the account will be added to the dropdown.
- Select the account from the dropdown to use it for downloads.

**Notes:**
- Your Steam credentials are managed through SteamCMD and ***Passwords are not stored by Streamline.***
- Use the **"Anonymous"** option for publicly available content found at [SteamDB](https://steamdb.info/sub/17906/apps).

### AppID Management

Workshop content is organized by game AppIDs. Streamline includes an AppID database:

- Click the **"AppIDs"** button to update the database.
- Select the types of applications to include (Games, Applications, Tools).
- The application will download and extract the required components if needed.
- It will then scrape SteamDB for the latest AppIDs supported by anonymous account.

**Manual AppID Override:**
- Right-click on a mod in the queue.
- Select **"Override AppID"**.
- Enter the correct AppID.
- The mod's game information will be updated.

### Queue Management

The queue system offers several management features:

**Search and Filter:**
- Use the search bar to find specific mods.
- Toggle regex for advanced pattern matching.
- Toggle case sensitivity for precise searches.

**Import/Export:**
- Export your queue to a text file for backup.
- Import previously exported queues.

**Item Management:**
- Right-click on items for additional options:
  - Move to Top/Bottom/Up/Down
  - Override AppID
  - Change Provider
  - Reset Status
  - Remove

**Multi-selection:**
- Select multiple items with Ctrl+Click or Shift+Click.
- Perform operations on multiple mods at once.

### Download Providers

Streamline supports two download methods:

- **SteamCMD:**
  - Uses the official Steam Command-Line tool.
  - Works for all games that officially support the Workshop (most require an account).
  - Can access restricted content with Steam login.

- **SteamWebAPI:**
  - Uses Steam's Web API to directly download files.
  - Works for some games that SteamCMD does not support using an anonymous account.

- **Default Mode:**
  - Automatically selects the appropriate provider based on the game and support for anonymous account.

### Settings and Customization

Access settings by clicking the gear icon in the top bar.

**Appearance:**
- **Theme:** Choose between Dark, Light, or create custom themes by placing them in the "Themes" folder.
- **Logo Style:** Light, Dark, or Darker.
- Show/hide various UI elements (menu bar, download button, search bar, etc.).

**Download Options:**
- **Batch Size:** Number of mods to download in each batch (1-100).
- **Keep Downloaded Mods in Queue:** Toggle whether to remove mods after download.
- **Use Mod Name for Folder:** Use readable names instead of IDs for download folders.

**Tools:**
- **Auto-detect URLs from Clipboard:** Automatically detect Workshop URLs.
- **Auto-add detected URLs to Queue:** Automatically add detected URLs to the queue.

---

## FAQ

**Q: Do I need to own the game to download its Workshop content?**  
**A:** For some games, you can download Workshop content without owning the game using the SteamCMD provider with an anonymous login, or SteamWebAPI provider. However, the majority of games requires ownership.

**SteamCMD vs. SteamWebAPI: When to Use Each**

Introduction: SteamCMD is the default and will work for all games found here: https://steamdb.info/sub/17906/apps/ using the *anonymous* login. If games are not found in that list, the application defaults to SteamWebAPI, however this does not mean that it will work as the SteamWebAPI has a ton of restrictions. SteamCMD however, will work for most steam games *if you own them on an account* and log in using said account. 

- **SteamCMD:**
  - **When Anonymous Login Works:** Some games allow mods to be downloaded without verifying game ownership. For example, games like *Kenshi* have enabled anonymous downloads so even non-Steam users can access mod content.
  - **When Login Is Required:** Many games restrict Workshop content to verified owners, so you'll need to log in with a Steam account that owns the game.
  - **Advantages:** More reliable downloads, handles large files better, Works for most Steam games.
  - **Limitations:** Some games block SteamCMD access entirely and it requires more disk space during the download process.

- **SteamWebAPI:**
  - **Advantages:** More direct download process, doesn’t require temporary storage space, and works for some games that SteamCMD does not work for at all.
  - **Limitations:** Works for a small amount of games, has File size restrictions, most files will be inaccessible to download, and it cannot access age-restricted content at all.

**Neither Method Is Perfect**, and some Workshop content cannot be downloaded by either method due to publisher restrictions.

**Best Practice:**  
Try the Default provider first, which will select the appropriate method based on the game's AppID. If that fails, try the other provider manually. For games you own, logging in with your Steam account via SteamCMD is highly recommended.

**Q: How do I download an entire collection?**  
**A:** Simply paste the collection URL into the input field and click **"Add to Queue"**. All mods in the collection will be added.

**Q: How do I report an issue or request a feature?**  
**A:** Click on **"Help"** in the menu bar, then **"Report Issue..."** to open the GitHub issues page.

**Q: Where are my downloaded mods stored?**  
**A:** Mods are stored in the **"Downloads"** folder in the application directory, organized by provider and then game AppID.

**Q: Can I use Streamline on macOS or Linux?**  
**A:** Streamline is designed for Windows 11. Some features may not work properly on other operating systems. One person has reported it working on Linux, but your mileage may vary. MacOS is not supported.

**Q: Do I need to install SteamCMD separately?**  
**A:** No, Streamline downloads and manages SteamCMD automatically.
