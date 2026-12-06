---
title: "TryHackMe SQ1: The Unwinnable Game (Cypher Creek) | Write-up"
description: "TryHackMe Advent of Cyber 2026 Side Quest 1 write-up: beating a client-side HMAC scoreboard, command injection, SSH key persistence, a deterministic password, and Linux privilege escalation in Cypher Creek."
---

# TryHackMe SQ1 — The Unwinnable Game: Breaking the Yeti's Ransom Portal

**An Advent of Cyber 2026 Side Quest write-up by Badr Eddine BAKENA** · THM: `Pedr0X` · Web app + Linux privesc · approximately 90 minutes

> Five people from Wareville came to Cypher Creek for a quiet break. They got a ransom portal that has sat in the town square for five years, daring anyone to beat a game nobody can win. Sheriff Hashley asked me to prove what was really going on. So I stopped trying to win the game and started taking apart the machine behind it — one flag, one misplaced trust, at a time.

!!! info "Room details"
    **Room:** [SQ1 — The Unwinnable Game](https://tryhackme.com/room/sq1-the-unwinnable-game-se4d)
    **Event:** TryHackMe — Advent of Cyber 2026, Side Quest 1 (Cypher Creek)
    **Targets:** SSH on `22`, a Python web app on `31337`
    **Focus:** client-side logic abuse, command injection, SSH key persistence, enumeration, cracking a deterministic password, Linux privilege escalation

!!! warning "A note on flags and lab values"
    I have deliberately left the five `THM{…}` flag values out of this write-up — the point is *how* each step was done, not handing over the answers. Lab-specific values like the target IP and the operator password change every time the box is deployed, so I show them as placeholders such as `<TARGET-IP>` and `<OPERATOR-PASSWORD>`. Screenshots that revealed a flag or the operator password have been redacted. A short spoiler map lives on the separate [answer-key page](answer-key.md).

## The case

Five years ago, ransomware tore through Cypher Creek — tills, records, everything locked. Ever since, a "Ransom Portal" has sat on a machine in the town square, promising the files back to anyone who can beat its game. Nobody ever has. Sheriff Hashley put it plainly: every soul in town has lined up for that game, and not one has won.

The twist the room states outright is that you *don't* win by playing fair. You win by refusing to play the game at all and breaking into the machine behind the portal. So I treated each of the five flags as a chapter of the same story: cheat the game, get onto the box, read what it left behind, crack its predictable recipe, and unmask whoever is really running the relay.

Every chapter turned out to punish a different kind of misplaced trust. That became the thread I followed all the way to root.

## 1. Recon

I started with a full port scan to see what the box exposes:

```bash
nmap -sV -sC -p- <TARGET-IP>
```

What this does: `nmap` lists which network "doors" (ports) are open and tries to name the software behind each one. `-p-` checks all 65,535 ports, `-sV` grabs version information, and `-sC` runs a set of basic scripted checks.

![Nmap scan of the Cypher Creek target showing SSH and a Python web app](assets/images/01-nmap-scan.webp)

*Two doors open: OpenSSH on 22, and a Werkzeug/Python HTTP app on 31337 titled "Cypher Creek Ransom Portal".*

Two services mattered:

| Port | Service | Why it matters |
|---|---|---|
| 22 | OpenSSH 9.6p1 (Ubuntu) | A stable way back in *if* I can plant a key later |
| 31337 | Werkzeug `httpd` (Python 3.12) | The Ransom Portal — where the whole quest starts |

The web app on `31337` is the obvious starting point. One thing to flag up front: partway through I had to restart the lab (more on that in chapter 2), which handed me a new target IP. If the screenshots show two different addresses, that is why — nothing about the method changed, only the address.

## 2. Beating the unbeatable game

The portal is a whack-a-mole game: click the Yeti before he vanishes. Sheriff Hashley sets the scene, and the board invites you to play.

![The Yeti's Ransom Portal home page with the whack-a-mole grid](assets/images/02-ransom-portal-home.webp)

*The portal front page. "Beat his game and your files come back, free." The grid is a 3×3 whack-a-mole board.*

It is built to be impossible to win by skill — the time you get to click shrinks every round, so within a few rounds the Yeti is gone before you can move. The window for each round is literally `1000 * 0.75^(round-1)` milliseconds, collapsing fast. I did not try to get faster. I went looking for where the score is actually decided.

### Where the score lives

Viewing the page source, the portal loads two scripts: `/static/sha256.js` and `/static/game.js`. Anyone can download both.

![Page source of the portal showing the two linked static scripts](assets/images/03-page-source-scripts.webp)

*The page source links `/static/sha256.js` and `/static/game.js` at the bottom of the body — both fetchable.*

```bash
wget http://<TARGET-IP>:31337/static/sha256.js
wget http://<TARGET-IP>:31337/static/game.js
```

![Downloading both game scripts with wget](assets/images/04-download-game-scripts.webp)

*Pulling both scripts down locally so I can read them properly.*

Reading `game.js`, the score is calculated entirely in the browser, and when the game ends it is signed with an HMAC and POSTed to the server. The first line of the file is already the whole story:

![The top of game.js showing the hardcoded SCORE_SECRET constant](assets/images/06-game-js-score-secret.webp)

*`game.js` opens by defining `SCORE_SECRET` — the signing key, shipped to every visitor.*

```javascript
const SCORE_SECRET = "yeti-loves-round-numbers";
```

Further down, `submitScore()` takes whatever score it is given, signs it, and sends it:

![The submitScore function in game.js computing an HMAC over the score](assets/images/07-submitscore-hmac.webp)

*`submitScore()` computes `hmacSha256Hex(SCORE_SECRET, String(finalScore))` and POSTs `{ score, sig }` to `/api/score`. A `won` response redirects to `/vault`.*

```javascript
const sig = hmacSha256Hex(SCORE_SECRET, String(finalScore));
```

**What an HMAC is, in plain terms:** think of a tamper-proof wax seal on a letter. You mix the message with a secret and run it through a hash function; the result is a signature the server can re-check. The entire point is that *only the server knows the secret*, so only the server can make a valid seal. That is what lets the server trust a value it did not calculate itself.

So this is not really a problem with the score being in the browser. It is that the seal **and** the secret are both in my hands. I can sign any score I want, and the server has no way to tell my forgery apart from a genuine result. You can even watch a real request go out — the request payload carries `score` and a `sig` hex digest:

![Browser Network panel showing the score request payload with score and signature](assets/images/05-score-request-payload.webp)

*A normal game-over request to `/api/score`: the body is `{ score, sig }`, the signature being the HMAC the client just computed.*

### Forging a winning score

The page already has the signing function and the secret loaded in memory, so there was nothing for me to write. I opened the browser Developer Console (F12) and called the game's own submit function with an absurd score:

```javascript
submitScore(9999999999999999)
```

The server replied `won: true` and redirected me to `/vault`, where the first flag was waiting.

![The vault page after submitting a forged score, with the first flag redacted](assets/images/08-forged-score-vault.webp)

*"Impossible. But here you are." The forged score from the console opened the vault — flag redacted. The page is also a "File recovery" form, which is the next lead.*

That matches the story exactly: you beat the Yeti's game not by playing it, but by refusing to.

!!! success "Flag 1 — captured"
    Obtained by forging a signed score from the browser console. The lesson is in its wording: never trust a client-side scoreboard. Validation that matters belongs on the server.

### Why this is the flaw

The server delegated an authorization decision — "did this player win?" — to code running on the player's machine, and then shipped the one secret that was supposed to make that decision trustworthy. A signature only proves anything if the signer alone holds the key. The fix is to keep scoring (or at least the secret) on the server, and to treat anything the client sends as a claim to be verified, never as fact.

## 3. Getting the first foothold

The `/vault` page is a "File recovery" form: *"Enter a household to recover its files from the Cypher Stream."* The moment a form claims to "recover" something by name, I want to know what it runs behind the scenes.

### Finding command injection

I typed a deliberately broken input, and the error message handed me the backend command outright:

![Error message leaking the backend recover.sh path and the appended input](assets/images/15-leaked-backend-path.webp)

*An invalid input is reflected straight back: `Command '/opt/cypher-stream/recover.sh ; dddd' returned non-zero exit status 127`. My input is appended onto the script.*

So my input is tacked directly onto `/opt/cypher-stream/recover.sh`. That is textbook command injection. I confirmed it with the smallest possible test — a separator and a `whoami`:

![File recovery form output showing the whoami result relay](assets/images/09-command-injection-whoami.webp)

*After the recovery output, the injected `whoami` returns `relay` — my commands run as the `relay` user.*

**What command injection is:** the server builds a command like `recover.sh yourinput` and runs it in a shell. If it does not sanitize the input, I can append my own commands. In a shell, a semicolon `;` means "and then run this next." The injection is real, and it runs as `relay`.

### Why I didn't use a reverse shell

My first instinct was a reverse shell — getting the box to connect back to me for a live session. But the injected commands were killed after roughly ten seconds, so the shell kept dying before I could do anything useful. Rather than fight the timeout, I went for something that outlives it: **SSH key access**.

**What an SSH key is:** instead of a password, SSH can authenticate with a key pair — a private key I keep, and a matching public key. If the server lists my public key in a user's `~/.ssh/authorized_keys`, I can log in as that user any time with the private key. SSH was open on port 22 and allowed key login, so if I could write my public key into `relay`'s `authorized_keys`, I would turn a flaky 10-second foothold into a real session.

### Planting the key

**Step 1 — generate a key pair on my own machine:**

```bash
ssh-keygen -t rsa -b 4096 -f ./sq1_key -N ""
```

![Generating a 4096-bit RSA key pair and printing the public key](assets/images/11-generate-ssh-keypair.webp)

*A fresh 4096-bit RSA pair. `sq1_key` stays with me; `sq1_key.pub` is what I need to get onto the box.*

**Step 2 — create the `.ssh` directory on the target through the injection.** I switched to Burp Repeater here, because it lets me hand-edit the raw request and resend it precisely:

```text
household=x; mkdir -p /home/relay/.ssh; chmod 700 /home/relay/.ssh; echo done
```

![Burp Repeater request creating the relay .ssh directory via injection](assets/images/10-burp-create-ssh-dir.webp)

*The injected command creates `/home/relay/.ssh` with `700` permissions. The response echoes `done`.*

**Step 3 — append my public key and lock the file down:**

```text
household=x; echo "ssh-rsa AAAA…my_public_key…" >> /home/relay/.ssh/authorized_keys; chmod 600 /home/relay/.ssh/authorized_keys; cat /home/relay/.ssh/authorized_keys
```

![Burp Repeater request appending the public key to authorized_keys](assets/images/12-burp-append-authorized-key.webp)

*The key is written and `cat` reads it back so I can confirm it landed intact — which is where the encoding problems showed up.*

### Two encoding gotchas that cost me time

Both of these fail *silently*, which is exactly why they are worth getting right.

**`&` chops the request in half.** A form body is sent as `name=value&name2=value2`, so a raw `&` is read as "here comes a new field." That means a payload using `mkdir … && chmod …` got cut at the `&&`. The fix was simple: separate commands with `;` instead of `&&`.

**`+` turns into a space.** In a URL-encoded form body, `+` decodes to a space on the server. An SSH public key's base64 text is full of `+` characters, so they became spaces, the key was corrupted, and SSH answered `Permission denied (publickey)`. The fix was to properly URL-encode the payload so every `+` becomes `%2B` — in Burp, select the text and press `Ctrl+U`.

**URL-encoding, briefly:** it is a way of writing characters that have a special meaning (space, `+`, `&`) as a `%` plus a code, so they survive the trip to the server. A space becomes `%20`, a `+` becomes `%2B`.

!!! danger "An incident I'll own up to"
    One malformed injected command accidentally deleted the `relay` home directory. I had to restart the lab, which assigned a **new target IP** — that is the IP change I mentioned in recon. The method was unaffected, but it is a genuine reminder to understand exactly what a payload does before firing it at a box you do not fully control. I am leaving it in because it explains why later screenshots show a different address.

### Logging in and the user flag

Once the key was encoded correctly, SSH let me straight in:

```bash
ssh -i sq1_key relay@<TARGET-IP>
```

![Successful SSH login as relay landing in a stable shell](assets/images/13-ssh-login-relay.webp)

*A real, stable session as `relay@tryhackme-2404` — not the timed form. This is the difference persistence makes.*

The user flag was sitting in the home folder:

```bash
cat user.txt
```

![The relay user flag read over SSH, value redacted](assets/images/14-user-flag.webp)

*`cat user.txt` returns the second flag (redacted).*

!!! success "Flag 2 — captured"
    Command injection in the recovery form gave me code execution as `relay`; an SSH key turned that into a durable login and the user flag.

## 4. The relay left notes to itself

With a proper shell as `relay`, I moved on to enumeration — looking around for anything useful. The leaked path from the last chapter pointed me straight at `/opt/cypher-stream/`, so I started there:

```bash
cd /opt/cypher-stream/
ls
```

The directory held exactly the kind of thing that enumeration lives for:

```text
flag_enum.txt  keygen.py  queue  recover.sh  relay-maintenance-runner.py
```

A flag file was sitting right in the open:

```bash
cat flag_enum.txt
```

![Listing /opt/cypher-stream and reading flag_enum.txt, value redacted](assets/images/16-enum-flag-enum-txt.webp)

*The relay's working directory, and the third flag read straight out of `flag_enum.txt` (redacted).*

!!! success "Flag 3 — captured"
    Found by enumerating `/opt/cypher-stream/`. The flag's wording is itself the lesson: during enumeration, the clue is often in the comments — the notes developers leave inside their own files.

That is not a throwaway line. It told me to actually *read* the rest of these files instead of grabbing the flag and moving on — which is exactly where the next step was hiding.

## 5. The same recipe, every time

`keygen.py` describes itself, in its own comments, as an "operator key rotation utility." It generates the password for a maintenance account called `operator`, and the comments proudly call it *deterministic*. That word is the entire weakness.

**Deterministic** means the same inputs always produce the same output, with no randomness. For a password, that is dangerous: if I know the ingredients, I can reproduce it exactly.

Here is the heart of the script:

```python
ROTATION_SALT = "ransommit-cypher-2026"

def operator_password() -> str:
    hostname = socket.gethostname()
    digest = hashlib.sha256((hostname + ROTATION_SALT).encode()).hexdigest()
    return digest[:16]
```

The password is just `sha256(hostname + salt)` cut to the first 16 characters — and both ingredients are knowable. The salt is written in plain text inside the readable script, and the hostname I can read myself (it is in my shell prompt: `relay@tryhackme-2404`).

**A note on SHA-256:** it is a one-way scrambler — the same input always gives the same output, and you cannot easily reverse it. That is fine for *checking* data, but it hides nothing when the inputs are known, which is precisely the situation here. Hashing a predictable value does not make it secret.

Because the script reads the hostname itself, I did not have to reconstruct anything. I just ran it on the box:

```bash
python3 keygen.py
```

![Reading keygen.py and running it to print the operator password, output redacted](assets/images/17-keygen-operator-password.webp)

*`keygen.py` in full, then running it. The printed `<OPERATOR-PASSWORD>` at the bottom is redacted — it is deterministic, so publishing it would be a spoiler.*

Then I switched to the `operator` account with `su` ("switch user") and that password, and read the fourth flag from its home folder:

```bash
su operator
# Password: <OPERATOR-PASSWORD>
cd ~
cat operator.txt
```

![Switching to the operator user and reading operator.txt, value redacted](assets/images/18-su-operator-flag.webp)

*`su operator` with the reproduced password, then the fourth flag (redacted) from `operator.txt`.*

!!! success "Flag 4 — captured"
    Reproduced the operator's deterministic password from `keygen.py` and switched users. A password built from known ingredients with no genuine randomness is not a secret — it is a recipe.

**Story breadcrumb:** the script's comment is signed `(B.)` — which I read as *Bandit Yeti*, pointing toward the final chapter. Worth keeping in mind.

## 6. Who really runs the relay?

The `operator` account is deliberately weak, and a `README` in its home folder explained exactly how — and, without meaning to, how to get past it:

![The operator README explaining the maintenance directory mechanism](assets/images/19-operator-readme-note.webp)

*The note: operator gets no sudo, but anything dropped into `maintenance/` "gets picked up and actioned within a few seconds." Signed `(Y.)`.*

The note, in short:

> You don't get sudo. You know why. Whatever needs doing that requires root, a restart, a cleanup, a config reload, drop it in `maintenance/` and it gets picked up and actioned within a few seconds. Don't make me regret this. **(Y.)**

So `operator` has no sudo — it cannot directly run admin commands — but something running as **root** automatically runs any script dropped into the `maintenance/` folder, within seconds. That something is the `relay-maintenance-runner.py` I saw back in chapter 4.

**Why this is the flaw:** it is privilege escalation through a trusted folder. A powerful user (root) blindly runs scripts that a weaker user (`operator`) is allowed to write. So the weaker user can write a script that does *anything*, and root will run it for them. It is a mailroom where the manager acts on any letter dropped in one box, no questions asked — if you can reach the box, you can direct the manager.

So I wrote a tiny script that copies the root-only flag somewhere I can read it:

```bash
nano maintenance/root.sh
```

```bash
#!/bin/bash
cat /root/root.txt > /home/operator/rootFlag
```

![The maintenance root.sh script being written to copy the root flag](assets/images/20-maintenance-root-script.webp)

*A two-line script dropped into `maintenance/`: read the root flag, write it where `operator` can reach it.*

I made it executable and waited a few seconds for root's runner to pick it up:

```bash
chmod +x maintenance/root.sh
```

Root ran my script, and the result appeared in `operator`'s home folder:

```bash
cat rootFlag
```

![Making the script executable and reading the root flag it produced, value redacted](assets/images/21-root-flag.webp)

*Root executed the dropped script; the fifth flag (redacted) appears in `rootFlag`.*

!!! success "Flag 5 (root) — captured"
    The root-run maintenance automation trusted a folder a lower-privileged user could write to. That trust is what handed me root. The final flag's wording says it all: the Yeti's helper trusted too soon.

## 7. Attack-chain timeline

| # | Step | What it exploited | Result |
|---:|---|---|---|
| 1 | Scanned the box | — | Found SSH (22) and the portal (31337) |
| 2 | Read `game.js`, forged a signed score from the console | Client-side scoring + leaked HMAC secret | Vault opened → **flag 1** |
| 3 | Broke the `/vault` recovery form, confirmed as `relay` | Command injection | Code execution as `relay` |
| 4 | Planted an SSH key (fixing `&` and `+` encoding) | Writable `authorized_keys` via injection | Stable SSH session → **flag 2** |
| 5 | Enumerated `/opt/cypher-stream/` | Exposed flag file | **flag 3** |
| 6 | Reproduced the operator password from `keygen.py`, `su`'d across | Deterministic password | Operator account → **flag 4** |
| 7 | Dropped a script into the operator's root-run `maintenance/` folder | Writable privileged execution path | Root flag → **flag 5** |

Between steps 4 and 5 I also accidentally wiped the `relay` home directory and restarted the lab, which is why the target IP changes partway through the screenshots.

## 8. Vulnerability summary

| Vulnerability | Where | Impact | Fix |
|---|---|---|---|
| Client-side trust + leaked secret | `game.js` scoreboard | Forge any "win" | Score and validate server-side; never ship the signing secret |
| Command injection | `/vault` recovery form → `recover.sh` | Code execution as `relay` | Never pass user input to a shell; use argument arrays / allow-lists |
| SSH key persistence | `relay` `authorized_keys` writable via injection | Durable foothold | Remove the injection; restrict who can write `~/.ssh` |
| Deterministic secret | `keygen.py` | Reproducible operator password | Use real randomness (CSPRNG); never derive secrets from known inputs |
| Writable root-run folder | `maintenance/` + `relay-maintenance-runner.py` | Privilege escalation to root | Lock folder permissions; validate/sign what the runner executes |

## 9. What I took away from this room

1. **Don't trust anything the browser decides.** A score — or a signature — means nothing if the secret behind it ships to the client too. Checks that matter belong on the server.
2. **User input in a command is a loaded gun.** Command injection gave me the box, and small encoding details (`&`, `+`) decided whether a payload landed or silently broke.
3. **Stable access beats a fragile shell.** When a timeout kept killing my reverse shell, an SSH key turned a flaky foothold into a real session.
4. **Read the comments.** More than once, a file's own notes handed me the next step — the enumeration flag said so outright.
5. **Deterministic secrets aren't secrets.** A password built from known ingredients with no randomness can be reproduced by anyone who can read the recipe.
6. **Automation that runs other people's scripts as root is privilege escalation waiting to happen.** Trusting a writable folder is the same as trusting whoever can write to it.

## Final thoughts

The fun of this one is that every chapter punishes a different kind of misplaced trust — trusting the browser, trusting user input, trusting a predictable recipe, trusting a folder. Chained together, they take you from a game you cannot win to full control of the machine behind it. The breadcrumbs `(B.)` and `(Y.)` tie it all back to the Bandit Yeti, which is a nice touch for a side quest that is really a story about who was pulling the strings the whole time.

Thanks for reading. The room is available on [TryHackMe — SQ1: The Unwinnable Game](https://tryhackme.com/room/sq1-the-unwinnable-game-se4d).

---

[Open the answer key (spoilers)](answer-key.md)
