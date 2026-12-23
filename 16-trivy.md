# 16 — Trivy

Trivy is a vulnerability scanner. A *vulnerability* is a known security flaw in a piece of software, and each one is published with an ID number so that everyone can refer to the same flaw. Here, Trivy checks the three container images this Pi runs (OpenClaw, n8n, and Vaultwarden) against a database of known flaws. It also checks how each image was built, and it checks the two `.env` files for credentials in recognizable formats. A weekly job emails you only when something new appears that can be fixed, and stays silent otherwise.

**Prerequisites:** [08 — Docker](08-docker.md) complete, the stacks from [09 — OpenClaw + n8n](09-openclaw-n8n.md) and [10 — Vaultwarden](10-vaultwarden.md) running (they are what gets scanned), and [12 — Lynis](12-lynis.md) complete (notification layer).

---

## How to read this guide

- Every value that differs between readers is written as a `YOUR_THING` placeholder. The table below lists all of them. Replace each one before you run the command or save the file that contains it.
- Boxes that start with **On this Pi** describe what happened on the author's own Pi: measurements, results, and one incident. They are examples, not instructions, and your numbers will differ.
- Each technical term and acronym is explained the first time it appears, and not again afterwards.

| Placeholder | What to put there | Where it appears |
|---|---|---|
| `YOUR_USER` | Your Linux username (run `whoami` to see it) | Both scripts and the cron lines |
| `YOUR_EMAIL` | The address that should receive the alerts | Both scripts |
| `YOUR_UID:YOUR_GID` | Your numeric user ID and group ID, printed by `id -u` and `id -g`, joined by a colon (often `1000:1000`) | The weekly script |
| `YOUR_TRIVY_VERSION` | The Trivy release you chose, for example `1.2.3` | The verify command and `pinned.env` |
| `YOUR_TRIVY_DIGEST` | The digest printed by the verify step (explained below) | Several commands and `pinned.env` |
| `YOUR_COSIGN_DIGEST` | The digest printed when you pull cosign (explained below) | The verify commands and `pinned.env` |
| `YOUR_REVIEW_DATE` | The date, written `YYYY-MM-DD`, on which you want to review an accepted risk again | The ignore file |
| `YOUR_BACKUP_DATE` | The date in the name of your backup folder (the backup step prints it) | The cleanup step |

The manual commands in this guide use `$(id -u):$(id -g)` wherever a numeric user and group ID is needed. Your shell replaces it with your own IDs, so those commands need no editing.

---

## Crash course

### What Trivy scans here

| Scanner | What it looks at | Example finding |
|---|---|---|
| Vulnerabilities | The list of packages inside each image, compared with a database of known flaws | A library in the n8n image with a known flaw that has a fix |
| Image configuration | How the image was built, not what is inside it | `DS-0002`: the image runs as `root` by default |
| Secrets | Files you point it at (here, the two `.env` files) | A GitHub or AWS token written in a recognizable format |

### How a scan works

1. Trivy downloads a vulnerability database and keeps it in a cache folder.
2. Trivy reads the package lists inside an image. It never runs the image, and it never looks at your running containers.
3. Trivy compares each installed package version with the database. It reports every package with a known flaw, the version that fixes it, and a severity rating.

### Terms used in this guide

- **CVE** stands for Common Vulnerabilities and Exposures. A CVE ID such as `CVE-2026-123158` is the public number of one specific flaw. An *advisory* is the published description of a flaw. Software installed through npm (the package manager for Node.js programs, which both n8n and OpenClaw are) also appears under `GHSA-` IDs, which come from GitHub's advisory database.
- **Severity** is a rating from `LOW` through `MEDIUM` and `HIGH` to `CRITICAL`. This guide reports only `HIGH` and `CRITICAL`.
- **Installed version** is the version inside your image, and **fixed version** is the first version in which the flaw is patched. A finding that has a fixed version is *fixable*.
- **KEV** stands for Known Exploited Vulnerabilities. It is a catalog kept by CISA (the US Cybersecurity and Infrastructure Security Agency) of flaws with reliable evidence that attackers are using them right now [49].
- **EPSS** stands for Exploit Prediction Scoring System. It is a score between 0 and 1, updated daily, estimating the probability that exploitation attempts will be seen for a flaw within the next 30 days [46]. It measures likelihood, not damage.
- **Baseline** means the saved results of a first run, which later runs are compared against.

Trivy does not print KEV or EPSS values, so [Reading findings](#reading-findings) shows how to look them up yourself.

### What Trivy cannot do

- It does not scan Docker Compose files. This was tested with a deliberately bad compose file, and nothing was reported. The image configuration checks only see the defaults built into an image, so a `user:` line in your compose file is invisible to them.
- It does not know whether a vulnerable package is actually used. It reports what is installed, not what is reachable.
- The secret scanner only recognizes known token formats. A plain line such as `ADMIN_PASSWORD=...` was not flagged in testing. A clean secret scan therefore does not mean there are no passwords in the file.

---

## Design decisions

- **Trivy runs as a container pinned to an exact digest**, never as `:latest` and never from apt. The next section explains the terms and the reason.
- **The Docker socket is never mounted.** The socket is the control point of Docker, so anything that can reach it controls the whole machine. Images are exported to a file with `docker save` and scanned from that file instead.
- **Every run has two steps.** Step A downloads the database and is the only step that has network access. Step B does the scanning with `--network none`, read-only mounts, all Linux capabilities dropped, and an ordinary user.
- **Trivy only reports.** Nothing blocks `docker compose up`. Trivy tells you, and you decide.
- **The email contains a difference, not a list.** Each run is compared with the previous one, and only findings that are new appear in the email. The first run is saved silently as the baseline.
- **Only fixable `HIGH` and `CRITICAL` findings are reported.** The flags `--severity HIGH,CRITICAL` and `--ignore-unfixed` apply these two filters.
- **Accepted risks go in an ignore file.** Each one has a written reason and a review date.

> **On this Pi:** Without the two filters, the Vaultwarden image alone produced 550 findings instead of 122.

---

## Supply chain: why the image is pinned and verified

A *supply chain attack* compromises the software you download instead of attacking you directly. In March 2026 Trivy's own release pipeline was attacked in this way. A malicious `v0.69.4` was published on 19 March, as binaries, deb and rpm packages, and as images on three registries (a *registry* is a server that stores container images): GHCR (GitHub Container Registry), ECR Public (Amazon's registry), and Docker Hub. The `latest` tag on those registries also pointed at it. Malicious `v0.69.5` and `v0.69.6` images followed on Docker Hub on 22 March. The malware was an infostealer, which means a program that steals secrets. Versions `v0.69.3` and earlier were not affected, and neither were images referenced by digest. The advisory recommends verifying installs with cosign signatures [44].

Three terms explain how this guide protects against that:

- A **tag**, such as `0.76.2` or `latest`, is a label that the publisher can move to different content at any time.
- A **digest** is a long fingerprint of one exact image build. It looks like `sha256:` followed by 64 characters. It cannot be moved to different content. To **pin** an image means to refer to it by its digest instead of by a tag.
- A **signature** is a cryptographic proof, attached to an image, of who built it. **Cosign** is the tool that checks it. A valid signature from Aqua's release pipeline proves who built the image. It does not prove that the software has no bugs.

---

## Setting up the directory

Everything lives in one folder, in the same way as `~/ai-stack` and `~/vaultwarden`:

```bash
sudo apt install -y jq
mkdir -p ~/trivy/cache ~/trivy/state && chmod 750 ~/trivy
echo "UID:GID=$(id -u):$(id -g)"
```

