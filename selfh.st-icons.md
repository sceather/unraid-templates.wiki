<img align="left" src="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/selfh-st.svg" width="70" />

[selfh.st/icons](https://selfh.st/icons) is a collection of logos and icons for self-hosted (and non-self-hosted) software. You can browse it at [selfh.st/icons](https://selfh.st/icons), and it's served straight from its repo through the jsDelivr CDN, so you don't need to install anything to use it.

This page is about **self-hosting** it instead: running the icons server on your Unraid box with a local copy of the whole collection, so icons load with no internet access, and you can recolor them.

<br clear="left"/>

## Links
- Website: https://selfh.st/icons/
- Icons repo: https://github.com/selfhst/icons
- Icons server: https://github.com/selfhst/icons-server
- Icons wiki: https://github.com/selfhst/icons/wiki
- Unraid template (Community Applications): https://ca.unraid.net/apps/selfhst-icons-06n3iek1imwq20

## Formats
When available, SVG icons are used as the starting point for all icon formats. Otherwise, PNG is used.

| Format | Availability |
| --- | :---: |
| SVG | Most |
| PNG | All |
| WebP | All |
| AVIF | All |
| ICO<sup>1</sup> | All |

<sup>1</sup>Includes the following sizes: 16x16, 32x32, 48x48, 64x64, 128x128

## Custom colors
By default, the directory provides SVG icons (when available) in standard, dark, and light colors. To use colors of your choice, either become a [paid member of selfh.st](https://selfh.st/perks) or self-host the server as described here. Recoloring works only for icons that have an SVG.

## How it fits together

| Piece | Where | What it does |
| --- | --- | --- |
| Icon set | `/mnt/user/appdata/selfhst-icons/` | A sparse, shallow copy of the icons repo, kept up to date by a User Script |
| Custom icons | `/mnt/user/appdata/selfhst-icons-custom/` | Your own icons, kept **separate** from the synced set |
| Icons server | Docker container, port 4050 | Serves both over HTTP, and recolors SVGs |

> [!WARNING]
> Keep custom icons **outside** the synced folder. The synced folder can be deleted and re-downloaded at any time (that's the fix for a broken sync), and your custom icons would go with it.

<br/>

## 1. Sync the icon set (User Script)

The script does a sparse, shallow clone of the icons repo: only the formats you choose, only the latest version. Each run makes the local copy match the repo exactly.

1. Pick a location. These examples use `/mnt/user/appdata/selfhst-icons`. A pool path such as `/mnt/cache/appdata/selfhst-icons` works too.
2. **User Scripts → Add New Script**, name it `selfhst-icons-sync`, and paste the script below.
3. Set `ICONS_DIR` and `SPARSE_FOLDERS` to suit you:
   - `svg` is **required** if you want colored icons: colors are applied to the SVG.
   - `webp` is **recommended**: links without an extension, or with an extension the server doesn't support, return WebP.
   - `png` is recommended if you'll use the icons for Unraid Docker icons, or anything else that wants `.png`.
   - `avif` and `ico` only if you'll use them.
4. Make sure `ICONS_DIR` doesn't exist yet, or is an earlier copy made by this script.
5. Set the schedule to **weekly**, then **Run Script** once. The log should end with a file count per format, like `svg/: 7513 files`.

The script needs `git`: check with `git --version`, and if it's missing, install it with the NerdTools plugin. If the sync fails, it raises an Unraid notification. If GitHub is unreachable, the icons you already have keep working.

```sh
#!/bin/bash
#name=Sync selfhst/icons
#description=Sparse, shallow sync of selfh.st/icons to local storage for the icons server
# Sync selfh.st/icons to local storage for the selfhst-icons stack.
# Sparse, shallow clone: only the formats in SPARSE_FOLDERS, only the latest commit.
# Safe to delete ICONS_DIR and re-run: it holds nothing but the downloaded set.
# Keep custom icons in a separate folder, never inside ICONS_DIR.

set -euo pipefail

# ============================================================================
# Configuration (environment variables override these, e.g. for testing)
# ============================================================================
REPO_URL="${REPO_URL:-https://github.com/selfhst/icons.git}"
ICONS_DIR="${ICONS_DIR:-/mnt/user/appdata/selfhst-icons}"
# Formats to sync ("svg png webp avif ico"). Must match the folders you mount.
# svg is needed for colored icons; webp backs extensionless URLs.
SPARSE_FOLDERS="${SPARSE_FOLDERS:-svg png webp}"
LOCK_FILE="/tmp/selfhst-icons-sync.lock"
LOG_PREFIX="[selfhst-icons-sync]"

# ============================================================================
# Helpers (optional lib/common.sh adds Unraid notifications)
# ============================================================================
COMMON="$(dirname "$0")/../../lib/common.sh"
if [[ -f "$COMMON" ]]; then
    # shellcheck source=/dev/null
    source "$COMMON"
else
    log() { echo "[$(date '+%F %T')] $*"; }
    notify() {  # Unraid's notification system, if present
        local n=/usr/local/emhttp/webGui/scripts/notify
        [[ -x "$n" ]] && "$n" -e "selfh.st icons" -i "$1" -s "$2" -d "$3" || true
    }
fi
say() { log "${LOG_PREFIX} $*"; }
fail() {
    say "ERROR: $*"
    notify warning "selfh.st icons sync failed" "$*"
    exit 1
}

# ============================================================================
# One run at a time
# ============================================================================
exec 9>"${LOCK_FILE}"
flock -n 9 || { say "Another run is in progress. Exiting."; exit 0; }

say "Starting sync of ${REPO_URL} -> ${ICONS_DIR} (${SPARSE_FOLDERS})"
command -v git >/dev/null || fail "git is not installed or not in PATH."

# ============================================================================
# Clone (first run) or update
# ============================================================================
if [[ ! -e "${ICONS_DIR}" ]]; then
    say "First run: sparse, shallow clone..."
    git clone --depth 1 --filter=blob:none --sparse "${REPO_URL}" "${ICONS_DIR}" \
        || fail "git clone failed. Check network access to GitHub."
    cd "${ICONS_DIR}"
    # shellcheck disable=SC2086
    git sparse-checkout set ${SPARSE_FOLDERS} || fail "git sparse-checkout failed."
    say "Clone complete."

elif [[ -d "${ICONS_DIR}/.git" ]]; then
    cd "${ICONS_DIR}"
    # Re-apply in case SPARSE_FOLDERS changed
    # shellcheck disable=SC2086
    git sparse-checkout set ${SPARSE_FOLDERS} || fail "git sparse-checkout failed."

    # A read-only mirror: always match the remote exactly (fetch + reset, never merge),
    # so a local change or an upstream history rewrite can't leave it stuck.
    branch=$(git symbolic-ref --quiet --short refs/remotes/origin/HEAD 2>/dev/null | sed 's#^origin/##' || true)
    branch="${branch:-main}"
    before=$(git rev-parse --short HEAD)
    git fetch --depth 1 origin "${branch}" || fail "git fetch failed. Check network access to GitHub."
    git reset --hard --quiet "origin/${branch}" \
        || fail "Reset failed. Delete ${ICONS_DIR} and run again for a fresh clone (it holds only downloaded icons)."
    after=$(git rev-parse --short HEAD)
    if [[ "$before" == "$after" ]]; then say "Already up to date (${after})."; else say "Updated ${before} -> ${after}."; fi

else
    fail "${ICONS_DIR} exists but is not a git clone. Move it aside, then run again."
fi

# ============================================================================
# Check each format folder
# ============================================================================
for fmt in ${SPARSE_FOLDERS}; do
    if [[ -d "${ICONS_DIR}/${fmt}" ]]; then
        say "  ${fmt}/: $(find "${ICONS_DIR}/${fmt}" -maxdepth 1 -type f | wc -l) files"
    else
        fail "${fmt}/ is missing after sync. Is '${fmt}' a folder in ${REPO_URL}?"
    fi
done

# Readable by the container (it runs as an unprivileged user and mounts these read-only)
chmod -R a+rX "${ICONS_DIR}"

say "Disk usage: $(du -sh "${ICONS_DIR}" 2>/dev/null | cut -f1). Sync complete."
```

## 2. Install the icons server

### Option A: Unraid template (Community Applications)

1. **Apps** tab → search for **selfhst-icons** → **Install**.
2. Check the settings before you click **Apply**:
   - **ICON_SOURCE:** a dropdown that defaults to `remote`. Pick `local`, so icons are never fetched from the internet. Use `hybrid` if you'd rather fall back to the CDN for anything missing.
   - **PRIMARY_COLOR:** the HEX color (no `#`) for `/<icon>/primary` links.
   - **REMOTE_URL:** only used with `remote` or `hybrid`; leave the default.
   - **Paths:** the SVG and WebP paths must point at the synced folders. Point PNG, AVIF and ICO at their folders only if you sync them.
   - **Icons Custom:** your custom folder, outside the synced one.
   - **Port:** 4050, or any free port.
3. **Apply.**

> [!NOTE]
> Already installed from an older version of the template? Your settings stay as they were. The newer template drops `STANDARD_ICON_FORMAT` (the server no longer uses it) and moves the custom folder outside the synced one: check **Icons Custom** isn't still `/mnt/user/appdata/selfhst-icons/custom`.

### Option B: Docker Compose

```yaml
services:
  selfhst-icons:
    image: ghcr.io/selfhst/icons:4.1.0          # pin a release; check the repo for the latest
    container_name: selfhst-icons
    restart: unless-stopped
    ports:
      - 4050:4050
    environment:
      PORT: 4050
      ICON_SOURCE: local                        # local | hybrid | remote
      PRIMARY_COLOR: 0f60d9
    volumes:
      - /mnt/user/appdata/selfhst-icons/svg:/app/icons/svg:ro     # required for colors
      - /mnt/user/appdata/selfhst-icons/webp:/app/icons/webp:ro   # recommended
      - /mnt/user/appdata/selfhst-icons/png:/app/icons/png:ro     # optional
      - /mnt/user/appdata/selfhst-icons-custom:/app/icons/custom:ro
```

Optional settings, with their defaults: `LOG_LEVEL=info`, `CACHE_TTL=3600`, `CACHE_SIZE=500`, `REMOTE_URL` and `REMOTE_TIMEOUT=10` (remote/hybrid only), and `CORS_ALLOWED_ORIGINS=*` (a comma-separated list of origins, each with `http://` or `https://`).

### Check it's working

The container log should show it listening on port 4050 with a local icon source. Then open these in a browser:

- `http://<server-ip>:4050/bookstack.png`, a standard icon
- `http://<server-ip>:4050/bookstack/primary`, in your `PRIMARY_COLOR`
- `http://<server-ip>:4050/custom/<one-of-yours>.png`, a custom icon

The image has its own healthcheck, so Unraid shows the container as healthy once it's up. It runs as an unprivileged user (`65534`), so the icon files must be world-readable; the sync script takes care of that. The image has no shell, so the container's **Console** option won't work.

## 3. Building links

| Icon | Link | Result |
| :--- | :--- | :--- |
| Standard | `http://<server-ip>:4050/bookstack.png` | The icon in that format (`.png`, `.svg`, `.webp`, `.avif`, `.ico`) |
| No extension | `http://<server-ip>:4050/bookstack` | WebP |
| Primary color | `http://<server-ip>:4050/bookstack/primary` | SVG in `PRIMARY_COLOR` |
| Custom color | `http://<server-ip>:4050/bookstack/8803fc` | SVG in that HEX color (`?color=8803fc` works too) |
| Custom icon | `http://<server-ip>:4050/custom/bookstack.png` | A file from your custom folder |

- **Find an icon's name** at [selfh.st/icons](https://selfh.st/icons): it's the lowercase, hyphenated name in the icon's link.
- An extension the server doesn't support (e.g. `.gif`) returns WebP.
- **Custom icons** need the extension in the link and can't be recolored. Names are matched case-insensitively.

## 4. Using it for Unraid Docker icons

Since Unraid 7.3.2, a plain local path such as `/mnt/user/appdata/icons/plex.png` no longer works as a Docker icon; local files need `file:///…`. Browser-based dashboards such as Dockwatch or Homepage can't show local paths at all, because your browser can't read the server's disk.

A link to your icons server works almost everywhere:

- **Unraid template containers:** set **Icon URL** to `http://<server-ip>:4050/plex.png`.
- **Compose containers started some other way** (not Compose Manager Plus):
  ```yaml
      labels:
        net.unraid.docker.icon: http://<server-ip>:4050/plex.png
  ```
- **Compose Manager Plus:** use the file path instead (below).

Use `.png` links for Unraid icons.

### Compose Manager Plus: use the file path instead

Compose Manager Plus fetches compose containers' icons (the `net.unraid.docker.icon` label) and stacks' **Icon URL** itself, and as a security measure it **refuses URLs on private networks** such as `192.168.x.x`. It also rejects `file://`. Your icons server's link won't load there, so point at the synced files directly:

```yaml
    labels:
      net.unraid.docker.icon: /mnt/user/appdata/selfhst-icons/png/plex.png
```

- The stack's **Icon URL** takes the same path.
- Custom icons: `/mnt/user/appdata/selfhst-icons-custom/my-app.png`.
- Compose Manager reads files under `/mnt/` directly and converts them. Sync `png` for this, since a file path has no WebP fallback.
- **Trade-off:** browser dashboards like Dockwatch can't show a local path, so compose containers' icons appear broken there. Turn on **autostart** for the icons container, so it's up before Unraid fetches icons after a reboot.

### Clearing Unraid's icon cache

Unraid downloads each container's icon once and caches it, including a failed download. After changing icon links, or if icons show as broken (for example because the icons server wasn't up yet), clear the cache:

```bash
find /var/lib/docker/unraid/images/ /var/local/emhttp/plugins/dynamix.docker.manager/images/ -type f -delete
rm -f /var/local/emhttp/plugins/dynamix.docker.manager/docker.json
```

Then hard-refresh the Docker page (Ctrl+F5). This only removes cached copies; Unraid fetches every icon again. It's handy as a User Script with no schedule.

## 5. Troubleshooting

| Problem | Fix |
| --- | --- |
| Container stops: "Icon path … is not accessible" | `ICON_SOURCE` is `local` or `hybrid`, but no icon folders are mounted at all. Check the volume paths. |
| Container stops: "PRIMARY_COLOR … is not a valid 6-digit hex color" | Use 6 HEX digits, e.g. `0f60d9`. |
| Every link returns 404 | The mounted folders are empty: usually the container started before the first sync, and Docker created empty folders. Run the sync script, then check the paths point at `…/selfhst-icons/svg` etc. |
| One link returns 404 | The name isn't in the set (check selfh.st/icons), or that format's folder isn't synced and mounted. With `local`, nothing is fetched from the internet. |
| Colors don't work for one icon | That icon has no SVG version. |
| Unraid shows a broken or old icon | Clear the icon cache (above), then Ctrl+F5. |
| Sync log: "exists but is not a git clone" | `ICONS_DIR` holds something else. Move it aside and run again. |
| Sync log: "Reset failed" | Delete `ICONS_DIR` and run again for a fresh copy. It only holds downloaded icons, which is why custom icons live elsewhere. |
| Sync log: "`<format>`/ is missing" | That name in `SPARSE_FOLDERS` isn't a folder in the icons repo. Check for typos. |