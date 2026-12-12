<h1 align="center">Fossil - Distributed Version Control with Built-In Wiki on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-ffa500?style=flat" alt="Version 2026"></p>

<p align="center"><i>Fossil - version control, distributed SCM, built-in wiki, bug tracking, self-hosting</i></p>

<p align="center"><img src="./assets/cover.png" alt="Fossil on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Open the Setup Guide</h2>
​
<p align="center">
  <a href="https://bearplus321.github.io/fossil/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Fossil

Fossil is a distributed version control system from the SQLite project that stores source history, tickets, and wiki pages in a single repository file. It syncs repositories across machines and includes web-based collaboration tools out of the box.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | 1 GHz dual-core | 2 GHz quad-core |
| RAM | 512 MB | 2 GB |
| GPU | Not required | Not required |
| Network | Optional for local use | Broadband for remote sync |
| Storage | 50 MB plus repository size | SSD with room for full history |

## Recipes

### Recipe 1: Install Fossil and verify the binary

Confirm the command-line tool works before creating any repository.

1. Download the `fossil-windows-x64.zip` package from the official site.
2. Extract the archive to `C:\Tools\fossil` and add that folder to your PATH.
3. Open a new Command Prompt and run `fossil version`.
4. Confirm the printed version string matches the package you downloaded.

**Gotcha:** An already-open Command Prompt will not pick up the PATH change until you close and reopen it.

### Recipe 2: Create a new repository and open a checkout

Start a local repository and working directory from scratch.

1. Run `fossil init C:\repos\myproject.fossil` to create the repository file.
2. Create an empty folder such as `C:\work\myproject`.
3. From inside that folder run `fossil open C:\repos\myproject.fossil`.
4. Add your source files, then run `fossil add .` and `fossil commit -m "initial import"`.

**Gotcha:** Never edit files inside the hidden `.fslckout` manifest; use `fossil open` and `fossil close` to manage checkouts instead.

### Recipe 3: Clone an existing repository over HTTPS

Pull a full copy of a remote project to your machine.
​
1. Run `fossil clone https://example.com/project myproject.fossil`.
2. Store the resulting `.fossil` file on a local drive.
3. Create a working folder and run `fossil open myproject.fossil`.
4. Run `fossil pull` to fetch any newer changes.

**Gotcha:** Fossil stores your HTTPS credentials in the repository file, so keep that `.fossil` file out of shared folders.

### Recipe 4: Commit changes and sync with the remote

Push your edits back to the server and pull others' work.

1. Review pending edits with `fossil changes` and `fossil diff`.
2. Commit with `fossil commit -m "fix: correct login redirect"`.
3. Run `fossil push` to send commits to the remote.
4. Run `fossil sync` to push and pull in one step.

**Gotcha:** A commit to a repository opened read-only (no remote URL set) succeeds locally but cannot be pushed until you set a URL with `fossil remote-url`.

### Recipe 5: Launch the built-in web UI and file a ticket

Use Fossil's browser interface for wiki and bug tracking.

1. From the checkout folder run `fossil ui`.
2. Your default browser opens the repository's timeline page.
3. Click the **Tickets** tab, then **New Ticket**, and fill in the form.
4. Click **Wiki** to add or edit documentation pages.

**Gotcha:** `fossil ui` binds to localhost only by default; to reach it from another machine use `fossil server` with a `--port` argument.

### Recipe 6: Serve a repository to your LAN or team

Host a shared Fossil instance without extra web server software.

1. Open a Command Prompt in the repository folder.
2. Run `fossil server --port 8080 --localhost` for local testing.
3. For LAN access use `fossil server --port 8080` and note your machine's IP.
4. Point teammates' browsers at `http://<your-ip>:8080`.

**Gotcha:** The built-in server uses plain HTTP; put it behind a TLS-terminating proxy before exposing it to the internet.

## FAQ

### How does Fossil store the wiki and tickets alongside code?

Everything lives inside the single `.fossil` repository file. Wiki pages and tickets are versioned artifacts like source files, so a clone carries the full project record.

### Can I convert a Git repository to Fossil?

The `fossil import` command reads a Git fast-export stream. Pipe `git fast-export --all` into `fossil import --git -` inside an empty repository to rebuild history.

### Why does `fossil open` refuse to run in a folder that already has files?
​
Fossil will not overwrite an existing working tree by default. Use an empty directory or pass `--force` after backing up your files.

### How do I undo a commit that has not been pushed?

Run `fossil amend` on the tip commit to change its comment or content, or use `fossil undo` after a commit to revert it locally before pushing.

## Notes

Fossil is developed by the SQLite Consortium and released under a BSD-style license. Windows is a trademark of Microsoft Corporation. Refer to the official Fossil documentation for license terms and version-specific behavior.

<!-- m:d77b5aff4b -->