`jq` is a command-line tool that reads JSON, a plain-text data format. Trivy's results, and the files this guide saves, are JSON. The last command prints your numeric user and group ID, which you need for the `YOUR_UID:YOUR_GID` placeholder in the weekly script.

| Path | What it is |
|---|---|
| `~/trivy/pinned.env` | The pinned Trivy and cosign digests |
| `~/trivy/.trivyignore.yaml` | Accepted risks, each with a reason and a review date |
| `~/trivy/cache/` | The vulnerability database |
| `~/trivy/state/` | The previous run's results, the run log, and the `last-success` timestamp |
| `~/trivy/trivy-weekly.sh` | The weekly job |
| `~/trivy/trivy-heartbeat.sh` | The monthly "still running" email |

---

## Pulling and verifying Trivy

Choose a Trivy release from Trivy's releases page on GitHub. Pick the newest one, and never one of the compromised versions named above. Write its version down as `YOUR_TRIVY_VERSION`.

> **On this Pi:** The release was `0.76.2`.

First pull cosign. It runs as a one-off container, so nothing is installed on the Pi. Run the command below, and note the digest it prints for cosign. That value is your `YOUR_COSIGN_DIGEST`, without the `ghcr.io/sigstore/cosign/cosign@sha256:` prefix.

```bash
docker pull ghcr.io/sigstore/cosign/cosign:v3.1.4 && docker image inspect ghcr.io/sigstore/cosign/cosign:v3.1.4 --format '{{join .RepoDigests "\n"}}' && docker run --rm --network none ghcr.io/sigstore/cosign/cosign:v3.1.4 version
```

Next verify the Trivy release. The `--certificate-identity-regexp` option says the signature must come from a workflow inside Aqua's own GitHub repository, and `--certificate-oidc-issuer` says it must have been created by GitHub Actions. Replace the two placeholders first:

```bash
docker run --rm --cap-drop ALL --security-opt no-new-privileges --read-only --tmpfs /tmp -e HOME=/tmp ghcr.io/sigstore/cosign/cosign@sha256:YOUR_COSIGN_DIGEST verify --certificate-identity-regexp 'https://github\.com/aquasecurity/trivy/\.github/workflows/.+' --certificate-oidc-issuer 'https://token.actions.githubusercontent.com' -o json ghcr.io/aquasecurity/trivy:YOUR_TRIVY_VERSION | jq '.[0] | {ref: .critical.identity, digest: .critical.image, optional}'
```

The output shows the signer, which should be a workflow file in `aquasecurity/trivy`, and the image digest. **That digest is your `YOUR_TRIVY_DIGEST`.**

Now confirm that the check can fail, because a verification that accepts everything is worthless. Run it once more with a wrong signer (`evil`) and the digest from the previous step. It must print an error and `exit code: 1`:

```bash
docker run --rm --cap-drop ALL --security-opt no-new-privileges --read-only --tmpfs /tmp -e HOME=/tmp ghcr.io/sigstore/cosign/cosign@sha256:YOUR_COSIGN_DIGEST verify --certificate-identity-regexp 'https://github\.com/evil/' --certificate-oidc-issuer 'https://token.actions.githubusercontent.com' ghcr.io/aquasecurity/trivy@sha256:YOUR_TRIVY_DIGEST; echo "exit code: $?"
```

> **On this Pi:** The wrong-signer check was rejected with `exit code: 1`, and the real check showed the signer `.../trivy/.github/workflows/reusable-release.yaml@refs/tags/v0.76.2`.

Pull Trivy by its digest, confirm it runs, and save both pins:

```bash
docker pull ghcr.io/aquasecurity/trivy@sha256:YOUR_TRIVY_DIGEST && docker run --rm --network none --read-only --cap-drop ALL --security-opt no-new-privileges ghcr.io/aquasecurity/trivy@sha256:YOUR_TRIVY_DIGEST --version
```

```bash
cat > ~/trivy/pinned.env << 'EOF'
TRIVY_VERSION=YOUR_TRIVY_VERSION
TRIVY_IMAGE=ghcr.io/aquasecurity/trivy@sha256:YOUR_TRIVY_DIGEST
COSIGN_IMAGE=ghcr.io/sigstore/cosign/cosign@sha256:YOUR_COSIGN_DIGEST
EOF
chmod 640 ~/trivy/pinned.env
```

---

## Downloading the database (step A)

This is the only step that needs the network. Every command in this guide that starts a container uses the same safety options, and the table after the command explains them. A *flag* is an option written after a command, such as `--network none`, and a *mount* (`-v`) makes a folder from the Pi visible inside the container.

```bash
. ~/trivy/pinned.env && docker run --rm --user "$(id -u):$(id -g)" --read-only --cap-drop ALL --security-opt no-new-privileges --tmpfs /tmp -e HOME=/tmp -v ~/trivy/cache:/cache "$TRIVY_IMAGE" image --download-db-only --skip-java-db-update --cache-dir /cache --no-progress && cat ~/trivy/cache/db/metadata.json && du -sh ~/trivy/cache
```

| Flag | What it does |
|---|---|
| `--rm` | Deletes the container when it finishes |
| `--user "$(id -u):$(id -g)"` | Runs the scanner as you, not as root |
| `--read-only` | Makes the container's own filesystem unwritable, except for the folders you mount and `/tmp` |
| `--tmpfs /tmp` and `-e HOME=/tmp` | Give the scanner a temporary scratch folder held in memory, and tell it to treat that folder as its home |
| `--cap-drop ALL` and `--security-opt no-new-privileges` | Remove all special Linux privileges, and forbid the container from gaining any |
| `--network none` | Cuts off the network (used in every step except this download) |
| `--skip-java-db-update` | Skips a separate Java database, which none of these images need |

The command prints the database's metadata file and its size, so you can see that the download worked. Make sure the SD card has several gigabytes free first: a later refresh downloads the new database while the old one is still on disk, so it can briefly need about double the space (an estimate that was not measured).

> **On this Pi:** The download was about 1.7 GB and took roughly 90 seconds. It came from `mirror.gcr.io`, with `ghcr.io` as the fallback.

---

## Scanning an image (step B)

Trivy 0.76.2 cannot read an image from standard input (the data that one command pipes into another). Both `--input -` and `--input /dev/stdin` fail, so the image is first saved to a file with `docker save`, and that file is mounted read-only into the scanner. A file saved this way is a *tar* archive, the Linux format for bundling many files into one.

> **On this Pi:** The first attempt used `--input -` and stopped with `open -: no such file or directory`. The second used `--input /dev/stdin` and failed with a message that a blob could not be found in the tar. Saving the image to a file first worked.

Run the scan on one image to see it work. The tar is mounted as `/in/vaultwarden.tar` on purpose: the name inside the container becomes the finding's *target*, which the ignore file later uses to limit an exception to one image.

```bash
. ~/trivy/pinned.env; W=~/trivy/state/work; mkdir -p "$W"; docker save vaultwarden/server:latest -o "$W/vaultwarden.tar" && docker run --rm --network none --user "$(id -u):$(id -g)" --read-only --cap-drop ALL --security-opt no-new-privileges -e HOME=/tmp -v ~/trivy/cache:/cache -v "$W":/tmp -v "$W/vaultwarden.tar":/in/vaultwarden.tar:ro "$TRIVY_IMAGE" image --input /in/vaultwarden.tar --scanners vuln --severity HIGH,CRITICAL --ignore-unfixed --skip-check-update --skip-db-update --skip-java-db-update --cache-dir /cache --no-progress; rm -f "$W/vaultwarden.tar"
```

