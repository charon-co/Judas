<p align="center">
  <img src="logo.png" alt="Judas" width="140" />
</p>

<h1 align="center">Judas</h1>

<p align="center">
  Lightweight Windows desktop utility for Steam session tickets, environment diagnostics, and community sharing.
</p>

---

## Download

Grab the latest **`Judas.exe`** from the [Releases](https://github.com/charon-co/Judas/releases/latest) page.

## Requirements

- **OS:** Windows 10 or Windows 11 (64-bit)
- **Client:** Steam desktop client installed
- **Runtime:** Microsoft Edge WebView2 Runtime *(pre-installed on Windows 11; Judas offers automatic one-click setup on Windows 10 if missing)*

---

## How to Use

### 1. Launch & Runtime Setup
1. Download and open **`Judas.exe`**.
2. On the **Initialize Workspace** screen, click **Steam Framework**.
3. Open the **Runtime** tab and make sure your runtime status shows **Active** (if prompted, click **Install / Repair** once; Windows may ask for administrator permission).

### 2. Apply a Session Code (`Activate` tab)
1. Make sure **Steam** is open and signed in.
2. Paste your **6-character code** into the **Activate** tab (or click a `judas://` link to auto-fill it).
3. Click **Apply** and wait for confirmation before launching your game.
   - *Codes are single-use and valid for 30 minutes.*

### 3. Verify Your Setup (`Verify` tab)
1. Enter the **Steam AppID** of the game you want to check.
2. Click **Run validation** — Judas checks your Steam state, runtime, depots, and local files.
3. Once all checks pass, you receive a verification code (**`JV-XXXXXX`** / **`J-XXXXXX`**) used to open support tickets or post on the Community Board.

### 4. Generate a Code (`Generate` tab)
You can generate a shareable 6-character code using either:
- **Active Steam:** Keep Steam open and signed into an account that owns the AppID, enter the AppID, and click **Generate code**.
- **Steam Account Login:** Enter your Steam username & password (+ Steam Guard / 2FA if enabled). Keep **Remember session** checked to save your encrypted session locally for future use, or click **Login & Scan Games** to list owned titles.

### 5. Community Requests (`Requests` tab)
- **Post a request:** Run a passing check in the **Verify** tab first, then enter the **Steam AppID**, your **`JV-XXXXXX`** Verify code, and your name/tag, and click **Post Request**. Keep Judas open so your status stays **Online now**.
- **Share a code:** Click **Share Code** on any online request using either **Active Steam** or **Steam Login** (use **Login & Save** to store a session in one click).

### 6. Contribute & Certificates (`Donate` tab)
- Share an eligible Steam account with the community pool (**your password is never stored** — only a session token is used).
- After contributing, download your **Certificate of Contribution** (`CERT-XXXXXX`) to verify your contribution in Discord.

### 7. Background Tray & Auto-Serve (`Settings` tab)
- **Boot on Startup:** Starts Judas hidden in the Windows system tray when your PC turns on (double-click the tray icon to open, right-click to exit).
- **Auto-Serve Requests:** Polls online community requests in the background and automatically shares a code if your Active Steam or saved Steam Login owns the game, up to your chosen **Daily cap**.

---

## Star History

<a href="https://www.star-history.com/#charon-co/Judas&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=charon-co/Judas&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=charon-co/Judas&type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=charon-co/Judas&type=Date" />
  </picture>
</a>
