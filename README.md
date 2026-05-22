# Liga RedHat Mono Nerd Font

[Red Hat Mono](https://github.com/RedHatOfficial/RedHatMono) patched with [Nerd Font](https://www.nerdfonts.com/) icons and [FiraCode](https://github.com/tonsky/FiraCode) programming ligatures.

## Weights

| File | Weight |
|------|--------|
| `LigaRedHatMonoNerdFont-Regular.otf` | Regular |
| `LigaRedHatMonoNerdFont-Italic.otf` | Italic |
| `LigaRedHatMonoNerdFont-Bold.otf` | Bold |
| `LigaRedHatMonoNerdFont-BoldItalic.otf` | Bold Italic |
| `LigaRedHatMonoNerdFont-Light.otf` | Light |
| `LigaRedHatMonoNerdFont-LightItalic.otf` | Light Italic |
| `LigaRedHatMonoNerdFont-Medium.otf` | Medium |
| `LigaRedHatMonoNerdFont-MediumItalic.otf` | Medium Italic |
| `LigaRedHatMonoNerdFont-SemiBold.otf` | SemiBold |
| `LigaRedHatMonoNerdFont-SemiBoldItalic.otf` | SemiBold Italic |

## Installation

### macOS

Copy the fonts from the `fonts/` directory to `~/Library/Fonts/`.

### Linux

Copy the fonts from the `fonts/` directory to `~/.local/share/fonts/` and run `fc-cache -fv`.

## Terminal configuration

The font family name is **`Liga RedHatMono Nerd Font`**.

### Ghostty

```
font-family = Liga RedHatMono Nerd Font
```

### Kitty

```
font_family      Liga RedHatMono Nerd Font Regular
bold_font        Liga RedHatMono Nerd Font Bold
italic_font      Liga RedHatMono Nerd Font Italic
bold_italic_font Liga RedHatMono Nerd Font Bold Italic
```

### WezTerm

```lua
config.font = wezterm.font('Liga RedHatMono Nerd Font')
```

### Alacritty

```yaml
font:
  normal:
    family: Liga RedHatMono Nerd Font
```

## How it was built

These fonts are the product of two patchings applied in sequence:

**Step 1 — Nerd Font icons** were added by [FabianBeiner/RedHatMono-Nerd-Fonts](https://github.com/FabianBeiner/RedHatMono-Nerd-Fonts) using the [Nerd Fonts](https://github.com/ryanoasis/nerd-fonts) patcher. Source: release [`4.1.0-NF`](https://github.com/FabianBeiner/RedHatMono-Nerd-Fonts/releases/tag/4.1.0-NF) (commit `dcbca05`).

**Step 2 — Programming ligatures** were added using [ToxicFrog/Ligaturizer](https://github.com/ToxicFrog/Ligaturizer) (commit `c406518`), which copies ligature glyphs from [FiraCode](https://github.com/tonsky/FiraCode) into the target font via FontForge. Each weight was matched to the closest FiraCode weight:

| Font weight | FiraCode source |
|---|---|
| Light | FiraCode Light |
| Regular, Italic, LightItalic, MediumItalic, SemiBoldItalic | FiraCode Regular |
| Medium | FiraCode Medium |
| Bold, SemiBold, BoldItalic | FiraCode Bold |

### Reproduction

With [FontForge](https://fontforge.org/), [git-lfs](https://git-lfs.com/), and [gh](https://cli.github.com/) available:

```sh
# Fetch source fonts (Nerd Font-patched RedHat Mono)
git clone https://github.com/FabianBeiner/RedHatMono-Nerd-Fonts /tmp/RedHatMono-Nerd-Fonts

# Fetch Ligaturizer + FiraCode ligature source
git clone https://github.com/ToxicFrog/Ligaturizer /tmp/Ligaturizer
git -C /tmp/Ligaturizer submodule update --init --depth=1 fonts/fira

# Ligaturize all regular-width weights
mkdir -p /tmp/redhatmono-ligaturized
cd /tmp/Ligaturizer
for font in /tmp/RedHatMono-Nerd-Fonts/fonts/otf/regular/*.otf; do
  fontforge -lang=py -script ligaturize.py "$font" \
    --output-dir=/tmp/redhatmono-ligaturized/ \
    2>&1 | grep -v "This contextual rule applies no lookups\." \
          | grep -v "Bad device table"
done
```

## Ligatures

Ligatures come from FiraCode. A full list is documented in the [FiraCode README](https://github.com/tonsky/FiraCode#whats-in-the-box).

Common examples: `->` `=>` `!=` `!==` `===` `<=` `>=` `<>` `::` `...` `/**`

## Licences

- **Red Hat Mono** — [SIL Open Font Licence 1.1](https://scripts.sil.org/OFL)
- **Nerd Fonts** — [MIT](https://github.com/ryanoasis/nerd-fonts/blob/master/LICENSE)
- **FiraCode** — [SIL Open Font Licence 1.1](https://github.com/tonsky/FiraCode/blob/master/LICENSE)
- **Ligaturizer** — [Apache 2.0](https://github.com/ToxicFrog/Ligaturizer/blob/master/LICENSE)