The scan prints a table of every fixable `HIGH` and `CRITICAL` vulnerability, with the installed and fixed version of each package. The last command deletes the tar again.

### Image configuration checks

The vulnerability scan above did not check how the image was built. To include that check, run the same command again with `--image-config-scanners misconfig` added after `--scanners vuln`. The output then also lists configuration findings. Two of them appeared on this Pi, and you will see the same two kinds of finding:

- `DS-0002` (`HIGH`) means that the image runs as `root` by default. The Vaultwarden image does.
- `DS-0026` (`LOW`) means that the image defines no `HEALTHCHECK`, which is a command Docker runs to test whether the container is working. This was seen on the n8n image. The `HIGH,CRITICAL` severity setting hides it.

A `user:` line in your compose file does not make `DS-0002` go away, because the check reads the image's own default and not your compose file. The ignore file below is how you record that you have accepted it.

Every scan also logs an `ERROR ... Falling back to embedded checks` line. It is harmless. The scans run offline, so Trivy cannot download newer checks and uses the ones built into the pinned version. Judge a run by its exit code (the number a program returns when it finishes, where `0` means success) and by whether the result is valid JSON, never by that line.

### Secrets

Test the secret scanner with fake credentials first, so that you know a real finding would be caught. This block creates a folder with a fake `.env` file and scans it:

```bash
. ~/trivy/pinned.env; D=~/trivy/selftest; mkdir -p "$D"
cat > "$D/.env" << 'EOF'
GITHUB_TOKEN=ghp_0123456789abcdefghijklmnopqrstuvwxyz
AWS_ACCESS_KEY_ID=AKIAABCDEFGHIJKLMNOP
ADMIN_PASSWORD=correct-horse-battery-staple
EOF
docker run --rm --network none --user "$(id -u):$(id -g)" --read-only --cap-drop ALL --security-opt no-new-privileges --tmpfs /tmp -e HOME=/tmp -v ~/trivy/cache:/cache -v "$D":/scan:ro "$TRIVY_IMAGE" fs --scanners secret --skip-check-update --skip-db-update --skip-java-db-update --cache-dir /cache --no-progress --format json /scan | jq -r '(.Results // [])[] | .Target as $t | (.Secrets // [])[] | "\($t)  \(.Severity)  \(.RuleID)  line \(.StartLine)"'
```

The command prints only the file, severity, rule, and line number of each finding, never the matched text. The weekly script does the same, and it never writes raw secret output to disk.

> **On this Pi:** The fake GitHub token and the fake AWS key were reported as `CRITICAL` (rules `github-pat` and `aws-access-key-id`). The `ADMIN_PASSWORD` line was not reported at all.

Now scan your real files. Only the two `.env` files are mounted, and nothing else from those folders:

```bash
. ~/trivy/pinned.env; docker run --rm --network none --user "$(id -u):$(id -g)" --read-only --cap-drop ALL --security-opt no-new-privileges --tmpfs /tmp -e HOME=/tmp -v ~/trivy/cache:/cache -v ~/ai-stack/.env:/scan/ai-stack/.env:ro -v ~/vaultwarden/.env:/scan/vaultwarden/.env:ro "$TRIVY_IMAGE" fs --scanners secret --skip-db-update --skip-java-db-update --cache-dir /cache --no-progress --format json /scan | jq -r '(.Results // [])[] | .Target as $t | (.Secrets // [])[] | "\($t)  \(.Severity)  \(.RuleID)  line \(.StartLine)"'
```

No output means no recognizable token was found. Any line of output means that a recognizable credential is sitting in a `.env` file.

---

## Accepted risks: the ignore file

An accepted risk needs a written reason and a date on which to look at it again. Trivy's ignore file in YAML format (a plain-text format of indented `key: value` lines) supports both. The format is marked experimental, so it only works when it is passed explicitly with `--ignorefile`, which the weekly script does.

This example accepts the root-user finding for Vaultwarden. Replace `YOUR_REVIEW_DATE` with a date a few weeks or months ahead, and rewrite the statement so that it matches your own reasons:

```bash
cat > ~/trivy/.trivyignore.yaml << 'EOF'
# Accepted risks for the weekly Trivy scan.
# Every entry needs: statement (why it is accepted) and expired_at (review date).
# After expired_at the finding comes back in the report, which is the reminder to review it.
# Image paths are /in/<label>.tar, where <label> is vaultwarden, n8n or openclaw.
misconfigurations:
  - id: AVD-DS-0002
    paths:
      - "/in/vaultwarden.tar"
    expired_at: YOUR_REVIEW_DATE
    statement: "The Vaultwarden image runs as root by default, but the container is started as a normal user with the user: line in its compose file (guide 10). Trivy reads the image default user, so this finding is expected to stay. The container is reachable only through the Tailscale IP and localhost."
EOF
chmod 640 ~/trivy/.trivyignore.yaml
```

Four tests on the same image showed how the ignore file behaves. Each test changed one thing in the entry above.

> **On this Pi (Trivy 0.76.2):** The results were as follows.

| Test | Entry | Result |
|---|---|---|
| A | Matching id, matching path, review date in the future | The finding was suppressed |
| B | Matching id, but a different path | The finding was still reported, so an exception for one image does not leak to another |
| C | Matching id and path, review date in the past | The finding was reported again, so the date works as a review reminder |
| D | The id written without the `AVD-` prefix (`DS-0002`) | The finding was suppressed |

Entries for individual vulnerabilities were not tested, and the setup has none. Repeat these four tests whenever you change the pinned Trivy version, because the ignore file is experimental and its behavior could change.

> **On this Pi:** On 22 December 2026 the Vaultwarden container was switched to run as `1000:1000` (see [10 — Vaultwarden](10-vaultwarden.md)). The `DS-0002` entry was kept, because the check reads the image's default user. Its statement was rewritten to say so, and its review date was moved to 30 June 2027.

---

## The weekly job

`trivy-weekly.sh` performs a complete run. It does the following, in this order:

1. **Lock.** If a previous run is still going, the new run exits silently. The lock is taken before the cleanup handler is installed, so a refused run can never delete the active run's files.
2. **Database (step A).** The script downloads the database. It fails if the database is missing or older than 14 days, so a broken download can never turn into scans against stale data.
3. **Images (step B).** For each image it records the image ID with `docker image inspect`, saves the image with `docker save`, scans it with `--network none`, checks that the result is valid JSON, and deletes the tar straight away.
4. **Secrets.** It scans the two `.env` files and keeps only the file, line, rule, and severity of each finding.
5. **Merge.** When the same vulnerable package is found at several paths inside an image, the script keeps one record that lists every path and a count. Nothing is thrown away. A record is identified by its type, image, ID, package, and installed version.
6. **Compare.** The records are compared with `state/previous.json`. On the very first run there is nothing to compare, so the script saves the baseline and sends no email.
7. **Email.** If any record is new, the script sends one email. It contains counts, which images changed since last time, and the new findings for each image grouped by ID with their packages, versions, and paths. It also lists any ignore entries that are past their review date. The subject is `[Trivy] NEW fixable HIGH/CRITICAL findings (N)`.
8. **Save.** The new results replace `previous.json` only after the email was accepted for delivery. If mailing fails, the same findings are reported on the next run instead of being lost.
9. **Failure.** If any step fails, the script sends `[Trivy] SCAN FAILED` with the step name, the exit code, the disk usage, and the last log lines. The previous results stay untouched.

