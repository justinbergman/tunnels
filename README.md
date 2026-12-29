# SSH Tunnel Simulator

An interactive, single-page simulator for learning SSH port forwarding with `-L` (local) and `-R` (remote) tunnels.

Students type real `ssh` commands into a simulated terminal, then send packets through the tunnel and watch (or step through) each stage: the connection to the listening port, the trip through the encrypted SSH connection, and the onward connection from the tunnel exit to the destination.

## Pages

Every page has a **Lab** dropdown at the top for switching between them:

| Page | Path |
|---|---|
| Basic SSH Tunnel Lab | `index.html` |
| Advanced SSH Tunnel Lab | `advanced/index.html` |
| Non-SSH Redirection Lab | `redirect/index.html` |
| Tunnel/Redirection Sandbox | `final/index.html` |

## Intro presentation

`intro/index.html` is a slide deck to present before the labs, live at `https://justinbergman.github.io/tunnels/intro/`. It uses the Basic lab's network and colours, and steps through `-L` and `-R` one hop per click.

- Present: open the page and press **F** for full screen. Arrow keys, Space, Page Up/Down (most clickers) or a click move one step.
- Speaker view: press **S** to open a second window with notes, a timer, and the current and next slides. The two windows stay in sync.
- Other keys: **B** blanks the screen, **Home**/**End** jump to the first or last slide, **?** lists the shortcuts.
- PDF handout: print the page (Ctrl+P / Cmd+P) and save as PDF. Each slide prints on its own page, fully revealed.
- A link like `#11.3` opens slide 11 at its third step.
- Lecture notes: [`intro/lecture-notes.md`](intro/lecture-notes.md) follows the deck slide by slide, with what each click shows, what to say, likely questions and timings for a one-hour brief.

## What it covers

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

`advanced/index.html` is a separate page for more advanced students, live at `https://justinbergman.github.io/tunnels/advanced/`. The basic simulator in `index.html` is unchanged.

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

## Final lab

`final/index.html` is the last page of the lab, live at `https://justinbergman.github.io/tunnels/final/`. It combines the advanced lab's editable network and SSH sessions with the redirection lab's non-SSH tools. The other pages are unchanged.

- Click any host to open its terminal. Linux hosts run `ssh`, `socat`, `ncat` and `nc` (with or without a named pipe); Windows hosts run `ssh` and `netsh interface portproxy`. Each host's OS is set in the sandbox inspector.
- Everything chains: a connection that reaches an SSH listener goes through the tunnel, and one that reaches a redirector is relayed on, so tunnels and redirectors can feed each other in any order. An SSH session's own connection can also run through redirectors and earlier tunnels.
- SSH sessions and redirectors share one job number. `jobs` and `kill %N` work on Linux hosts, and the Running card lists everything with Close/Stop buttons and Stop all. Stopping a redirector or a session also closes every SSH session that ran through it.
- Six Challenges on a mixed network with a Windows jump host and a DMZ. Maps exported from the advanced lab can be imported.

## Hosting with GitHub Pages

The whole app is `index.html`; there is no build step.

1. In this repository, open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose branch **main** and folder **/ (root)**, then **Save**.
4. After a minute or two the site is live at `https://justinbergman.github.io/tunnels/`.

`.nojekyll` tells GitHub Pages to serve the files as they are, without running Jekyll.

GitHub Pages on a private repository needs a paid GitHub plan; on a free plan the repository must be public.

## Running locally

Open `index.html` in any modern browser. An internet connection is only needed for the web fonts; without it the page falls back to system fonts.

## Notes

- Challenge progress is saved in each student's browser (local storage). It isn't shared between devices, and you can't see it centrally.
