# Daily Wallpaper

[![license](https://img.shields.io/github/license/crosleyzack/daily_wallpaper?color=blue)](https://github.com/crosleyzack/daily_wallpaper/blob/main/LICENSE)
[![release](https://img.shields.io/github/v/release/crosleyzack/daily_wallpaper?include_prereleases)](https://github.com/crosleyzack/daily_wallpaper/releases)
[![Rust CI](https://github.com/crosleyzack/daily_wallpaper/actions/workflows/ci.yaml/badge.svg)](https://github.com/crosleyzack/daily_wallpaper/actions/workflows/ci.yaml)
[![dependabot](https://github.com/crosleyzack/daily_wallpaper/actions/workflows/dependabot/dependabot-updates/badge.svg)](https://github.com/crosleyzack/daily_wallpaper/actions/workflows/dependabot/dependabot-updates)

Generates a daily wallpaper by pairing an image from `assets/wallpapers` and a quote from `data/quotes.json`

# Today's Wallpaper

![Todays Wallpaper](assets/wallpaper.png)

# Quick Start

### To Use This Wallpaper

`task sync` will pull todays wallpaper from the github repository. Daily wallpaper should be generated at midnight. `task set` will set the wallpaper as the background (only works as written on gnome).

Run `task install` to setup pull daily wallpaper on startup.

### Use My Own Wallpapers

To use your own wallpapers and quotes, you can either:

- fork the repo to change the quotes.json and wallpapers directory
- pass in custom flags to `create` wallpaper command

### Filter quotes by tag

Add an optional `tags` array to a quote, for example `"tags": ["time", "healing"]`.
Use `--tag` to choose a random quote with that exact, case-sensitive tag.
You can combine it with `--author` and `--wallpaper`. A quote must match every
filter you supply. Without `--tag`, quotes with and without tags are eligible.

```sh
cargo run -- create --tag peace --dry-run
cargo run -- create --tag time --author Seneca --dry-run
```

# Quotes Schema

Each entry in `quotes.json` requires only `quote` and `author`. All other fields are optional.

```json
{
  "type": "object",
  "description": "quotes.json schema",
  "properties": {
    "quote": {
      "type": "string",
      "description": "Specifies the quote to print",
      "exclusiveMinimum": 0,
    },
    "author": {
      "type": "string",
      "description": "Specifies the author for the quote",
      "exclusiveMinimum": 0,
    },
    "tags": {
      "type": "array",
      "items": { "type": "string" },
      "description": "Tags used by the --tag filter"
    },
    "fileRegex": {
      "type": "string",
      "description": "Defines the regex to filter wallpapers to select from. If unspecified, selects from all",
    },
    "wordsPerLine": {
      "type": "int",
      "description": "Defines words printed per line on the wallpaper. If unspecified, uses default",
    },
    "fontSize": {
      "type": "int",
      "description": "Defines the font size to be used. If unspecified, uses default. See https://imagemagick.org/script/command-line-options.php#pointsize",
    },
    "font": {
      "type": "string",
      "description": "Defines the font to print in. If unspecified, uses default. See https://imagemagick.org/script/command-line-options.php#font",
      
    },
    "fontColor": {
      "type": "string",
      "description": "Defines the color for the font to be printed in. If unspecified, uses default. See https://imagemagick.org/script/command-line-options.php#fill",
    },
    "gravity": {
      "type": "string",
      "description": "Defines the base location to print text on the wallpaper. If unspecified, uses default (North). See https://imagemagick.org/script/command-line-options.php#gravity",
    },
    "annotate": {
      "type": "string",
      "description": "Defines the location adjustment for font location to be printed. If unspecified, uses default. See https://imagemagick.org/script/command-line-options.php#annotate",
    },
  },
  "required": [ "quote", "author" ],
}
```

:warning:  Just because a field can be changed doesn't mean it should

# Acknowledgements

```json
[
  {
    "wallpapers": "landscape*.png",
    "author": "Louis Coyle",
    "source": "https://louie.co.nz/25th_hour/",
  },
  {
    "wallpapers": "buddha.png",
    "author": "Phil Distress",
    "source": "https://www.deviantart.com/phildistress/art/Moonlight-Meditation-811660312",
  },
  {
    "wallpapers": "iroh*.png",
    "author": "Damion Mauville",
    "source": "https://www.deviantart.com/damionmauville/gallery/63670706/avatar-wallpapers",
  },
  {
    "wallpapers": "cross.png",
    "author": "20YearsAnInfidel",
    "source": "https://www.reddit.com/r/Catholicism/comments/h7qt0w/free_friday_i_made_this_minimalist_st_francis/"
  },
  {
    "wallpapers": "dune.png",
    "author": "Illustrated Vectors",
    "source": "https://www.deviantart.com/illustratedvectors/art/Sand-Dune-Mojave-899873021",
  },
]
```