The script must run as root, because the mail relay configuration from [12 — Lynis](12-lynis.md) is readable by root only. Before you save it, replace `YOUR_USER`, `YOUR_EMAIL`, and `YOUR_UID:YOUR_GID` using the table at the top. If your images or `.env` files differ from this guide, edit the two lists called `IMAGES` and `ENV_FILES` as well:

```bash
cat > ~/trivy/trivy-weekly.sh << 'EOF'
#!/usr/bin/env bash
# Replace before use: YOUR_USER (3 places), YOUR_EMAIL, YOUR_UID:YOUR_GID.
# Edit the IMAGES and ENV_FILES lists below if your images or .env files differ.
set -Eeuo pipefail
umask 027
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

BASE=/home/YOUR_USER/trivy
OWNER=YOUR_USER:YOUR_USER
CTR_USER=YOUR_UID:YOUR_GID
MAIL_TO=YOUR_EMAIL
SENDMAIL=/usr/sbin/sendmail
STATE="$BASE/state"
WORK="$STATE/work"
LAST="$STATE/last"
LOG="$STATE/run.log"
PREV="$STATE/previous.json"
CACHE="$BASE/cache"
IGNORE="$BASE/.trivyignore.yaml"
CURR="$WORK/current.json"
NEWF="$WORK/new.json"
MAILF="$WORK/mail.txt"
DB_MAX_AGE=1209600

IMAGES=(
  "vaultwarden|vaultwarden/server:latest"
  "n8n|n8nio/n8n:latest"
  "openclaw|ghcr.io/openclaw/openclaw:latest"
)
ENV_FILES=(
  "ai-stack|/home/YOUR_USER/ai-stack/.env"
  "vaultwarden|/home/YOUR_USER/vaultwarden/.env"
)
HARDEN=(--rm --user "$CTR_USER" --read-only --cap-drop ALL --security-opt no-new-privileges -e HOME=/tmp)
SCAN_FLAGS=(--skip-check-update --skip-db-update --skip-java-db-update --cache-dir /cache --no-progress)

STEP="start"
SIMULATE=0
if [ "${1:-}" = "--simulate-failure" ]; then SIMULATE=1; fi

NORM_JQ=$(cat <<'JQ'
([.Results[]? | .Vulnerabilities[]? | {id: .VulnerabilityID, pkg: .PkgName, installed: .InstalledVersion, fixed: (.FixedVersion // ""), severity: .Severity, path: (.PkgPath // "")}]
  | group_by([.id, .pkg, .installed])
  | map({type: "vuln", image: $label, id: .[0].id, pkg: .[0].pkg, installed: .[0].installed, fixed: .[0].fixed, severity: .[0].severity, title: "", locations: ([.[].path | select(. != "")] | unique), count: length}))
+
([.Results[]? | .Misconfigurations[]? | {type: "config", image: $label, id: .ID, pkg: "", installed: "", fixed: "", severity: .Severity, title: (.Title // ""), locations: [], count: 1}]
  | unique_by(.id))
JQ
)

SECRET_JQ=$(cat <<'JQ'
[(.Results // [])[] | .Target as $t | (.Secrets // [])[] | {type: "secret", image: $t, id: .RuleID, pkg: "", installed: (.StartLine | tostring), fixed: "", severity: .Severity, title: (.Title // ""), locations: [], count: 1}]
JQ
)

BODY_JQ=$(cat <<'JQ'
def rank: if . == "CRITICAL" then 0 elif . == "HIGH" then 1 else 2 end;
def pkgline: "    \(.pkg) \(.installed) -> \(.fixed)" + (if (.locations | length) > 0 then "\n" + (.locations | map("      at \(.)") | join("\n")) else "" end);
group_by(.image) | .[] |
  "== \(.[0].image) ==",
  ( group_by([.type, .id]) | sort_by(.[0].severity | rank) | .[] |
    ( .[0] as $h |
      if $h.type == "vuln" then
        "[\($h.severity)] \($h.id)", (sort_by(.pkg) | .[] | pkgline)
      elif $h.type == "config" then
        "[\($h.severity)] image-config \($h.id): \($h.title)"
      else
        "[\($h.severity)] secret \($h.id), line(s): \(map(.installed) | join(", "))"
      end ) ),
  ""
JQ
)

mkdir -p "$STATE" "$LAST"
exec 9>"$STATE/.lock"
flock -n 9 || exit 0
: > "$LOG"

log() { printf '%s %s\n' "$(date -u +%FT%TZ)" "$*" >> "$LOG"; }

mail_send() {
  { printf 'To: %s\nSubject: %s\nContent-Type: text/plain; charset=UTF-8\n\n' "$MAIL_TO" "$1"; cat "$2"; } | "$SENDMAIL" -t
}

send_failure() {
  local body rc=0
  body=$(mktemp)
  {
    printf 'Trivy weekly scan FAILED on %s at %s\n' "$(hostname)" "$(date -u +%FT%TZ)"
    printf 'Step: %s\nExit code: %s\n\nDisk:\n' "$STEP" "$1"
    df -h / | tail -n 2
    printf '\nLast 40 log lines:\n'
    tail -n 40 "$LOG"
    printf '\nFull log: %s\nPrevious results were left untouched.\n' "$LOG"
  } > "$body"
  mail_send "[Trivy] SCAN FAILED" "$body" || rc=$?
  rm -f "$body"
  return "$rc"
}

on_exit() {
  local rc=$?
  trap - EXIT
  if [ "$rc" -ne 0 ]; then
    send_failure "$rc" || echo "trivy-weekly: could not send the failure email (step: $STEP, exit $rc). See $LOG" >&2
  fi
  rm -rf "$WORK"
  chown -R "$OWNER" "$STATE" 2>/dev/null || true
  exit "$rc"
}

fail() {
  log "FAILED at step '$STEP': $*"
  exit 1
}

promote() {
  local entry label
  cp "$CURR" "$PREV.new" && mv -f "$PREV.new" "$PREV"
  for entry in "${IMAGES[@]}"; do
    label=${entry%%|*}
    cp "$WORK/$label.json" "$LAST/$label.json.new" && mv -f "$LAST/$label.json.new" "$LAST/$label.json"
    cp "$WORK/$label.id" "$LAST/$label.id"
  done
  date -u +%FT%TZ > "$STATE/last-success"
}

trap on_exit EXIT
rm -rf "$WORK"
mkdir -p "$WORK"
chown "$CTR_USER" "$WORK"
chmod 750 "$WORK"

STEP="load settings"
[ -r "$BASE/pinned.env" ] || fail "missing $BASE/pinned.env"
. "$BASE/pinned.env"
[ -n "${TRIVY_IMAGE:-}" ] || fail "TRIVY_IMAGE is not set in pinned.env"
[ -r "$IGNORE" ] || fail "missing $IGNORE"
log "start, trivy ${TRIVY_VERSION:-unknown}"

STEP="database download"
docker run "${HARDEN[@]}" --tmpfs /tmp -v "$CACHE":/cache "$TRIVY_IMAGE" image --download-db-only --skip-java-db-update --cache-dir /cache --no-progress >>"$LOG" 2>&1 || fail "database download failed"
jq -e --argjson now "$(date +%s)" --argjson max "$DB_MAX_AGE" '(.UpdatedAt | sub("\\.[0-9]+Z$"; "Z") | fromdateiso8601) > ($now - $max)' "$CACHE/db/metadata.json" >/dev/null 2>>"$LOG" || fail "vulnerability database is missing or older than 14 days"
log "database ok"

for entry in "${IMAGES[@]}"; do
  label=${entry%%|*}
  ref=${entry#*|}
  STEP="scan $label"
  if [ "$SIMULATE" -eq 1 ]; then fail "simulated failure"; fi
  docker image inspect --format '{{.Id}}' "$ref" > "$WORK/$label.id" 2>>"$LOG" || fail "image $ref not found locally"
  docker save "$ref" -o "$WORK/$label.tar" >>"$LOG" 2>&1 || fail "docker save of $ref failed"
  chown "$CTR_USER" "$WORK/$label.tar"
  docker run "${HARDEN[@]}" --network none -v "$CACHE":/cache -v "$WORK":/tmp -v "$WORK/$label.tar":"/in/$label.tar":ro -v "$IGNORE":/ign/.trivyignore.yaml:ro "$TRIVY_IMAGE" image --input "/in/$label.tar" --ignorefile /ign/.trivyignore.yaml --scanners vuln --image-config-scanners misconfig --severity HIGH,CRITICAL --ignore-unfixed "${SCAN_FLAGS[@]}" --format json --output "/tmp/$label.json" >>"$LOG" 2>&1 || fail "trivy scan of $label failed"
  rm -f "$WORK/$label.tar"
  jq -e '.ArtifactName' "$WORK/$label.json" >/dev/null || fail "scan of $label produced invalid JSON"
  jq -c --arg label "$label" "$NORM_JQ" "$WORK/$label.json" > "$WORK/$label.norm.json" || fail "could not normalise the results of $label"
  log "scanned $label"
done

STEP="secret scan"
mounts=()
for entry in "${ENV_FILES[@]}"; do
  dir=${entry%%|*}
  file=${entry#*|}
  [ -r "$file" ] || fail "missing $file"
  mounts+=(-v "$file:/scan/$dir/.env:ro")
done
docker run "${HARDEN[@]}" --network none --tmpfs /tmp -v "$CACHE":/cache -v "$IGNORE":/ign/.trivyignore.yaml:ro "${mounts[@]}" "$TRIVY_IMAGE" fs --scanners secret --ignorefile /ign/.trivyignore.yaml "${SCAN_FLAGS[@]}" --format json /scan 2>>"$LOG" | jq -c "$SECRET_JQ" > "$WORK/secrets.norm.json" || fail "secret scan failed"
log "scanned env files"

STEP="compare results"
jq -s 'add | map(. + {key: ([.type, .image, .id, .pkg, .installed] | join("|"))}) | sort_by(.key)' "$WORK"/*.norm.json > "$CURR" || fail "could not combine the results"

if [ ! -f "$PREV" ]; then
  promote
  log "first run: baseline of $(jq length "$CURR") record(s) saved, no email sent"
  exit 0
fi

jq --slurpfile prev "$PREV" '($prev[0] | map({(.key): true}) | add // {}) as $seen | map(select($seen[.key] | not))' "$CURR" > "$NEWF" || fail "could not compare with the previous run"
N_NEW=$(jq '[.[] | [.type, .image, .id] | join("|")] | unique | length' "$NEWF")

if [ "$N_NEW" -eq 0 ]; then
  promote
  log "no new findings, no email sent"
  exit 0
fi

STEP="send email"
EXPIRED=$(awk -v today="$(date -u +%F)" '/^[[:space:]]*-[[:space:]]*id:/ {id=$3} /expired_at:/ {if ($2 < today) print "  " id " (review date " $2 ")"}' "$IGNORE")
{
  printf 'Trivy weekly scan on %s, %s (UTC)\n' "$(hostname)" "$(date -u +%F)"
  printf 'NEW since the previous run: %s group(s) (%s)\n' "$N_NEW" "$(jq -r '[(map(select(.type == "vuln") | .image + "|" + .id) | unique | length | tostring + " vulnerability"), (map(select(.type == "config") | .image + "|" + .id) | unique | length | tostring + " image-config"), (map(select(.type == "secret") | .image + "|" + .id) | unique | length | tostring + " secret")] | join(", ")' "$NEWF")"
  printf 'Scope: fixable HIGH/CRITICAL vulnerabilities, HIGH/CRITICAL image-config checks, secrets in known token formats.\n\n'
  printf 'Images scanned:\n'
  for entry in "${IMAGES[@]}"; do
    label=${entry%%|*}
    shortid=$(sed 's/^sha256://' "$WORK/$label.id" | cut -c1-12)
    if [ -f "$LAST/$label.id" ]; then
      if cmp -s "$WORK/$label.id" "$LAST/$label.id"; then status="same image as last run"; else status="DIFFERENT image than last run"; fi
    else
      status="no earlier record"
    fi
    printf '  %s: %s (%s)\n' "$label" "$shortid" "$status"
  done
  printf '\n'
  jq -r "$BODY_JQ" "$NEWF"
  if [ -n "$EXPIRED" ]; then
    printf 'Ignore entries past their review date (their findings are reported again):\n%s\n\n' "$EXPIRED"
  fi
  printf 'How to read this: guide 16, "Reading findings". Run log: %s\n' "$LOG"
} > "$MAILF"
mail_send "[Trivy] NEW fixable HIGH/CRITICAL findings ($N_NEW)" "$MAILF" || fail "could not send the findings email"
promote
log "email sent for $N_NEW new group(s)"
exit 0
EOF
```

