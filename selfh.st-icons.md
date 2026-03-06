<img align="left" src="https://github.com/selfhst/icons/blob/main/svg/selfh-st.svg" width="70" />

selfh.st/icons is a collection of logos and icons for self-hosted (and non-self-hosted) software. The collection is available for browsing via the directory at [selfh.st/icons](https://selfh.st/icons) and served to users directly from this repo using the jsDelivr content delivery network. So you don't need to install anything if you want to use the jsDelivr CDN icons but the only reason I set this up was to self host the collection so I will guide you through how I set it up. 

## Links
- Website: https://selfh.st/icons/  
- Documentation: https://github.com/selfhst/icons/wiki  
- Project: https://github.com/selfhst/icons

<br/>

> [!IMPORTANT]
> Not yet listed in unRAID Community Applications

## Formats
When available, SVG icons are used as the starting point for all icon formats. Otherwise, PNG is used.

 | Format | Availability |
 | --- | :---: |
 | SVG  | Most |
 | PNG | All |
 | WebP | All |
 | AVIF | All |
 | ICO<sup>1</sup> | All |

<sup>1</sup>Includes the following sizes: 16x16, 32x32, 48x48, 64x64, 128x128

## Custom Colors
By default, the directory provides SVG icons (when available) in standard, dark, and light colors. Users looking to display the icons using colors of their choice can become a [paid member of selfh.st](https://selfh.st/perks) or [deploy the collection themselves](https://github.com/selfhst/icons/wiki).

## Self Host Collection
The documentation covered on this page, [selfh.st/icons wiki](https://github.com/selfhst/icons/wiki), outlines the process for deploying a container to reference and colorize [selfh.st/icons](https://selfh.st/icons) via HEX color codes. I will go over how I did it.

### Create a User Script
We need to create a user script to sync icon files from the https://github.com/selfhst/icons GitHub repo to a local directory. 

1. Decide on a location on your unRAID server where you will host the icon collection, something like `/mnt/user/appdata/selfhst-icons`
2. Create a new user script and copy the below code into it. 
3. Modify the ICONS_DIR and SPARSE_FOLDER configuration to your setup. I am only syncing the svg and webp icons. You can do only one of them or all of them, it is up to you. 
4. Make sure the ICONS_DIR is correct!
5. Save the script and set it to run on a schedule, I just put it to weekly. Run the script! If it worked you can go check your ICONS_DIR to make sure they are there.

```sh
#!/bin/bash
#name=Sync selfhst/icons Repository
#description=Does a git sparse clone/checkout of only specific folder from the selfhst/icons GitHub repository to local storage

set -euo pipefail

# ============================================================================
# Configuration
# ============================================================================
REPO_URL="https://github.com/selfhst/icons.git"
ICONS_DIR="/mnt/apps_cache/appdata/selfhst-icons"
LOG_PREFIX="[selfhst-icons-sync]"
LOCK_FILE="/tmp/selfhst-icons-sync.lock"

# Folders to sync from the repository (add more as needed, e.g. "png webp avif ico")
SPARSE_FOLDERS="svg webp"

# ============================================================================
# Logging
# ============================================================================
log() {
    echo "${LOG_PREFIX} $(date '+%Y-%m-%d %H:%M:%S') $*"
}

# ============================================================================
# Lock file to prevent concurrent runs
# ============================================================================
exec 9>"${LOCK_FILE}"
if ! flock -n 9; then
    log "ERROR: Another instance is already running. Exiting."
    exit 1
fi

# ============================================================================
# Pre-flight checks
# ============================================================================
log "Starting selfhst/icons sync..."
log "Sparse checkout folders: ${SPARSE_FOLDERS}"

if ! command -v git &>/dev/null; then
    log "ERROR: git is not installed or not in PATH."
    log "On Unraid, install the NerdTools plugin (via Community Applications) and enable git."
    exit 1
fi

# ============================================================================
# Clone (sparse) or pull
# ============================================================================
if [ ! -d "${ICONS_DIR}" ]; then
    log "First run: sparse cloning repository..."

    git clone --depth 1 --filter=blob:none --sparse "${REPO_URL}" "${ICONS_DIR}" \
        || { log "ERROR: git clone failed. Check network connectivity and that the URL is correct."; exit 1; }

    cd "${ICONS_DIR}"
    git sparse-checkout set ${SPARSE_FOLDERS} \
        || { log "ERROR: git sparse-checkout failed."; exit 1; }

    log "Sparse clone completed successfully."

elif [ -d "${ICONS_DIR}/.git" ]; then
    log "Repository exists. Pulling latest changes..."
    cd "${ICONS_DIR}"

    # Ensure sparse-checkout is still configured correctly
    git sparse-checkout set ${SPARSE_FOLDERS}

    if ! git pull --ff-only; then
        log "WARNING: git pull --ff-only failed. Attempting fetch + reset to sync with remote..."

        # Detect the remote default branch instead of hardcoding 'main'
        default_branch=$(git remote show origin | sed -n 's/.*HEAD branch: //p')
        log "Detected default branch: ${default_branch}"

        git fetch origin
        git reset --hard "origin/${default_branch}" \
            || { log "ERROR: Recovery sync failed. Manual intervention may be needed."; \
                 log "Try deleting ${ICONS_DIR} and re-running this script for a fresh clone."; exit 1; }
        log "Recovery sync completed successfully."
    else
        log "Pull completed successfully."
    fi

else
    log "ERROR: ${ICONS_DIR} exists but is not a git repository."
    log "Back up or remove this directory, then re-run the script for a fresh clone."
    exit 1
fi

# ============================================================================
# Verify icon directories and log file counts
# ============================================================================
log "Verifying icon directories..."
for fmt in ${SPARSE_FOLDERS}; do
    if [ -d "${ICONS_DIR}/${fmt}" ]; then
        count=$(find "${ICONS_DIR}/${fmt}" -maxdepth 1 -type f | wc -l)
        log "  ${fmt}/: ${count} files"
    else
        log "  WARNING: ${fmt}/ directory not found in repository"
    fi
done

# ============================================================================
# Set permissions (world-readable for container access)
# ============================================================================
log "Setting read-only permissions for container access..."
chmod -R a+rX "${ICONS_DIR}"

# ============================================================================
# Summary
# ============================================================================
total_size=$(du -sh "${ICONS_DIR}" 2>/dev/null | cut -f1)
log "Total disk usage: ${total_size}"
log "Sync complete."
exit 0
```

### Docker XML Template
The template is not yet available in the unRAID Community Applications so you will need to install it manually by downloading https://github.com/sceather/unraid-templates/blob/main/selfhst-icons.xml and place it in:

```
/boot/config/plugins/dockerMan/templates-user/
```

### Installing the Application

1. Navigate to the **Docker** tab in unRAID
2. Click **Add Container**
3. Select the **selfhst-icons** template
4. Settings will auto fill from the template but make sure they are correct for you.
    - **Host paths** volume mounts
    - **Port mappings** (ensure no conflicts)
    - **ICON_SOURCE** set to local
    - **STANDARD_ICON_FORMAT** set to the format you want(svg is what I use)
5. Click **Apply** to deploy the container


```yaml
      # Specify a different internal port for communication with the application
      PORT: 4050

      # Specify a primary custom icon color to easily apply or update icons in bulk
      # Note: See the 'Building Links' section below for how to reference the primary color in URLs
      PRIMARY_COLOR: 0f60d9

      # Set to 'local' to use local icon files (requires volume mount)
      ICON_SOURCE: local

      # Specify a remote URL to serve icons from somewhere other than this repository
      # Note: The URL must serve paths for /svg and the STANDARD_ICON_FORMAT below from its root
      REMOTE_URL: https://cdn.jsdelivr.net/gh/selfhst/icons@main

      # Specify an icon format to use when a custom color is not specified
      # By default, this is set to 'webp' as not all icons have SVG versions
      STANDARD_ICON_FORMAT: webp

    # Volumes are only required if ICON_SOURCE is set to 'local'
    volumes:
      - /local/path/to/svg:/app/icons/svg:ro  # Always required if ICON_SOURCE is 'local'
      - /local/path/to/png:/app/icons/png:ro  # Only required if ICON_SOURCE is 'local' and STANDARD_ICON_FORMAT is 'png'
      - /local/path/to/webp:/app/icons/webp:ro  # Only required if ICON_SOURCE is 'local' and STANDARD_ICON_FORMAT is 'webp'
      - /local/path/to/avif:/app/icons/avif:ro  # Only required if ICON_SOURCE is 'local' and STANDARD_ICON_FORMAT is 'avif'
      - /local/path/to/ico:/app/icons/ico:ro  # Only required if ICON_SOURCE is 'local' and STANDARD_ICON_FORMAT is 'ico'
      - /local/path/to/custom:/app/icons/custom:ro  # Optional mount for custom local icons
```
Now that the container is running check the logs and you should see something like:

```log
Icon server listening on port 4050
Icon source: Local volume
Cache settings: TTL 3600s, Max 500 items
```

### Building Links
Icons can be referenced with the following URL conventions:

| Icon | Link | Result |
| :---- | :---- | :---- |
| Standard | `https://example.com/bookstack` | Serves a standard icon without a custom color |
| Primary Color | `https://example.com/bookstack/primary` | Applies the custom color specified by the `PRIMARY_COLOR` variable |
| Custom Color | `https://example.com/bookstack/8803fc` | Applies a custom color via HEX color code |
| Custom Icon | `https://example.com/custom/bookstack.png` | Serves an icon from a user's custom collection |

