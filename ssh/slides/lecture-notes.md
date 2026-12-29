# SSH tunnels lecture notes

Speaker notes for the [intro deck](https://justinbergman.github.io/tunnels/ssh/slides/) (`ssh/slides/index.html`). Last updated Dec 29, 2026.

## How to use these notes

These notes follow the live deck at [justinbergman.github.io/tunnels/ssh/slides/](https://justinbergman.github.io/tunnels/ssh/slides/), all 29 slides, in order. Plan on about one hour, including a live demo of the first lab challenge at the end.

Each slide has the same parts:

- **On screen:** what the audience sees when the slide first appears.
- **Clicks:** what each press of the arrow key reveals, and what to say as it appears. A slide with no clicks moves straight on.
- **Say:** the points to land, in order.
- **If asked:** likely questions, with short answers.
- **Bridge:** a line that leads into the next slide.

| Section | Slides | Minutes | Clock |
| --- | --- | --- | --- |
| Opening | 1–2 | 2 | 0:00 |
| 01 · The problem | 3–4 | 5 | 0:02 |
| 02 · Foundations | 5–7 | 7 | 0:07 |
| 03 · Local forwarding, -L | 8–13 | 14 | 0:14 |
| 04 · Remote forwarding, -R | 14–17 | 9 | 0:28 |
| 05 · Who can connect | 18–20 | 6 | 0:37 |
| 06 · Policy and errors | 21–24 | 7 | 0:43 |
| 07 · Recap and responsibility | 25–26 | 4 | 0:50 |
| 08 · The labs, with the demo | 27–29 | 6 | 0:54 |
| End |  |  | 1:00 |

Keys while presenting: **F** full screen, **S** speaker view (notes, timer, next slide; allow pop-ups), **B** blank screen, **Home** and **End** for the first and last slide. A link ending `#10.3` opens slide 10 at its third click, which is handy for rehearsing one slide.

The colours match the simulator: amber is traffic on its way to the tunnel’s listener, teal is inside the SSH connection, and purple runs from the tunnel exit to the destination.

## Opening (slides 1–2)

### Slide 1 · SSH tunnels

**On screen:** the title, a one-line summary, and the example command `ssh user@203.0.113.10 -L 8080:10.0.0.20:80`.

**Clicks:** none.

**Say:**

- Today is concepts. Afterwards, students practise everything in the simulator.
- The goal: read any `ssh -L` or `-R` command and say three things. Where is the listener? Who can connect to it? Where does the traffic come out?
- Don’t explain the command on screen yet. Say they’ll be able to read it by slide 10.

**Bridge:** “Here’s the route we’ll take.”

### Slide 2 · What we’ll cover

**On screen:** the eight sections, numbered 01 to 08.

**Clicks:** none.

**Say:**

- Sections 03 and 04, `-L` and `-R`, are the core.
- Section 05, who can connect, is where most lab mistakes happen.
- Keep this short: about 30 seconds.

**Bridge:** “First, the problem tunnels solve.”

## 01 · The problem (slides 3–4)

### Slide 3 · The network you’ll use in every lab

**On screen:** four hosts in a line (coworker, op-station, bastion, intranet), the three networks under them, and the caption “You sit at the op-station.”

**Clicks (2):**

1. “Each host can reach only its neighbours.” The op-station can talk to the coworker and the bastion, nothing further.
2. “Some services listen only on 127.0.0.1.” Point to the dev app on the op-station and the admin panel on the bastion.

**Say:** walk the line left to right.

| Host | Address | What runs there |
| --- | --- | --- |
| coworker | 192.168.1.30 | File share on port 8000 |
| op-station (you) | 192.168.1.20 | Dev app on 127.0.0.1:3000 |
| bastion | 203.0.113.10 (uplink) and 10.0.0.1 (corporate) | sshd on port 22, admin panel on 127.0.0.1:9090 |
| intranet | 10.0.0.20 | Wiki on port 80, PostgreSQL on 5432 |

- The rule for the whole lab: a host reaches only its direct neighbours.
- The bastion has two addresses because it sits on two networks. That matters on slide 7.

**If asked:** “Is this realistic?” Yes. A jump host or bastion between an outside network and an internal one is a common setup.

**Bridge:** “So what happens when you want the wiki?”

### Slide 4 · You need the wiki. You can’t reach it.

**On screen:** the same network. Caption: the op-station wants `http://10.0.0.20`.

**Clicks (3):**

1. A packet from the op-station to the intranet stops halfway (red ✕). There’s no route, so it times out.
2. A packet from the bastion reaches the wiki (green ✓). The bastion is on the corporate network.
3. A packet from the op-station reaches the bastion on port 22 (✓). You can SSH there.

**Say:**

- You can’t reach the wiki. The bastion can. You can reach the bastion over SSH.
- The question for the rest of the session: how do we get other traffic through that one SSH connection?

**Bridge:** “Two ideas first, then the answer.”

## 02 · Foundations (slides 5–7)

### Slide 5 · Foundations (divider)

**On screen:** “Two ideas the rest of the session depends on.”

**Clicks:** none.

**Say:** this is a short refresher. Don’t skip bind addresses: they come up in most of the lab challenges.

### Slide 6 · A connection goes to an address and a port

**On screen:** two cards. Client `192.168.1.20:51514`: the client’s port is random and rarely matters. Server `10.0.0.20:80`: something must be listening there, or the connection is refused.

**Clicks (2):**

1. “A tunnel is just a new listener that ssh creates for you.” This is the key idea of the session: `-L` and `-R` both create listening sockets. Whatever connects to one gets carried somewhere else.
2. “Ports below 1024 are privileged.” Listening on them needs root, so `-L 80:…` needs `sudo`. Lab challenge 8 (Port 80 at home) is exactly this.

**If asked:** “What’s a socket?” One end of a connection: an address plus a port. A listening socket waits for connections to arrive.

**Bridge:** “If a tunnel is a listener, the next question is who can connect to it.”

### Slide 7 · A listener’s bind address decides who can connect

**On screen:** the title alone.

**Clicks (3):**

1. **127.0.0.1, loopback.** Only programs on the same host. Stress the subtle case: on the op-station, `192.168.1.20:8080` is not the same as `127.0.0.1:8080`. A loopback-only listener refuses the host’s own LAN address too.
2. **0.0.0.0, every interface.** Anyone who can reach any of the host’s addresses. Also written `*`.
3. **10.0.0.1, one interface.** Only connections that arrive on that address. The bastion has two, so binding to 10.0.0.1 lets the corporate side in and keeps the uplink side out. Lab challenge 7 (Internal-only relay) uses this. The drawing convention appears on this click too: a listener drawn inside a host box is bound to 127.0.0.1; one on the box’s edge accepts outside connections. The simulator draws them the same way.

**Say:** this is the idea students most often get wrong in the labs. Point at the drawing convention so they recognise it later.

**Bridge:** “Now the first kind of tunnel.”

## 03 · Local forwarding, -L (slides 8–13)

This is the core of the session. Slide 10 deserves the most time.

### Slide 8 · -L: Local forwarding (divider)

**On screen:** “Listen on your machine. Come out at the SSH server.”

**Clicks:** none.

**Say:** “local” means the listener is local: on the machine where you typed `ssh`.

### Slide 9 · Reading a -L command

**On screen:** `ssh user@203.0.113.10 -L 8080:10.0.0.20:80`, split into colour-coded parts.

**Clicks (4):**

1. `ssh user@203.0.113.10`: the SSH server. You log in here, and forwarded traffic comes out here.
2. `8080`: the listen port, opened on the op-station.
3. `10.0.0.20:80`: the destination, which the SSH server connects to. Say “written from the SSH server’s point of view” and promise to come back to it on slide 11.
4. The full form: `-L [bind_address:]listen_port:dest_host:dest_port`. With no bind address, the listener is on 127.0.0.1.

**Bridge:** “Let’s follow one packet through it.”

### Slide 10 · One packet through -L

**On screen:** the network with the SSH connection drawn between op-station and bastion, a listener on the op-station’s 127.0.0.1:8080, and the command at the top right.

**Clicks (5).** Go slowly, one click per hop.

1. **Amber.** The browser on the op-station connects to `127.0.0.1:8080`. It’s plaintext, but it never leaves the host. The browser doesn’t know a tunnel exists.
2. **Pulse at the listener.** The ssh client accepts the connection and sends it into the SSH connection, marked for `10.0.0.20:80`.
3. **Teal.** The data crosses to the bastion, encrypted, inside the existing SSH connection.
4. **Pulse at the bastion.** sshd decrypts it and reads the destination.
5. **Purple.** The bastion opens a brand-new plaintext TCP connection to the wiki. Replies travel back the same way.

**Ask the room:** “What source address does the wiki see?” Answer: 10.0.0.1, the bastion. The request comes from the bastion, not from you.

**Demo option:** switch to the Basic lab, run the same command, and press **Step ▸**. The simulator shows the same hops.

**If asked:** “Does the browser need any setup?” No. It just connects to 127.0.0.1:8080 like any local server.

**Bridge:** “Remember I said the destination is written from the server’s point of view?”

### Slide 11 · Whose 127.0.0.1?

**On screen:** command `ssh user@203.0.113.10 -L 9090:127.0.0.1:9090`. Caption: “Which machine is that?”

**Before clicking,** ask the room where 127.0.0.1:9090 goes. Most will say “my own machine”. Let them commit to an answer.

**Clicks (3):**

1. Hint: “Think about who opens the final connection.”
2. The packet goes through the tunnel as before.
3. The bastion opens the final connection, so 127.0.0.1 is the bastion itself: its admin panel (✓). The rule appears: with `-L`, the SSH server resolves the destination.

**Say:**

- This reaches a service that listens only on the bastion’s loopback. It’s lab challenge 2 (Bastion admin panel).
- The same goes for host names: `intranet` is looked up by the bastion’s DNS, not yours.

**Bridge:** “Here’s the mistake that follows from forgetting that.”

### Slide 12 · A common mistake

**On screen:** command `ssh user@203.0.113.10 -L 8080:192.168.1.20:3000`. Goal: reach the op-station’s own dev app through the tunnel.

**Clicks (2):**

1. The packet reaches the bastion fine…
2. …but the bastion can’t reach 192.168.1.20 (red ✕). It isn’t on the home LAN.

**Say:**

- The destination is reached from the bastion, so it must be something the bastion can reach.
- The `ssh` command itself succeeds. The failure only shows up when something uses the tunnel. That confuses students: the tunnel is up, but every connection through it fails.
- Sending traffic from the bastion side to the op-station is a job for `-R`, coming up next.

**Bridge:** “Before we leave -L: what is actually encrypted?”

### Slide 13 · What’s actually encrypted?

**On screen:** the title alone.

**Clicks (4):**

1. **Plaintext:** browser → 127.0.0.1:8080. On the op-station’s loopback, never on a wire.
2. **Encrypted:** op-station ⇄ bastion:22, inside the SSH connection across the uplink.
3. **Plaintext:** bastion → 10.0.0.20:80, a normal connection on the corporate network.
4. The rule: SSH protects only the hop between the SSH client and the SSH server.

**Say:** correct the idea that tunnelled means encrypted end to end. If the wiki is plain HTTP, the last hop is plain HTTP on the corporate network. That matters for confidentiality, and for what a defender on that network can see.

**Bridge:** “Now turn the whole thing around.”

## 04 · Remote forwarding, -R (slides 14–17)

### Slide 14 · -R: Remote forwarding (divider)

**On screen:** “Listen on the SSH server. Come out at your machine.”

**Clicks:** none.

**Say:** `-R` moves the listener to the other end. The command has the same shape, with the ends swapped.

### Slide 15 · Reading a -R command

**On screen:** `ssh user@203.0.113.10 -R 8000:127.0.0.1:3000`, split into colour-coded parts.

**Clicks (4):**

1. `ssh user@203.0.113.10`: still the SSH server you log into. The listener opens here.
2. `8000`: the listen port, now opened on the bastion.
3. `127.0.0.1:3000`: the destination, which the SSH client connects to.
4. The rule: the listener is at the server, so the client resolves the destination. Here 127.0.0.1 means the op-station. This puts the op-station’s dev app on the bastion.

**Say:** typical uses are a webhook or callback that must reach your dev machine, and letting a machine behind NAT be reached through a server.

**Bridge:** “Follow one packet, the other way round.”

### Slide 16 · One packet through -R

**On screen:** the SSH connection, a listener on the bastion’s 127.0.0.1:8000, and the command at the top right.

**Clicks (5):**

1. **Amber.** A job on the bastion calls `http://127.0.0.1:8000`.
2. **Pulse at the listener.** sshd on the bastion accepts it and sends it back to the op-station through the SSH connection.
3. **Teal, right to left.** The data crosses bastion → op-station. **Pause here.** It’s the opposite way to how the SSH connection was opened.
4. **Pulse at the op-station.** The ssh client decrypts it. To the op-station, 127.0.0.1 means itself.
5. **Purple.** The op-station connects to its own dev app on port 3000 (✓). The reply goes back the same way.

**Say:** the op-station opened the connection, but this data starts at the bastion and flows back. That’s why `-R` gets past firewalls that block inbound connections to the op-station: nothing ever connects inbound to it. This is lab challenge 4 (Webhook callback).

**If asked:** “Can anyone on the bastion’s network use this port?” Not by default. That’s slide 20.

**Bridge:** “Let’s put the two side by side.”

### Slide 17 · -L and -R side by side

**On screen:** a comparison table.

|  | -L, local | -R, remote |
| --- | --- | --- |
| Listener opens on | the SSH client (op-station) | the SSH server (bastion) |
| Destination resolved by | the SSH server | the SSH client |
| Use it to | reach a service behind the server | expose your service at the server |
| Example | `-L 8080:10.0.0.20:80` | `-R 8000:127.0.0.1:3000` |

**Clicks (1):** the rule appears: the listener is at one end, and the destination is always read from the other end.

**Say:** leave this up for a minute. If students remember one sentence, it’s the one at the bottom.

**Bridge:** “Back to bind addresses: who gets to connect to these listeners?”

## 05 · Who can connect (slides 18–20)

### Slide 18 · Who can connect to a tunnel? (divider)

**On screen:** “The bind address again, and who gets to choose it.”

**Clicks:** none.

**Say:** for `-L`, you choose the bind address. For `-R`, the server can overrule you.

### Slide 19 · Sharing a -L tunnel with a coworker

**On screen:** a tunnel with the listener drawn inside the op-station box. Caption: `-L 5432:10.0.0.20:5432` listens on 127.0.0.1 by default.

**Clicks (3):**

1. The coworker connects to `192.168.1.20:5432`: refused (red ✕). Nothing listens on that address.
2. The diagram changes: the listener moves to the edge of the box. Caption: add a bind address, `-L 0.0.0.0:5432:10.0.0.20:5432`, or use the `-g` flag.
3. The coworker’s packet runs through the tunnel to PostgreSQL (✓).

**Say:**

- Loopback is a safe default. You don’t accidentally open a path into the corporate network for everyone on your LAN.
- To share, bind to 0.0.0.0, or to the LAN address 192.168.1.20, or use `-g`.
- Discussion: is sharing a good idea? Anyone who can reach your op-station can now reach the database through your SSH login. This is lab challenge 3 (Share with a coworker).

**Bridge:** “With -R, it isn’t only your choice.”

### Slide 20 · For -R, the server decides: GatewayPorts

**On screen:** `GatewayPorts` is set in the bastion’s `/etc/ssh/sshd_config`. The client asks for `-R 0.0.0.0:8000:127.0.0.1:3000`.

**Clicks (4):** one table row per click, then the warning.

| Click | GatewayPorts | Listener is bound to | What it means |
| --- | --- | --- | --- |
| 1 | `no` (default) | 127.0.0.1:8000 | The client’s 0.0.0.0 is ignored. Only the bastion itself can connect. |
| 2 | `yes` | 0.0.0.0:8000 | Every -R listener is open to everyone, whatever the client asks for. |
| 3 | `clientspecified` | 0.0.0.0:8000 | The client’s bind address is used. No bind address means 127.0.0.1. |

4. The warning: with `yes`, even `-R 127.0.0.1:8000:…` is exposed on every interface of the bastion.

**Say:**

- With `-R`, the bind address you ask for is only a request. sshd has the final say.
- With `no`, the client gets no clear error: the listener just binds to loopback. The simulator prints a note when this happens.
- Lab challenges 5, 6 and 7 are about this. Challenge 6 (Close the exposure) is the `yes` trap.

**If asked:** “Who can change GatewayPorts?” Only an admin on the server. It’s a server setting, not an ssh option.

**Bridge:** “The server can do more than pick the bind address. It can refuse forwarding.”

## 06 · Policy and errors (slides 21–24)

### Slide 21 · Server policy and error messages (divider)

**On screen:** the section title.

**Clicks:** none.

**Say:** two more things before the labs. The server can refuse forwarding entirely, and students need to recognise the error messages.

### Slide 22 · AllowTcpForwarding on the server

**On screen:** an empty table with columns for `-L` allowed and `-R` allowed.

**Clicks (5):** one row per click, then the note.

| Click | AllowTcpForwarding | -L allowed | -R allowed |
| --- | --- | --- | --- |
| 1 | `yes` (default) | yes | yes |
| 2 | `local` | yes | no |
| 3 | `remote` | no | yes |
| 4 | `no` | no | no |

5. The note: read the names from the client’s side, so `local` allows local forwarding (`-L`). Turning forwarding off here doesn’t stop a user with a shell from running their own relay.

**Say:**

- The naming trips people up. `local` means local forwarding is allowed, and `-R` is blocked.
- Lab challenge 9 (Policy says no) sets this to `remote` and asks students to work within it.
- The last point sets up the Non-SSH Redirection Lab. This setting only controls sshd’s own forwarding; someone with a shell can run socat or similar.

**Bridge:** “When something’s blocked or broken, here’s what you’ll see.”

### Slide 23 · Messages you’ll see, and what they mean

**On screen:** an empty table of messages and meanings.

**Clicks (5):** one row per click.

| Click | Message | Meaning | When it appears |
| --- | --- | --- | --- |
| 1 | `bind [127.0.0.1]:80: Permission denied` | A port below 1024 on your machine. Use sudo or a higher port. | When you run ssh |
| 2 | `bind [127.0.0.1]:3000: Address already in use` | Something already listens there. Pick another port. | When you run ssh |
| 3 | `Warning: remote port forwarding failed for listen port 8000` | sshd refused your -R: policy, port in use, or a privileged port. | When you run ssh |
| 4 | `… open failed: administratively prohibited` | sshd’s AllowTcpForwarding blocks this -L. | When something uses the tunnel |
| 5 | `… open failed: connect failed: …` | The far end can’t reach the destination: refused, timed out, or unknown name. | When something uses the tunnel |

**Say:**

- Split the five into two groups. The first three appear as soon as you run ssh: the listener couldn’t be created.
- The last two appear later, only when something connects through the tunnel. The listener exists, but the far side couldn’t make the onward connection.
- Students often think “ssh connected, so my tunnel works”. Those later errors say otherwise.

**Bridge:** “A few options make tunnels easier to run.”

### Slide 24 · Useful options

**On screen:** a table of options and an example command:

```
ssh -N -o ExitOnForwardFailure=yes user@203.0.113.10 \
    -L 8080:10.0.0.20:80 -R 8000:127.0.0.1:3000
```

**Clicks:** none.

**Say:**

- `-N` (no shell, just forwarding) is the one people use most for tunnels.
- `-f` sends ssh to the background after login, usually with `-N`.
- `-g` lets other hosts connect to your `-L` listeners.
- Recommend `-o ExitOnForwardFailure=yes`. Without it, ssh logs in happily even if a forward failed, and you only notice later.
- One command can hold several `-L` and `-R` forwards, all through the same connection, as the example shows.
- The simulator accepts all of these, plus `sudo`.

**Bridge:** “Let’s pull it all together.”

## 07 · Recap and responsibility (slides 25–26)

### Slide 25 · Three questions for any tunnel

**On screen:** the title on a dark slide.

**Clicks (3):**

1. **Where is the listener?** `-L`: on the SSH client. `-R`: on the SSH server.
2. **Who can connect to it?** The bind address: yours for `-L`, filtered by `GatewayPorts` for `-R`.
3. **Where does the traffic come out, and who resolves the destination?** Always the other end from the listener: its 127.0.0.1, its DNS, its routes.

**Say:** ask these three questions out loud for any command in the labs before running it. Nearly every failed challenge comes down to one of them.

**Bridge:** “One more thing before the labs: why this matters beyond the lab.”

### Slide 26 · Tunnels go around network controls

**On screen:** two cards.

- **Why it matters:** a tunnel lets traffic reach places a firewall was meant to keep apart, using a connection that’s allowed. Only build tunnels on systems you’re authorised to use, within your organisation’s policy.
- **What defenders look at:** long-lived SSH sessions, unexpected listening ports, and servers with `GatewayPorts yes` or forwarding left on. Hardening: `AllowTcpForwarding no` where it isn’t needed, set per user with `Match` blocks.

**Clicks:** none.

**Say:** tunnelling is a standard admin tool and a standard attacker technique. Knowing both sides makes you better at either job. Adjust this slide to your course’s context and rules.

**Bridge:** “Now you’ll try it yourselves.”

## 08 · The labs (slides 27–29)

### Slide 27 · Four labs, in order

**On screen:** four cards, all at justinbergman.github.io/tunnels.

| Order | Lab | What it adds | Path |
| --- | --- | --- | --- |
| Start here | Basic SSH Tunnel Lab | Today’s network: -L, -R, bind addresses, sshd\_config. Nine challenges. | `/tunnels/ssh/basic/` |
| Next | Advanced SSH Tunnel Lab | Build your own network. Several SSH sessions at once, chained through earlier tunnels. | `/tunnels/ssh/advanced/` |
| Then | Non-SSH Redirection Lab | Relays without SSH: socat, ncat, nc with a named pipe, Windows netsh portproxy. | `/tunnels/redirect/` |
| Last | Tunnel/Redirection Sandbox | Everything combined, across Linux and Windows hosts. | `/tunnels/sandbox/` |

**Clicks:** none.

**Say:**

- Every lab page has a Lab menu at the top for moving between them.
- Today is the Basic lab. Do the Sandbox examples first, then the Challenges tab.
- Hints and solutions are there, but try first.

### Slide 28 · How to use the simulator

**On screen:** four cards.

1. **Type a real command.** The terminal runs on the op-station. Type `ssh user@203.0.113.10 -L …` and press Run. Listeners appear on the diagram.
2. **Send a packet.** Pick where it starts and where it’s sent, then Send packet, or Step ▸ to go one hop at a time, like the slides.
3. **Change sshd\_config.** Switch the bastion’s GatewayPorts and AllowTcpForwarding and see what the same command does now.
4. **Solve the challenges.** Each one runs test connections and shows which passed and why the others failed.

**Clicks:** none.

**Say:** switch to the simulator now and do challenge 1 (Wiki on localhost) together. The answer is `ssh user@203.0.113.10 -L 8080:10.0.0.20:80`, the command from slide 10.

### Slide 29 · Open the Basic lab

**On screen:** justinbergman.github.io/tunnels/ssh/basic/ and the three questions: where’s the listener, who can connect, where does it come out?

**Clicks:** none.

**Say:** leave this slide up while students open the lab.