```bash
chmod 750 ~/trivy/trivy-weekly.sh
bash -n ~/trivy/trivy-weekly.sh && echo "syntax OK"
```

The second command checks the script for syntax errors without running it. The script prints nothing when a run succeeds. Failures arrive by email, and if the email itself cannot be sent, the error goes to standard error, so that cron's own mail (set up by the `MAILTO` line from guide 12) is the backstop. *Cron* is the Linux scheduler that runs jobs at set times, and *root's crontab* is the list of jobs it runs as root.

### The monthly heartbeat

A silent run looks exactly like a run that never happened. To tell them apart, every successful run writes a timestamp to `~/trivy/state/last-success`, and this small script emails once a month with the result. The subject is `[Trivy] monthly heartbeat: OK`. It changes to `SCAN OVERDUE` when the last success is more than 10 days old or the weekly cron entry is missing. Replace `YOUR_USER` and `YOUR_EMAIL` before saving it:

```bash
cat > ~/trivy/trivy-heartbeat.sh << 'EOF'
#!/usr/bin/env bash
# Replace before use: YOUR_USER and YOUR_EMAIL.
set -Eeuo pipefail
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

BASE=/home/YOUR_USER/trivy
MAIL_TO=YOUR_EMAIL
SENDMAIL=/usr/sbin/sendmail
LS="$BASE/state/last-success"
PREV="$BASE/state/previous.json"
MAX_AGE_DAYS=10

status="OK"
if [ -r "$LS" ] && ts=$(date -u -d "$(cat "$LS")" +%s 2>/dev/null); then
  age=$(( ($(date +%s) - ts) / 86400 ))
  last=$(cat "$LS")
  if [ "$age" -gt "$MAX_AGE_DAYS" ]; then status="SCAN OVERDUE"; fi
else
  age="unknown"
  last="no record found"
  status="SCAN OVERDUE"
fi

if crontab -l 2>/dev/null | grep -q 'trivy-weekly.sh'; then
  cron="present"
else
  cron="MISSING"
  status="SCAN OVERDUE"
fi

records="unknown"
if [ -r "$PREV" ]; then records=$(jq length "$PREV" 2>/dev/null || echo unknown); fi

{
  printf 'To: %s\nSubject: [Trivy] monthly heartbeat: %s\nContent-Type: text/plain; charset=UTF-8\n\n' "$MAIL_TO" "$status"
  printf 'Trivy monthly heartbeat on %s, %s (UTC)\n\n' "$(hostname)" "$(date -u +%F)"
  printf 'Last successful scan: %s (%s day(s) ago)\n' "$last" "$age"
  printf 'Weekly cron entry in root crontab: %s\n' "$cron"
  printf 'Findings in the saved baseline: %s\n\n' "$records"
  if [ "$status" = "OK" ]; then
    printf 'Everything is running. No email from the weekly scan means nothing new was found.\n'
  else
    printf 'The weekly scan has not completed recently, or its cron entry is gone. Check: sudo crontab -l ; cat %s/state/run.log\n' "$BASE"
  fi
} | "$SENDMAIL" -t
EOF
```

