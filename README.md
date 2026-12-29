# SSH Tunneling and Redirection Labs

Interactive labs and slide decks for learning SSH port forwarding (`-L` and `-R`) and port redirection without SSH (`socat`, `ncat`, `nc` and Windows `netsh portproxy`).

Students type real commands into a simulated terminal, then send packets and watch (or step through) each stage of the connection.

Live site: `https://justinbergman.github.io/tunnels/`

## Pages

Each topic has its own folder, holding its slides, notes and labs.

| Page | Type | Path |
|---|---|---|
| Home page | Links to everything below | `index.html` |
| Intro to SSH Tunnels | Slides to present | `ssh/slides/index.html` |
| Basic SSH Tunnel Lab | Lab | `ssh/basic/index.html` |
| Advanced SSH Tunnel Lab | Lab | `ssh/advanced/index.html` |
| Port redirection without SSH: a primer | Slides to read alone | `redirect/primer/index.html` |
| Intro to port redirection without SSH | Slides to present | `redirect/slides/index.html` |
| Non-SSH Redirection Lab | Lab | `redirect/index.html` |
| Tunnel/Redirection Sandbox | Lab | `sandbox/index.html` |

Lecture notes for the SSH deck are in `ssh/slides/lecture-notes.md`. They're for the presenter, so no page on the site links to them.

### Adding or moving a page

Every page is one self-contained HTML file, so the page list is copied into each one. When a page is added, moved or renamed, update:

- the links on the home page
- the **Lab** dropdown on all four labs (`#page-nav`)
- the **Go to…** menu on all three decks (`#b-labs`)
- the table above

Keep the browser storage names (such as `sshsim-solved`) unchanged, or students lose their saved progress.

## Slide decks

- Present: open the deck and press **F** for full screen. Arrow keys, Space, Page Up/Down (most clickers) or a click move one step.
- Speaker view (the two decks for presenting): press **S** to open a second window with notes, a timer, and the current and next slides. The two windows stay in sync.
- Other keys: **B** blanks the screen, **Home**/**End** jump to the first or last slide, **?** lists the shortcuts.
- PDF handout: print the page (Ctrl+P / Cmd+P) and save as PDF. Each slide prints on its own page, fully revealed.
- A link like `#11.3` opens slide 11 at its third step.

## Basic lab

`ssh/basic/index.html`, live at `https://justinbergman.github.io/tunnels/ssh/basic/`.

- A four-host network in a line: `coworker — op-station — bastion — intranet`. Each host can reach only its neighbours.
- `-L` and `-R` forwards, including bind addresses (`127.0.0.1`, `0.0.0.0`, a specific interface), `-g`, `sudo` for ports below 1024, and `-o ExitOnForwardFailure=yes`.
- The bastion's `sshd_config` settings `GatewayPorts` and `AllowTcpForwarding`, and how they change what students' commands actually do.
- A Sandbox with ready-made examples, and nine Challenges with hints and solutions.

Command format used throughout:

```
ssh user@203.0.113.10 -L 8080:10.0.0.20:80
ssh user@203.0.113.10 -R 8000:127.0.0.1:3000
```

## Advanced lab

`ssh/advanced/index.html` is for more advanced students, live at `https://justinbergman.github.io/tunnels/ssh/advanced/`.

- The network is an editable canvas: drag hosts and networks, add new ones, and set each host's interfaces, IP addresses, services, and SSH server.
- The op-station is the fixed student station, and the terminal always runs on it. Any other host can run `sshd` with its own `GatewayPorts` and `AllowTcpForwarding`.
- Hosts reach each other only when they share a network. An interface with no IP is outbound only (NAT).
- Sandbox maps can be exported and imported as JSON.
- Several SSH sessions can be open at once. Each `ssh` keeps running in the background; `jobs` lists them and `kill %N` closes one. A later session can run through an earlier tunnel, so tunnels can be chained, for example:

  ```
  ssh user@203.0.113.10 -L 2222:10.0.0.40:22
  ssh -p 2222 user@127.0.0.1 -L 8090:10.9.0.5:80
  ```

  The diagram draws the inner session inside the outer one, and the step-through shows where each layer of encryption is added and removed. Closing a session also closes every session that ran through it.
- Fifteen Challenges on three fixed layouts: Classic (the original nine), Two jump hosts (three more), and Deep lab (three chaining challenges).

## Tunnel/Redirection Sandbox

`sandbox/index.html` is the last lab, live at `https://justinbergman.github.io/tunnels/sandbox/`. It combines the advanced lab's editable network and SSH sessions with the redirection lab's non-SSH tools.

- Click any host to open its terminal. Linux hosts run `ssh`, `socat`, `ncat` and `nc` (with or without a named pipe); Windows hosts run `ssh` and `netsh interface portproxy`. Each host's OS is set in the sandbox inspector.
- Everything chains: a connection that reaches an SSH listener goes through the tunnel, and one that reaches a redirector is relayed on, so tunnels and redirectors can feed each other in any order. An SSH session's own connection can also run through redirectors and earlier tunnels.
- SSH sessions and redirectors share one job number. `jobs` and `kill %N` work on Linux hosts, and the Running card lists everything with Close/Stop buttons and Stop all. Stopping a redirector or a session also closes every SSH session that ran through it.
- Six Challenges on a mixed network with a Windows jump host and a DMZ. Maps exported from the advanced lab can be imported.

## Hosting with GitHub Pages

The site is plain HTML files; there is no build step.

1. In this repository, open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose branch **main** and folder **/ (root)**, then **Save**.
4. After a minute or two the site is live at `https://justinbergman.github.io/tunnels/`.

`.nojekyll` tells GitHub Pages to serve the files as they are, without running Jekyll.

GitHub Pages on a private repository needs a paid GitHub plan; on a free plan the repository must be public.

## Running locally

Run `python3 -m http.server` in the repository folder and open `http://localhost:8000/`. You can also open any single page file directly in a browser. The menus inside the labs and decks go to the live site. An internet connection is only needed for the web fonts; without it the page falls back to system fonts.

## Notes

- Challenge progress is saved in each student's browser (local storage). It isn't shared between devices, and you can't see it centrally.
