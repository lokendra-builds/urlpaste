<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-wordmark-dark.png">
  <img src="assets/logo-wordmark-light.png" alt="urlpaste logo: open-source pastebin alternative with no database" width="300">
</picture>

# urlpaste: the pastebin alternative with no database

**Share notes and files as a link. The whole note lives inside the URL, so nothing is saved anywhere.**

<br />

[![Star this repo](https://img.shields.io/github/stars/lokendra-builds/urlpaste?style=for-the-badge&logo=github&label=%E2%AD%90%20Star%20this%20repo&color=yellow)](https://github.com/lokendra-builds/urlpaste/stargazers)

<br />

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
&nbsp;
[![Built with Streamlit](https://img.shields.io/badge/built_with-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
&nbsp;
[![AES-256-GCM](https://img.shields.io/badge/encryption-AES--256--GCM-5eead4?style=for-the-badge)](#how-the-encoding-and-encryption-work)
&nbsp;
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)
&nbsp;
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge)](#contributing)

---

urlpaste is a free, open-source way to share text, Markdown, code snippets, and small files without uploading them to anyone's server. It compresses your note, optionally encrypts it with a password, and packs it **inside the link itself**. No database, no storage, no account. It comes as a web app, a command-line tool, and a Python library.

[Use cases](#what-you-can-share-with-urlpaste) | [Features](#features) | [Quick start](#quick-start-install-urlpaste) | [CLI](#share-notes-and-files-from-the-terminal-cli) | [How it works](#how-the-encoding-and-encryption-work) | [Self-host](#self-host-urlpaste-for-free-on-streamlit-cloud) | [FAQ](#faq)

</div>

<p align="center">
  <img src="docs/screenshot.png" alt="urlpaste web app: write a note on the left and get a shareable link that contains the whole note on the right" width="900">
</p>

---

## Why a pastebin with no database?

Sharing a note usually means uploading it somewhere: Pastebin, a GitHub Gist, a Google Doc, a chat app. That service keeps a copy, often forever, and you have to trust it not to leak, scan, or delete it.

urlpaste works differently. It **turns your note into the link itself**:

```
https://your-app.streamlit.app/?n=AWNgYOCpVspWslIqSa0oUar1SM3JyVdUCMnILFYoz8jPSVXIyy9JVcjJLEstVsjMUyjJAHHysvUA
                               └──────────────────── this part IS the note ────────────────────┘
```

1. You write a note (or upload a small file) and get a link.
2. You send the link to someone.
3. They open it, and the app decodes the note from the link and shows it.

There is no database and no file storage. The link is the only copy of your note.

## urlpaste vs Pastebin, GitHub Gist, and PrivateBin

| | urlpaste | Pastebin | GitHub Gist | PrivateBin |
|---|---|---|---|---|
| Where your note lives | Inside the link | Their servers | GitHub's servers | The host's server (encrypted) |
| Database needed | No | Yes | Yes | Yes |
| Account needed | No | For some features | Yes | No |
| Password encryption | Yes, AES-256-GCM | No | No | Yes |
| Files as well as text | Yes, up to 1 MB | No | Text files only | Optional |
| Can be taken down or expire | No, the link is the data | Yes | Yes | Yes |
| CLI and Python library | Yes | Third-party | `gh gist` | Third-party |
| Best for | Short notes, snippets, small files | Long public pastes | Code you want to keep | Large private pastes |

The trade-off is size. A link can only hold so much, so urlpaste suits notes, snippets, and small files. See [Limits](#link-length-limits).

## What you can share with urlpaste

- **Code snippets and stack traces.** Paste an error log or a function and send the link in Slack, Discord, or a GitHub issue.
- **Config files.** Send a `docker-compose.yml`, `.toml`, or `nginx.conf` to a teammate as one link.
- **Passwords and API keys, encrypted.** Lock the note with a password and send the password through a different app. Nothing sits on a server waiting to leak.
- **Markdown notes.** Meeting notes, checklists, and short docs open fully rendered, tables included.
- **Small files.** Screenshots, PDFs, and other files up to 1 MB, with a download button on the other end.
- **Notes from the terminal.** Pipe command output straight into a link: `kubectl logs my-pod | urlpaste encode`.

## Features

| | |
|---|---|
| 🔗 **Nothing is saved** | No database, no storage, no account, no cookies. The link is the only copy. |
| 📝 **Notes, Markdown, files** | Plain text, rendered Markdown, or any small file (up to 1 MB) with a download button. |
| 🔒 **Password protection** | AES-256-GCM encryption with a key from your password (PBKDF2-SHA-256, 600,000 rounds). The password is never in the link. |
| 🗜️ **Short links** | Content is compressed before encoding. Normal text shrinks 50–80%. |
| 📏 **Honest size meter** | Tells you whether the link will survive chat apps, email, or a QR code. |
| 💻 **CLI included** | `urlpaste encode notes.md` prints a link, and `urlpaste decode <link>` opens one, straight from the terminal. |
| 🛡️ **Safe to open** | HTML in Markdown is escaped, tampered links are rejected, and "zip bomb" links are refused. |

## Screenshots: notes, encrypted links, and file sharing

The screenshot at the top shows the create page. Here's the rest of the app:

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Open a note</b><br>
      <sub>Markdown is rendered, including tables and quotes. Nothing is stored.</sub><br><br>
      <img src="docs/view-note.png" alt="urlpaste showing a Markdown note decoded from the link, with tables and quotes rendered">
    </td>
    <td width="50%" valign="top">
      <b>Password-protected links</b><br>
      <sub>Encrypted notes ask for the password before anything is shown.</sub><br><br>
      <img src="docs/password.png" alt="urlpaste password screen for an AES-256 encrypted note link">
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>Share small files</b><br>
      <sub>Images get a preview, and every file gets a download button.</sub><br><br>
      <img src="docs/view-file.png" alt="urlpaste showing a shared image file with a preview and download button">
    </td>
    <td width="50%" valign="top">
      <b>How it works</b><br>
      <sub>A step-by-step timeline and FAQ, right in the app.</sub><br><br>
      <img src="docs/how-it-works.png" alt="urlpaste how-it-works timeline: pack, compress, encrypt, encode">
    </td>
  </tr>
</table>

---

## Quick start: install urlpaste

**Requirements:** Python 3.10 or newer, and Git.

```bash
# 1. Clone the repo
git clone https://github.com/lokendra-builds/urlpaste.git
cd urlpaste

# 2. Create a virtual environment inside the project folder
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

# 3. Install everything (Streamlit, cryptography, pytest, and the urlpaste package itself)
pip install -r requirements.txt
```

## Run the note-sharing web app

```bash
streamlit run streamlit_app.py
```

Open **http://localhost:8501** in your browser.

- **Create:** type a note, and the link appears on the right. Click **Open link in a new tab** to see it decode.
- **Open:** any link with `?n=…` shows the note. Password links ask for the password first.

To use a different port: `streamlit run streamlit_app.py --server.port 8080`

## Share notes and files from the terminal (CLI)

Installing `requirements.txt` also installs the `urlpaste` command:

```bash
# Text from the terminal
echo "Meeting at 5pm, room 4" | urlpaste encode

# A Markdown file, rendered when opened
urlpaste encode notes.md --markdown

# Any small file (an image, PDF, or config)
urlpaste encode diagram.png

# Password protected (prompts for the password; never put it on the command line)
urlpaste encode secrets.txt --text --password

# Open a link: prints text, or saves a file with its original name
urlpaste decode "http://localhost:8501/?n=AW…"
urlpaste decode "http://localhost:8501/?n=AW…" -o copy.png
```

Run `urlpaste --help` or `urlpaste encode --help` for all options.

## Encode and decode links in Python

```python
from urlpaste import TextItem, FileItem, make_link, decode, payload_from_link

link = make_link(TextItem("hello", kind="markdown"), password="optional")
item = decode(payload_from_link(link), password="optional")
print(item.text)  # hello
```

---

## Configuration

### Streamlit settings: `.streamlit/config.toml`

```toml
[server]
maxUploadSize = 1              # MB. Files must fit inside a link, so keep this small.
enableXsrfProtection = true

[client]
toolbarMode = "minimal"        # hides the "Deploy" button and developer menu from visitors
showErrorDetails = false       # visitors never see stack traces

[browser]
gatherUsageStats = false       # no usage stats sent to Streamlit

[theme]
base = "dark"
primaryColor = "#818cf8"
backgroundColor = "#0b0b10"
secondaryBackgroundColor = "#16161f"
textColor = "#ececf2"
```

You can change the theme (switch `base` to `"light"`, or change the colors) or the port (`[server] port = 8080`) here. Full options are in the [Streamlit config docs](https://docs.streamlit.io/develop/api-reference/configuration/config.toml).

### Link base URL

- **Web app:** links automatically point to wherever the app is running (localhost, or your deployed URL). There's nothing to configure.
- **CLI:** links point to your local app (`http://localhost:8501/`) by default. If you deploy your own copy, pass its URL:

  ```bash
  urlpaste encode notes.txt --base-url https://your-app.streamlit.app/
  ```

  To change the default permanently, edit `DEFAULT_BASE_URL` in [urlpaste/codec.py](urlpaste/codec.py).

### Secrets and environment variables

None needed. urlpaste has no API keys, database, or `.env` file. (`.env` and `.streamlit/secrets.toml` are gitignored anyway, in case you add any.)

## Self-host urlpaste for free on Streamlit Cloud

1. Fork this repo on GitHub.
2. Go to [share.streamlit.io](https://share.streamlit.io) and sign in with GitHub.
3. Click **Create app**, pick your fork, branch `main`, and main file `streamlit_app.py`.
4. Optionally choose a custom subdomain, e.g. `your-name-urlpaste.streamlit.app`.
5. Click **Deploy**. Streamlit installs `requirements.txt` automatically.

---

## Run the tests

```bash
pytest -q
```

```
42 passed
```

There are three test suites:

| File | What it covers |
|---|---|
| `tests/test_codec.py` | Round-trips (Unicode, Hindi, emoji, binary), encryption, wrong password, tampered/truncated links, zip bombs, link parsing |
| `tests/test_cli.py` | encode/decode from stdin and files, password prompts, overwrite protection, size limits |
| `tests/test_app.py` | The real Streamlit app via `AppTest`: create a link, open it, unlock it, wrong password, broken link, HTML escaping, search-engine tags |

## How the encoding and encryption work

```mermaid
flowchart LR
    A[Note or file] --> B[Pack<br/>header + bytes]
    B --> C[Compress<br/>raw deflate]
    C --> D{Password?}
    D -- yes --> E[Encrypt<br/>AES-256-GCM]
    D -- no --> F
    E --> F[URL-safe base64]
    F --> G["https://…/?n=payload"]
    G --> H[Open link → decode → show note]
```

| Step | Detail |
|---|---|
| Pack | `uint32 header length` + `JSON meta` (kind, file name, MIME type) + `content bytes` |
| Compress | Raw deflate (`zlib`, `wbits=-15`) |
| Encrypt | PBKDF2-SHA-256 (600k rounds, random 16-byte salt) → AES-256-GCM (random 12-byte IV) |
| Encode | 1 format byte (`1` = plain, `2` = encrypted) + body → base64url |
| Decode guard | Decompression stops at 20 MB, so a tiny malicious link can't exhaust memory |

## Project structure

```
urlpaste/
├── streamlit_app.py       # the web app (create + open links)
├── urlpaste/              # the Python package
│   ├── codec.py           # encode/decode: pack, compress, encrypt, base64url
│   ├── cli.py             # `urlpaste` command
│   └── limits.py          # link-length guidance
├── assets/                # logo (SVG source + PNG renders) and social preview image
├── docs/                  # screenshots for this README
├── tests/                 # pytest: codec, CLI, and Streamlit app tests
├── .streamlit/config.toml # Streamlit settings
├── pyproject.toml         # package metadata + `urlpaste` CLI entry point
└── requirements.txt       # everything needed to run, test, and deploy
```

## Privacy and security, honestly

- **Nothing is stored.** There is no database or file storage. When a link is opened, the app decodes it in memory, shows it, and keeps nothing.
- **The link travels like any URL.** It's sent to the server that runs the app, and hosting providers may log visited URLs. Links also end up in browser history and chat logs. **Use a password for anything sensitive.** Encrypted links are unreadable without it.
- **You can't delete a shared link.** Whoever has the link has the content. That's the trade-off for storing nothing.
- **Shared notes stay out of search engines.** Pages opened from a note link are marked `noindex`, so a link posted in public doesn't put your note in Google.

## Link length limits

| Link length | What to expect |
|---|---|
| < 2,000 chars | Works almost everywhere |
| ≤ ~2,900 | Still fits in a QR code |
| ≤ ~32,000 | Fine between browsers; many chat apps truncate |
| > ~2 MB | Browsers refuse it |

It's built for notes, snippets, and small files, not big uploads.

## FAQ

### Is urlpaste a Pastebin alternative?

Yes, for short content. Pastebin stores your text and gives you a short ID. urlpaste stores nothing and puts the text in the link, so there is no copy to leak, expire, or take down.

### Is urlpaste end-to-end encrypted?

The CLI is. `urlpaste encode --password` encrypts on your machine and `urlpaste decode` decrypts on the other person's machine, so the plaintext never leaves either computer. The web app is a Streamlit app, which runs Python on the server, so a password-protected note is decrypted in that server's memory when someone unlocks it. Nothing is saved, but if you don't trust the host, self-host it or use the CLI.

### How is urlpaste different from PrivateBin or 0bin?

PrivateBin and 0bin encrypt in the browser, but they still store the encrypted paste on a server, so it needs a database or disk and an expiry policy. urlpaste stores nothing: the link carries the data. That means no server can lose or delete your note, but it also means notes must be small enough to fit in a URL.

### Can I open a link without the web app?

Yes. `urlpaste decode "<link>"` reads the note straight from the link on your own computer. It doesn't contact the server, so a link still opens even if the site that made it goes offline.

### Is my note stored on a server?

No. There is no database and no file storage. The server decodes the link in memory to show the note, then forgets it.

### How do I share a password-protected note?

Type a password when you create the link. The note is encrypted with AES-256-GCM using a key derived from your password (PBKDF2-SHA-256, 600,000 rounds). Send the password through a different channel than the link.

### How much text fits in a link?

About a page of plain text stays under 2,000 characters after compression, which works almost everywhere. Bigger notes and files up to 1 MB work between browsers, but many chat apps cut long links.

### Can I self-host it?

Yes. It's one Streamlit app with no database, so it runs free on Streamlit Community Cloud or anywhere Python runs. See [Self-host urlpaste](#self-host-urlpaste-for-free-on-streamlit-cloud).

### Is it free and open source?

Yes. urlpaste is MIT licensed.

## Roadmap

- [ ] QR code for short links
- [ ] Syntax highlighting for code snippets
- [ ] Publish to PyPI (`pip install urlpaste`)
- [ ] "Burn after reading" hint (clearly labeled, since nothing can enforce it)

## Contributing

Issues and PRs are welcome.

1. Fork the repo and set it up with the [Quick start](#quick-start-install-urlpaste) steps.
2. Make your change and add a test for it in `tests/`.
3. Run `pytest -q` and open a PR that says what the change does and why.

Links made by older versions must keep opening, so don't change the payload format without a new format byte. Found a security issue? Please contact the maintainer through their [GitHub profile](https://github.com/lokendra-builds) instead of opening a public issue.

## License

[MIT](LICENSE) © Lokendra Singh Rathore

---

<div align="center">

Built by [Lokendra Singh Rathore](https://github.com/lokendra-builds), who builds production agentic AI systems with Python, Django, Temporal, and LangGraph.

<br />

**If urlpaste is useful to you, a star helps other people find it:**

[![Star this repo](https://img.shields.io/github/stars/lokendra-builds/urlpaste?style=for-the-badge&logo=github&label=%E2%AD%90%20Star%20this%20repo&color=yellow)](https://github.com/lokendra-builds/urlpaste/stargazers)

</div>
