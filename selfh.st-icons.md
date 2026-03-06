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

### Deploy Docker Container

The template is not yet available in the unRAID Community Applications so you will need to install it manually by downloading https://github.com/sceather/unraid-templates/blob/main/selfhst-icons.xml and place it in:
```
/boot/config/plugins/dockerMan/templates-user/
```
Select a location on your unRAID server where you will host the icon collection, something like this:

```
/mnt/user/appdata/selfhst-icons
```

We will be useing git to copy the icons..


Now when you go to your unRAID docker page and click ADD CONTAINER, you should have selfhst-icons as an option. Select that and all of the fields will be populated. Make sure you use a free port from your system, set the ICON_SOURCE to local, set STANDARD_ICON_FORMAT to the format you want(svg is what I use), and it is very important all the mounted volumes are correct for your system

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


