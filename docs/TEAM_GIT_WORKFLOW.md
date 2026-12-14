# Team Git Workflow — CN Semester Project

**Project:** Full Network Integration Using OSPF, DHCP, DNS, NAT and Access Control
**Repository:** https://github.com/MAbbas1227/CN-Semester-Project
**Default branch:** `main`

| Member | Roll No. | Work | Branch |
|---|---|---|---|
| M. Abbas | 23P-90046 | Topology, router addressing, OSPF, static routing | `feature/abbas-ospf-static-routing` |
| Alam Zeb | 22P-9266 | DHCP, DHCP Relay, DNS | `feature/alam-dhcp-dns` |
| Saif ur Rehman | 23P-0635 | NAT, ACL, testing, documentation | `feature/saif-nat-acl` |

All commands below are for **Windows PowerShell**. Type them one line at a time.

---

## 1. Git in plain words

| Term | Meaning |
|---|---|
| **Repository (repo)** | The project folder plus its full history. One copy lives on GitHub; each of us has a copy on our own laptop. |
| **Branch** | Your own private line of work inside the repo. Changes on your branch do not affect anyone else until they are merged. |
| **Commit** | A saved snapshot of the files you chose, with a message saying what you did. Commits stay on your laptop until you push. |
| **Push** | Upload your commits from your laptop to GitHub. |
| **Pull** | Download the newest commits from GitHub into your laptop. |
| **Pull Request (PR)** | A request on GitHub saying "please review my branch and add it to `main`". The team can read the changes and comment before anything is merged. |
| **Merge** | Combining one branch's commits into another, e.g. your finished branch into `main`. |
| **Merge conflict** | Two people changed the same part of the same file differently, and Git cannot decide which one to keep. A person must choose. With the Packet Tracer `.pkt` file, Git can **never** combine the two versions (see section 7). |

## 2. Team rules

1. **Never commit or push directly to `main`.** Work only on your own branch.
2. Push **only your own branch**.
3. Stage **only your own files**: never use `git add .` or `git add -A` (this replaces Rule 3 in the README).
4. Every change reaches `main` through a **Pull Request** that another member has reviewed.
5. Nobody merges their own PR without the team's OK. Never use `--force`.
6. The Packet Tracer file is edited by **one person at a time** (section 7).

### Who owns which files

| Owner | Files |
|---|---|
| Abbas | `Configurations/Abbas/*`, `Configurations/Saif/Static-Routes.txt` (R3 default route), `Documentation/IP-Addressing.md`, `Documentation/Network-Topology.md` |
| Alam | `Configurations/Alam/DHCP.txt`, `Configurations/Alam/DHCP-Relay.txt`, `Configurations/Alam/DNS.txt` |
| Saif | `Configurations/Saif/NAT.txt`, `Configurations/Saif/ACL.txt`, `Configurations/Saif/External-Server.txt`, testing documents |
| Shared (coordinate first) | `Packet-Tracer/Enterprise-Network.pkt`, `README.md`, `Documentation/Progress-Checklist.md` |

Never delete or overwrite `Packet-Tracer/Backup/topology-original.pkt`.

---

## 3. One-time setup (each member, once per laptop)

**3.1 Install Git** from https://git-scm.com/download/win (keep the default options).

**3.2 Tell Git who you are** (use your own name and the email of your GitHub account):

```powershell
git config --global user.name "Your Name"
git config --global user.email "your-github-email@example.com"
```

**3.3 Get GitHub access.** Abbas must add you as a collaborator: GitHub → repository → **Settings → Collaborators → Add people**. Accept the invitation email. Without it, `git push` is refused.

**3.4 Download the project** (skip this step if the folder already exists on your laptop):

```powershell
mkdir E:\CN_project
cd E:\CN_project
git clone https://github.com/MAbbas1227/CN-Semester-Project.git
```

The first push opens a GitHub sign-in window. Sign in there; never type your password into a file.

---

## 4. Alam Zeb — DHCP, DHCP Relay and DNS

