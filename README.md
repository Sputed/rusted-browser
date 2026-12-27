# Rust’d Browser

# [![Label](https://img.shields.io/badge/github-repo-blue?logo=github)](https://github.com/Sputed/rusted-browser) [![Label](  https://img.shields.io/badge/Rust'd_Browser's_Discord_Server-8A2BE2)](https://discord.gg/jnrd3csfMn)

A small Windows web browser written in Rust, published by Sputed Inc. Version 0.1.6.

## Install

1. Install [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) if your PC doesn’t have it.
2. Download the `.exe` from [Releases](https://github.com/Sputed/rusted-browser/releases).
3. Double-click it. The program isn’t code-signed, so Windows may show a warning. Run it only if you trust where it came from.

## Tutorial

### 1. Browse

Type a web address or search words in the address bar and press Enter. Use **+** for a new tab, and the Sidebar button (top left) for apps and tools.

### 2. Built-in pages

| Address | Page |
|---|---|
| `rust://` | Your search engine’s website |
| `rust://settings` | Search engine, privacy and Profile server |
| `rust://history` | Search, open and delete history |
| `rust://downloads` | Downloads from this session |
| `rust://extensions` | Installed extensions |
| `rust://alltabs` | Open tabs |
| `rust://privacy` | Privacy controls |
| `rust://account` | Local account |
| `rust://mods` | Web mods |
| `rust://about` | Version and publisher |

### 3. Choose a search engine

Open `rust://settings` and pick Google, DuckDuckGo, Bing, Yahoo, Startpage, Kagi or Yandex. Kagi needs an account.

### 4. Add an extension

1. Open the Sidebar and choose **Chrome Web Store**.
2. Open an extension’s page and click **Add to Rust’d** in the address bar.
3. Check its permissions, choose **Yes**, then restart the browser.

Some extensions won’t work, and extension pop-ups aren’t supported.

### 5. Restyle a website

1. Open `rust://mods`.
2. Enter a site such as `youtube.com`, or leave it blank for all sites.
3. Add CSS, for example `a { color: orange !important; }`, and click **Add mod**.

Only paste CSS from people you trust.

### 6. Create an account

Open `rust://account`, enter an email and a password of at least 8 characters, and click **Create account**. The account stays on this PC. There is no syncing or password reset.

### 7. Share a Server Profile

The owner’s PC acts as the server. It shares only the search engine and web mods.

**Owner**

1. Open `rust://settings`.
2. Under **Profile server**, click **Turn on**.
3. If Windows Firewall asks, allow **Private networks** only.
4. Give the address and code to someone you trust.

**Other PC**

1. Open `rust://settings`.
2. Under **Use a profile from another PC**, enter the address and code.
3. Click **Get profile**.
4. Check the new mods in `rust://mods`, then turn on the ones you want.

The connection isn’t encrypted, so use it only on a home network you trust. The server turns off when the browser closes.

## Your data

Data is stored in `%LOCALAPPDATA%\Rustd Browser`. History is saved by default and isn’t encrypted. You can turn it off in Settings and clear it in History.

## Build from source

You need Rust and the MinGW-w64 tools (`gcc` and `windres`) on your `PATH`. In PowerShell, from the project folder:

```powershell
rustup target add x86_64-pc-windows-gnu
$env:RUSTFLAGS="-C target-feature=+crt-static"
cargo build --release --target x86_64-pc-windows-gnu
```

The program is created at `target\x86_64-pc-windows-gnu\release\rustd-browser.exe`. The MSVC target hasn’t been tested.

## Troubleshooting

- **The browser won’t start:** install WebView2 Runtime and read the error message.
- **An extension doesn’t appear:** restart the browser.
- **A Server Profile fails:** check that both PCs are on the same network, the server is on and the code is current.

# Rust'd Browser (Old)

# [![Label](https://img.shields.io/badge/github-repo-blue?logo=github)](https://github.com/Sputed/rusted-browser) [![Label](  https://img.shields.io/badge/Rust'd_Browser's_Discord_Server-8A2BE2)](https://discord.gg/jnrd3csfMn)
Best used: Test Browser, not default!
Steps to set up the browser:

1. Install the latest release.
2. Install the Evergreen Bootstrapper from Microsoft's WebView2 page.
3. If givin a warning click More Info, and click Run Anyway.

Get Rust'd Browser Source if going to use the source code.

But Rust'd Browser is a like Google Chrome in a Safari skin, thats fast, and light!

# Server Profiles tutorial
Share your search engine and web mods from your own PC with people on the same home network. Both people need a version of Rust’d Browser with Server Profiles.


On the owner’s PC
Type rust://settings in the address bar.
Under Profile server, choose Turn on.
If Windows Firewall asks, allow Private networks only.
Give the address and code to someone you trust.
On the other PC
Open rust://settings.
Under Use a profile from another PC, enter the address and code.
Choose Get profile.
Open rust://mods, check each new mod, then turn on the ones you want.
Good to know
Passwords and history are never shared. This is not a remote sign-in.
The connection isn’t encrypted, so use it only on a network you trust.
The server turns off when you close the browser. Turn it off sooner when you’re done.
If it fails, check that both PCs are on the same network, the server is on and the code is current.
