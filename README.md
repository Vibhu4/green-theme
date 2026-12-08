# Emerald Green Anime — Yapfast port

## Included

- emerald accent direction
- Bundled 16:9 anime night-scene wallpaper 
- Rounded surfaces, subtle mint rims, soft shadows, scanlines and vignette
- Restrained ambient dust and send-message sparkles
- Animated unread indicator and fade transitions
- Options for glass blur/opacity, wallpaper softness/dimming, message layout, rail side and particles
- Classic, bubble and card message layouts

## Test on Arch / Linux

From the root of a clone of `yapfast/themes` (or any folder):

```bash
yapfast theme check ./themes/not-another-anime
yapfast --theme-dev ./themes/not-another-anime
```

The first command checks the package; the second opens the live theme-development view. Once the theme is in a public GitHub repository, Yapfast can install it from a GitHub link in **Settings → Themes**.

## Listing it in the Yapfast theme catalog

The official `yapfast/themes` repository expects themes at `themes/<name>/`. To request a marketplace listing, publish this folder in a public GitHub repo, then run:

```bash
yapfast theme check ./themes/not-another-anime --marketplace
```

Use the SHA-256 printed by that command in a pull request to `yapfast/themes/catalog.json`, along with your public repository URL, full commit hash and a raw URL to a genuine Yapfast screenshot. The catalog pins the commit and file hash, so don't use the ZIP's SHA-256 in place of the CLI output.


## Attribution

The visual direction and theme adaptation are based on the pinned NotAnotherAnimeTheme revision above. The included wallpaper is newly generated for this port, not the original project's hosted background image.