### Before you start

Your DHCP/DNS work needs Abbas's routing (OSPF) to be inside the Packet Tracer file. **Wait until Abbas's Pull Request `feature/abbas-ospf-static-routing` has been merged into `main`**, then begin step 4.1. Abbas will message the group when it is merged.

### 4.1 Open the project folder

```powershell
cd E:\CN_project\CN-Semester-Project
```

### 4.2 Get the latest `main`

```powershell
git switch main
git pull origin main
```

Check that the newest commit includes Abbas's routing work:

```powershell
git log --oneline -5
```

You should see `feat(abbas): complete OSPF and static routing implementation` in the list.

### 4.3 Create your own branch

```powershell
git switch -c feature/alam-dhcp-dns
git status
```

`git status` must say `On branch feature/alam-dhcp-dns` and `nothing to commit, working tree clean`.

### 4.4 Do your work

1. Post in the team group: **"I am editing Enterprise-Network.pkt now (DHCP/DNS)."** (section 7)
2. Open `Packet-Tracer\Enterprise-Network.pkt` in Packet Tracer.
3. Configure on **Server0** (192.168.40.10): DHCP service, pools for Dept 1/2/3, DNS service and records.
4. Configure DHCP Relay (`ip helper-address 192.168.40.10`) on the router LAN interfaces: **R1 G0/2, R2 G0/2, R3 G0/2**. These are routers, so tell Abbas which commands you entered.
5. Set PC0–PC5 to DHCP and test (`ipconfig /all`, `ping`, `nslookup`).
6. Save in Packet Tracer (**File → Save**, same file name).
7. Write the commands/settings you used into your three files:
   `Configurations\Alam\DHCP.txt`, `Configurations\Alam\DHCP-Relay.txt`, `Configurations\Alam\DNS.txt`.

### 4.5 Check which files changed

```powershell
git status
```

You should see only your three files and `Packet-Tracer/Enterprise-Network.pkt`. If other files appear that you did not mean to change, ask before going on.

### 4.6 Review your changes

```powershell
git diff
```

Use the arrow keys to scroll; press `q` to quit. (The `.pkt` file only shows "Binary files differ"; this is normal.)

### 4.7 Stage only your own files

```powershell
git add Configurations/Alam/DHCP.txt Configurations/Alam/DHCP-Relay.txt Configurations/Alam/DNS.txt
git add Packet-Tracer/Enterprise-Network.pkt
git status
```

The staged files appear under **"Changes to be committed"**. Anything under "Changes not staged" or "Untracked" will **not** be committed. To unstage a file added by mistake:

```powershell
git restore --staged <file>
```

### 4.8 Commit

```powershell
git commit -m "feat(alam): implement DHCP, relay and DNS"
```

### 4.9 Push your branch to GitHub

```powershell
git push -u origin feature/alam-dhcp-dns
```

After the first time, a plain `git push` is enough while you are on this branch.

### 4.10 Create a Pull Request

1. Open https://github.com/MAbbas1227/CN-Semester-Project
2. Click the yellow **"Compare & pull request"** button for `feature/alam-dhcp-dns`.
   (If it is not shown: **Pull requests → New pull request**, set **base: `main`** and **compare: `feature/alam-dhcp-dns`**.)
3. Check that it says **base: main ← compare: feature/alam-dhcp-dns**.
4. Title: `DHCP, DHCP Relay and DNS (Alam Zeb)`.
   Description: what you configured, and which tests passed (only tests you actually ran).
5. Under **Reviewers**, choose MAbbas1227 (and Saif, if listed).
6. Click **Create pull request**.

### 4.11 Ask the team to review

Post the PR link in the group. **Do not click "Merge pull request" yourself.** The team reviews, and the PR is merged only after everyone agrees. If changes are requested, fix them on your branch, then:

```powershell
git add <the files you fixed>
git commit -m "fix(alam): <what you fixed>"
git push
```

The PR updates automatically.