```bash
chmod 750 ~/trivy/trivy-heartbeat.sh
bash -n ~/trivy/trivy-heartbeat.sh && echo "syntax OK"
```

---

## Scheduling

Both jobs go into root's crontab, next to the entries that already exist. The `MAILTO` line at the top stays where it is. Do not add output redirection to these lines: if a script cannot even start, cron's own mail should report it. The first command below keeps your existing entries, removes any earlier Trivy entries, and adds the two new ones:

```bash
(sudo crontab -l 2>/dev/null | grep -v 'trivy-'; echo '0 5 * * 0 /home/YOUR_USER/trivy/trivy-weekly.sh'; echo '0 6 1 * * /home/YOUR_USER/trivy/trivy-heartbeat.sh') | sudo crontab -
sudo crontab -l
```

The listing should show your previous lines plus the two Trivy lines. The schedule below fits around the other jobs in this series, and you can move the Trivy times if your own schedule differs:

| Time | Job |
|---|---|
| Daily 01:00 and 01:30 | apt update and unattended-upgrades ([14](14-unattended-upgrades.md)) |
| Daily 02:00 | AIDE check ([13](13-aide.md)) |
| Sunday 04:00 | Lynis audit ([12](12-lynis.md)) |
| Sunday 05:00 | Trivy weekly scan |
| 1st of the month, 06:00 | Trivy heartbeat |

A scan takes about 3 minutes when the database is current. When it has to download a new database first, it takes roughly 5 to 8 minutes on a Pi.

---

## First run and tests

Run these tests by hand, one at a time, before you rely on the schedule.

**1. First run, which saves the baseline silently:**

```bash
time sudo ~/trivy/trivy-weekly.sh; echo "exit code: $?"
```

You should see only the timing and `exit code: 0`, and no email arrives. Then look at what the run saved:

```bash
cat ~/trivy/state/last-success
tail -n 3 ~/trivy/state/run.log
jq -r 'group_by([.type,.image,.severity]) | .[] | "\(.[0].type)\t\(.[0].image)\t\(.[0].severity)\t\(length) records, \(map(.count)|add) raw rows"' ~/trivy/state/previous.json
```

The last log line should say `first run: baseline of N record(s) saved, no email sent`. In the table, "raw rows" is larger than "records" wherever the same package was found at several paths and merged into one record.

> **On this Pi:** The first run took 4 minutes 39 seconds and saved a baseline of 234 records.

**2. Failure test.** This run fails on purpose. It should send a failure email and leave the saved results unchanged:

```bash
md5sum ~/trivy/state/previous.json
sudo ~/trivy/trivy-weekly.sh --simulate-failure; echo "exit code: $?"
md5sum ~/trivy/state/previous.json
```

You should see exit code 1, an email with the subject `[Trivy] SCAN FAILED`, and two identical checksums.

**3. Expired-entry test.** This backs up the ignore file, sets the review date to a past date, runs a scan, and restores the file:

```bash
cp -p ~/trivy/.trivyignore.yaml ~/trivy/.trivyignore.yaml.bak
sed -i 's/^\([[:space:]]*expired_at:\).*/\1 2026-01-01/' ~/trivy/.trivyignore.yaml
sudo ~/trivy/trivy-weekly.sh; echo "exit code: $?"
mv -f ~/trivy/.trivyignore.yaml.bak ~/trivy/.trivyignore.yaml
```

You should receive one email that reports the accepted finding as new again and ends with an "Ignore entries past their review date" section. Run the script once more with the restored file. It should send nothing, because a finding that goes away never triggers an email.

**4. Heartbeat test:**

```bash
sudo ~/trivy/trivy-heartbeat.sh; echo "exit code: $?"
```

If you have not added the cron entries yet, the email says `SCAN OVERDUE` and reports the cron entry as `MISSING`. Once the entries exist, it says `OK`.

---

## Reading findings

### The email

- The **Images scanned** section shows each image's ID. `DIFFERENT image than last run` means that you pulled a new image since the last scan. `same image as last run` means that any new findings came from a database refresh, which is normal: the database changes several times a day, and new advisories appear for software you have not touched.
- The count of new findings is a count of groups, where one group is one image plus one vulnerability ID. A single ID can affect several packages, such as seven OpenSSH packages for one CVE.
- Each line shows `package installed -> fixed`. The `at` lines under it show every place inside the image where that package was found.

### Triage order

*Triage* means deciding what to deal with first. Work through the list from the top:

1. **Secrets.** A new secret finding means that a recognizable credential is now in a `.env` file. Rotate it (replace it with a new one at the service that issued it), and then remove it from the file.
2. **Anything in the KEV catalog.** These flaws have reliable evidence of active exploitation [49].
3. **A high EPSS score.** The score is the estimated probability of exploitation attempts within 30 days [46].
4. **`CRITICAL`, and then `HIGH`.**
5. **Image configuration findings.** Fix them in the image or the compose file, or accept them in the ignore file.

At every step, ask whether the service really uses the vulnerable package, because Trivy cannot tell you that. A package under a folder such as `usr/local/lib/node_modules/npm/` is npm's own private copy of a library. Whether it matters depends on whether anything runs npm inside that container, so check instead of assuming. Exposure matters too: every service here is reachable only from your tailnet and from the Pi itself ([Reference](reference.md)).

### Looking up KEV and EPSS

The block below takes every `CRITICAL` CVE from the last scan and checks both signals. Trivy's JSON has no KEV or EPSS fields, which is why the lookup is manual. The EPSS service accepted a comma-separated list of IDs without any key on this Pi. Its documentation does not say whether a key is ever needed, and it limits the `cve` parameter to 2000 characters [47] [48].

```bash
IDS=$(jq -r '[.[] | select(.type=="vuln" and .severity=="CRITICAL") | .id] | unique | map(select(startswith("CVE-"))) | join(",")' ~/trivy/state/previous.json)
echo "CRITICAL CVE IDs: $IDS"
echo; echo "== EPSS =="
curl -sS -m 30 "https://api.first.org/data/v1/epss?cve=$IDS" | jq -r '.data[] | "\(.cve)\tEPSS \(.epss)\tpercentile \(.percentile)"'
echo; echo "== KEV (CISA catalog) =="
curl -sS -m 60 -o /tmp/kev.json "https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json" && jq -r --arg ids "$IDS" '($ids|split(",")) as $w | [.vulnerabilities[] | select(.cveID as $c | $w | index($c))] | if length==0 then "none of these CVEs are in the KEV catalog" else .[] | "\(.cveID)\tin KEV, added \(.dateAdded)\tdue \(.dueDate)" end' /tmp/kev.json
rm -f /tmp/kev.json
```

The *percentile* in the EPSS output ranks a CVE against all others, so a value near 1 means that it scores higher than almost every other flaw. CISA also publishes the catalog as JSON and CSV files in a GitHub mirror [50]. US federal agencies have binding deadlines for KEV entries, and CISA recommends that everyone else prioritize them too [49]. Treat the `due` date as a hint about how old an entry is, not as a deadline for you.

