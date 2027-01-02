# Rust’d Browser

[![Version](https://img.shields.io/badge/version-0.2.4-8a3d1f)](https://github.com/Sputed/rusted-browser/releases)
[![Windows](https://img.shields.io/badge/platform-Windows%2064--bit-0078d4)](https://github.com/Sputed/rusted-browser/releases)
[![Rust](https://img.shields.io/badge/built%20with-Rust-000000?logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![WebView2](https://img.shields.io/badge/engine-WebView2-0f7b6c)](https://developer.microsoft.com/microsoft-edge/webview2/)
[![Downloads](https://img.shields.io/github/downloads/Sputed/rusted-browser/total)](https://github.com/Sputed/rusted-browser/releases)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/Kv9yhkYPnn)
[![License](https://img.shields.io/badge/License-MIT-blue)](https://github.com/Sputed/rusted-browser/blob/main/LICENSE)

(A small issue, in Rust://about it tells the version is v0. 2. 0, when it's v0. 2. 1! In v0. 2. 1 Tag: v021

A small Windows web browser written in Rust, published by Sputed Inc. Version 0.2.4.

Website: <https://sputed.github.io/rusted-browser/>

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
| `rust://3d` | 3D model viewer |
| `rust://sites` | Make your own `rustc://name` pages |
| `rust://notes` | Notes |
| `rust://bookmarks` | Bookmarks |
| `rust://apps` | Connected apps |
| `rust://ai` | Gemini chat, using your own API key |
| `rust://offline` | No Wi-Fi page and game |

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

## Keyboard shortcuts

| Keys | Action |
|---|---|
| Ctrl+T / Ctrl+W | New tab / close tab |
| Ctrl+Shift+T | Reopen closed tab |
| Ctrl+Tab | Next tab |
| Ctrl+L | Address bar |
| Ctrl+H / Ctrl+J | History / downloads |
| Ctrl+D | Bookmark page |
| Ctrl+O | Open a file |

## Rust’d OAuth

Apps on the same PC can use “Sign in with Rust’d”. Turn it on in `rust://settings` and sign in at `rust://account`. It is off each time the browser starts.

It is OAuth 2.0 authorization code flow with PKCE (`S256`). No client secret or registration is needed.

| Endpoint | Use |
|---|---|
| `GET http://127.0.0.1:8643/authorize` | `response_type=code`, `client_id`, `redirect_uri`, `state`, `code_challenge`, `code_challenge_method=S256` |
| `POST http://127.0.0.1:8643/token` | `grant_type=authorization_code`, `client_id`, `code`, `redirect_uri`, `code_verifier` |
| `GET http://127.0.0.1:8643/userinfo` | Header `Authorization: Bearer <access_token>` |

Python apps can use the ready-made kit: put `rustd_signin.py` beside your code, then call `sign_in("Your App")`.

`redirect_uri` must be `http://127.0.0.1:<port>/...` or `http://localhost:<port>/...`. Your app must check that `state` matches. Email addresses are not verified, and this is not OpenID Connect.

## Music

“First take” © One Xavier Perlado. Owned by Sputed Inc.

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