### 4.12 If `main` gets new work while you are still working

Commit your own work first (4.7–4.8), then:

```powershell
git switch main
git pull origin main
git switch feature/alam-dhcp-dns
git merge main
git push
```

If Git reports a **conflict on `Enterprise-Network.pkt`**, Git cannot combine the two versions. Stop and tell the team, then follow section 7.3. For conflicts in text files, open the file: Git marks both versions between `<<<<<<<`, `=======` and `>>>>>>>`. Keep the correct lines, delete the markers, then:

```powershell
git add <file>
git commit
git push
```

Never use `git push --force` or `git rebase` on shared branches.

---

## 5. Saif ur Rehman — NAT and ACL

Same steps as section 4, with these names:

```powershell
cd E:\CN_project\CN-Semester-Project
git switch main
git pull origin main
git switch -c feature/saif-nat-acl
git status
```

Work: NAT/PAT and ACL on **R3** and other routers as designed. Start only after Alam's PR is merged, because NAT/ACL tests need DHCP and DNS working. Then:

```powershell
git status
git diff
git add Configurations/Saif/NAT.txt Configurations/Saif/ACL.txt
git add Packet-Tracer/Enterprise-Network.pkt
git commit -m "feat(saif): implement NAT/PAT and ACL"
git push -u origin feature/saif-nat-acl
```

Open a Pull Request **base: `main` ← compare: `feature/saif-nat-acl`** and ask for review.

## 6. Abbas — routing (already pushed)

```powershell
git switch feature/abbas-ospf-static-routing
git status
git add <your own files>
git commit -m "feat(abbas): <what changed>"
git push
```

Open the PR **base: `main` ← compare: `feature/abbas-ospf-static-routing`**, and announce in the group when it is merged.

---

## 7. The Packet Tracer file (`.pkt`), most important

`Enterprise-Network.pkt` is a binary file. Git **cannot** combine two people's changes to it: one version always replaces the other. To avoid losing work:

### 7.1 One editor at a time (turn order)

| Order | Who | Starts from |
|---|---|---|
| 1 | Abbas: routing | done; PR to `main` |
| 2 | Alam: DHCP, relay, DNS | `main` **after** Abbas's PR is merged |
| 3 | Saif: NAT, ACL | `main` **after** Alam's PR is merged |

### 7.2 Lock and unlock in the group chat

- Before opening the file to edit: **"LOCK: I am editing Enterprise-Network.pkt."**
- After your PR is merged: **"UNLOCK: Enterprise-Network.pkt is free, merged into main."**
- Nobody else edits the `.pkt` while it is locked. Others may still edit their own `.txt` and documentation files.

Also:
- Always `git pull origin main` **before** opening the file.
- Keep the same file name. Do not upload "Enterprise-Network (2).pkt" or similar copies.
- Before a big change, make a personal backup copy **outside** the repository folder.
- Write every command you enter in Packet Tracer into your `Configurations/<Name>/` files. Then, if the `.pkt` ever has to be redone, the work can be re-entered.

### 7.3 If two people changed the `.pkt` anyway

During `git merge main` (section 4.12), Git reports a conflict on the `.pkt`. Do **not** try to edit the file. Instead:

```powershell
git checkout --theirs -- Packet-Tracer/Enterprise-Network.pkt
```

This keeps the version from `main` (already reviewed). Then open it in Packet Tracer, re-enter **your** settings from your `Configurations/<Name>/` files, save, and finish:

```powershell
git add Packet-Tracer/Enterprise-Network.pkt
git commit -m "merge main and re-apply <your feature> to Enterprise-Network.pkt"
git push
```

---

## 8. Quick checklist before every push

- [ ] `git status` shows I am on **my** branch (not `main`).
- [ ] I staged only **my** files (no `git add .`).
- [ ] `git diff --cached` shows what I expect.
- [ ] The commit message says what I did.
- [ ] If I changed the `.pkt`: I announced the lock and saved in Packet Tracer before committing.