> **On this Pi:** On 7 December, the baseline contained five `CRITICAL` CVE IDs. Three had EPSS scores around 0.01 and were not in KEV. Two were in KEV: an OpenSSH flaw (EPSS 0.896, added to KEV on 9 November) and a brotli-libs flaw (EPSS 0.99998, added on 27 October). Both were in the n8n image, which had been built on 4 November. Pulling a newer n8n image removed both ([Updating the images](#updating-the-images)).

### What "fixed" means

Every finding in this setup is *fixed*, because the unfixed ones are hidden. Trivy's documentation describes an unfixed vulnerability as one whose patch "has not yet been provided on their distribution" [45]. The word describes the package ecosystem and not your image. A fixed version existing upstream does not mean that a newer image containing it has been published. The fix path is always the same: pull the new image, restart the container, re-scan, and see whether the finding has gone. If it is still there, the image's maintainers have not rebuilt the image yet.

> **On this Pi:** Some findings could not be cleared by pulling. After a database refresh the email listed dozens of advisories for the `tar` library bundled with npm, and their fixed version was a major version jump (`8.0.0`). A *major version jump* means that the first number of the version changes, which usually breaks compatibility, so the image's maintainers have to make that update. These advisories arrived in bursts after database refreshes. After the pull on 8 December, the openclaw image still carried one `CRITICAL` (`cross-spawn`) and the Vaultwarden image still carried two (MariaDB libraries), and they stay until a newer image is published.

### Severity

Trivy takes the severity from the vendor data of your Linux distribution where it exists. If the vendor gives none, it uses the CVSS base score (the Common Vulnerability Scoring System, a 0 to 10 rating of how serious a flaw is), and finally the rating from the NVD (the US National Vulnerability Database) [45]. A flaw that the NVD rates higher than your distribution's vendor does can therefore show up as lower here. The log warning `Using severities from other vendors` links to that documentation page and is not an error.

### Secrets and configuration findings

- A clean secret scan only means that no known token format was found. Generic passwords are not detected.
- `DS-0002` means that the image's default user is root. It does not prove that the container really runs as root.

---

## Updating the images

All three images use `:latest` ([09](09-openclaw-n8n.md), [10](10-vaultwarden.md)), so updating means pulling new ones and recreating the containers. Do all three in one pass, because that clears the most findings, and let the weekly scan confirm the result.

**1. Back up every data folder and tag the current images as rollback copies.** The containers are stopped during the backup so that the databases are consistent. The `trap` line restarts them when the block ends, whether it finished or stopped early. Change the container names if yours differ. This is the block that was used on this Pi, with the date turned into a variable:

```bash
sudo -v && bash -e <<'EOF'
D=$(date +%F)
BK=$HOME/backups/pre-update-$D
umask 077
mkdir -p "$BK/ai-stack" "$BK/vaultwarden"
trap '(cd "$HOME/ai-stack" && docker compose start); (cd "$HOME/vaultwarden" && docker compose start)' EXIT

for img in vaultwarden/server n8nio/n8n ghcr.io/openclaw/openclaw; do
  echo "$img $(docker image inspect --format '{{.Id}}' "$img:latest")" >> "$BK/image-ids.txt"
  docker tag "$img:latest" "$img:rollback-$D"
done

(cd "$HOME/ai-stack" && docker compose stop)
(cd "$HOME/vaultwarden" && docker compose stop)

for c in ai-stack-openclaw-1 ai-stack-n8n-1 vaultwarden; do
  i=0
  for src in $(docker inspect "$c" --format '{{range .Mounts}}{{.Source}} {{end}}'); do
    i=$((i+1))
    kb=$(sudo du -sk "$src" | cut -f1)
    if [ "$kb" -gt 1500000 ]; then echo "ABORT: $src is $((kb/1024)) MB, too big for a quick backup"; exit 1; fi
    sudo tar -czpf "$BK/$c-$i.tar.gz" -C "$(dirname "$src")" "$(basename "$src")"
    echo "$c-$i.tar.gz <- $src" >> "$BK/MANIFEST.txt"
  done
done

cp -p "$HOME/ai-stack/docker-compose.yml" "$HOME/ai-stack/.env" "$BK/ai-stack/"
cp -p "$HOME/vaultwarden/docker-compose.yml" "$HOME/vaultwarden/.env" "$BK/vaultwarden/"
sudo chown -R "$(id -un):$(id -gn)" "$BK"
echo "== backup done =="; cat "$BK/MANIFEST.txt"; ls -lh "$BK"
EOF
```

The block prints the backup folder's contents at the end. The date in the folder's name is your `YOUR_BACKUP_DATE`, so note it for the cleanup step.

**2. Stop, pull, and restart each stack.** Stopping first lets each service shut down cleanly before its image is replaced. This order is the correction made after the incident described next. Step 1 has just restarted the containers, so the first command waits up to 15 minutes for OpenClaw to be `healthy` before stopping it. `-t 60` gives each container 60 seconds to shut down instead of the default 10.

```bash
timeout 15m sh -c 'until [ "$(docker inspect -f "{{.State.Health.Status}}" ai-stack-openclaw-1)" = healthy ]; do sleep 10; done' && (cd ~/ai-stack && docker compose stop -t 60 && docker compose pull && docker compose up -d)
(cd ~/vaultwarden && docker compose stop -t 60 && docker compose pull && docker compose up -d)
```

> **On this Pi:** The pull took about 700 seconds for all three images. The cause was not measured, and unpacking the layers onto the SD card is the likely bottleneck, not the download.

Wait several minutes, and then check that every container is running:

```bash
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'
docker inspect -f '{{.Name}} restarts={{.RestartCount}}' ai-stack-n8n-1 ai-stack-openclaw-1 vaultwarden
```

Every container should show `Up` (and `healthy` where the image defines a healthcheck), with restarts at 0 or 1. Then open each service: log in to Vaultwarden and open one of your n8n workflows.

### On this Pi: the OpenClaw crash loop

> **On this Pi:** After the first update, the OpenClaw container restarted about every 4 minutes for four days, 1412 restarts in total, before anyone noticed. That first update stopped nothing in advance: it ran `docker compose pull` and then `docker compose up -d` while the containers were running. OpenClaw's log showed a database maintenance process running shortly after the container started, and recreating the container in the middle of it most likely killed that process and left stale lock files behind. A *lock file* is a small file that a program creates to claim a resource, and that it is supposed to remove when it is done. The log lines were:
>
> `cannot verify Gateway ownership from this process at /home/node/.openclaw/tmp/openclaw-1000/gateway.<hash>.lock. holder 7 at unknown host, last renewed ... s ago.`
>
> Earlier, the log had also said that OpenClaw was waiting for shared-state admission held by a maintenance process in a container that no longer existed. A container that exits with code `137` was force-killed because it did not stop within Docker's 10-second grace period, so that number alone is not the cause.

If your OpenClaw container shows the same pattern, first check whether it really is the same problem. The number `1000` in the path is the user ID that OpenClaw runs under inside its container, so it may differ on your system:

```bash
docker inspect -f '{{.Name}} restarts={{.RestartCount}}' ai-stack-openclaw-1
docker logs --since 24h ai-stack-openclaw-1 2>&1 | grep -c 'cannot verify Gateway ownership'
ls -la --time-style=long-iso ~/ai-stack/openclaw-data/tmp/openclaw-1000/
```

If the restart count keeps climbing and the lock files are old, move them aside, which is reversible because nothing is deleted. Then start the container again:

```bash
cd ~/ai-stack && docker compose stop openclaw
mkdir -p ~/ai-stack/openclaw-data/tmp/stale-locks
mv ~/ai-stack/openclaw-data/tmp/openclaw-1000/gateway.*.lock ~/ai-stack/openclaw-data/tmp/stale-locks/
docker compose up -d openclaw
```

The `gateway.*.lock` pattern covers both kinds of lock file that this incident involved. Allow at least 3 minutes before you judge the result, because the healthcheck runs every 3 minutes.

> **On this Pi:** Moving only `gateway.state.lock` was not enough. The container restarted again until the older `gateway.<hash>.lock` was moved as well, and then it reached `healthy`.

If that does not work either, the backup and the rollback tags from step 1 are the way out: retag the rollback image as `:latest`, restore the data folder from the backup tar, and recreate the container. This path was prepared on this Pi but never needed, so it has not been tested.

**3. Re-scan** to see what the update fixed. The scan needs free space for temporary copies of the images, so if the disk is nearly full, check the services and do step 4 first:

```bash
time sudo ~/trivy/trivy-weekly.sh; echo "exit code: $?"
```

A findings email is possible here, because the new images or a fresh database can bring something new.

> **On this Pi:** On 22 December this order was used for the first time. All three containers came up healthy or running with no restarts. The rollback tags took the disk to 89% used, so they were removed before the re-scan, which left no `CRITICAL` findings. The re-scan after the first update took 8 minutes 15 seconds, and it emailed 53 new groups. Most of them were advisories for npm's bundled `tar` and `undici` libraries. Both KEV findings were gone from the saved results.

**4. Remove the rollback copies once everything works.** Old images are large, and an SD card fills up quickly. Remove only the tags you created, and refer to them by name. Replace `YOUR_BACKUP_DATE` with the date from step 1:

```bash
docker rmi n8nio/n8n:rollback-YOUR_BACKUP_DATE ghcr.io/openclaw/openclaw:rollback-YOUR_BACKUP_DATE vaultwarden/server:rollback-YOUR_BACKUP_DATE
df -h /
```

Do not use `docker image prune -a -f`, which [08 — Docker](08-docker.md) lists among its useful commands (with a warning about this). It removes every image that no container is using, and that includes the pinned Trivy and cosign images, because neither is in use between runs. Trivy would be pulled again on the next run, since the database step has network access, but that is a download you do not need. A plain `docker image prune -f` leaves the rollback tags alone because they are tagged, which is exactly why they have to be removed by name.

> **On this Pi:** The old n8n and OpenClaw images were 1.94 GB and 2.91 GB. Removing the three rollback tags took the disk from 87% to 70% used.

---

## AIDE

The database folder changes whenever it refreshes, and `~/trivy/state` is rewritten on every run, so [13 — AIDE](13-aide.md) would report both as modified every night. An exclusion fragment prevents that. It is written in the two-line form that guide explains, because a restricted `$ d` rule does not exclude a directory's contents:

```bash
sudo tee /etc/aide/aide.conf.d/31_aide_trivy > /dev/null << 'EOF'
!/home/[^/]+/trivy/cache$
!/home/[^/]+/trivy/cache/.*$
!/home/[^/]+/trivy/state$
!/home/[^/]+/trivy/state/.*$
EOF
```

Leave the scripts, `pinned.env`, and `.trivyignore.yaml` watched, because they are the files an attacker would change to silence the scanner. If AIDE has already recorded files under `~/trivy`, the new exclusion cannot stop a check from reporting them until its database is refreshed, as [13 — AIDE](13-aide.md) explains in its verification section.

`~/backups` stays watched, so each image update shows its new backup folder once as Added. The exclusion leaves one accepted gap: AIDE won't see tampering with `previous.json` or the vulnerability database. The heartbeat and the 14-day database age rule only partly cover it.

---

## Updating Trivy itself

1. Choose the new release, then pull it, verify its signature, and note its digest exactly as in [Pulling and verifying Trivy](#pulling-and-verifying-trivy).
2. Edit `TRIVY_VERSION` and `TRIVY_IMAGE` in `~/trivy/pinned.env`.
3. Repeat the four ignore-file tests and the secret self-test, because the ignore file is experimental and detection rules can change between versions.
4. Run `sudo ~/trivy/trivy-weekly.sh` once by hand and confirm that the exit code is 0.

> **On this Pi:** The move from `0.76.2` to `0.77.0` on 23 December passed the signature check, all four ignore-file tests, the secret self-test, and the weekly run.

---

## Useful commands

```bash
# When did the last scan succeed?
cat ~/trivy/state/last-success

# What happened in the last run?
cat ~/trivy/state/run.log

# Scan right now (silent unless something is new)
sudo ~/trivy/trivy-weekly.sh; echo "exit code: $?"

# What is the saved baseline made of?
jq -r 'group_by([.type,.image,.severity]) | .[] | "\(.[0].type)\t\(.[0].image)\t\(.[0].severity)\t\(length)"' ~/trivy/state/previous.json

# Which packages account for most findings in one image? (replace n8n with openclaw or vaultwarden to check another)
jq -r '[.[] | select(.type=="vuln" and .image=="n8n")] | group_by(.pkg) | map({pkg: .[0].pkg, n: (map(.id)|unique|length)}) | sort_by(-.n) | .[:8][] | "\(.n)\t\(.pkg)"' ~/trivy/state/previous.json

# Disk use
df -h /
docker system df

# Are both Trivy cron entries still there?
sudo crontab -l | grep trivy
```

---

## Troubleshooting

**The log shows `ERROR [misconfig] Falling back to embedded checks` on every run**

This is harmless, as explained under [Image configuration checks](#image-configuration-checks). Decide whether a run succeeded by its exit code and not by log text.

**`FATAL ... open -: no such file or directory` when scanning**

Trivy 0.76.2 does not support `--input -` (standard input), and it does not support `--input /dev/stdin` either. Save the image with `docker save IMAGE -o file.tar` and scan the file, as in [Scanning an image](#scanning-an-image-step-b).

**An email arrives with `[Trivy] SCAN FAILED`**

The email names the step that failed. The most common causes are `image ... not found locally` (the image was removed or renamed, so pull it again), `vulnerability database is missing or older than 14 days` (the database download failed, so check the log and the free disk space), and a full disk. The previous results were left untouched, so nothing is lost.

**No email for weeks**

That is normal when nothing new appears. Check the monthly heartbeat, or compare `cat ~/trivy/state/last-success` with today's date.

**The heartbeat says `SCAN OVERDUE`**

Either the last success is more than 10 days old, or the weekly cron entry is missing. Check `sudo crontab -l | grep trivy` and `~/trivy/state/run.log`.

**A large burst of findings right after a database refresh**

This is expected. Count the groups per package with the command in [Useful commands](#useful-commands) and look at the `at` paths. A single bundled library with dozens of new IDs, whose fixed version is a major version jump, can only be fixed by the image's maintainers.

**An accepted finding came back**

Its `expired_at` date has passed. Review it, and then either extend the date with a fresh reason or fix the underlying problem.

**The disk is filling up**

The database is about 1.7 GB, and every refresh needs room for a second copy while it downloads. Rollback images from [Updating the images](#updating-the-images) are the usual cause. Check `docker system df` and remove old rollback tags by name.

**A container keeps restarting after an update**

See [On this Pi: the OpenClaw crash loop](#on-this-pi-the-openclaw-crash-loop).

---

This is the last guide in the series. For the complete port map and file paths, see the [Reference](reference.md).

**Sources:** [44] [45] [46] [47] [48] [49] [50]
