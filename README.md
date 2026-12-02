# Ondara custom themes

A list of themes to install in [Ondara](https://github.com/tmac2k/gnome-ondara):
custom Ondara themes kept in this repository, and Omarchy themes from other
GitHub repositories. Anyone can make a repository like this for their own
collection.

Everything is listed in [`ondara-themes.json`](ondara-themes.json) at the root.

## The manifest

```json
{
  "$schema": "./schema/ondara-themes.schema.json",
  "version": 1,
  "name": "My Ondara themes",
  "themes": [
    { "name": "Harbor Night", "path": "themes/harbor-night" }
  ],
  "omarchy": [
    { "name": "Osaka Jade", "url": "https://github.com/Justikun/omarchy-osaka-jade-theme" },
    { "name": "Synthwave Dark", "url": "https://github.com/bjarneo/100-themes", "ref": "main", "path": "synthwave/dark" }
  ]
}
```

| Field | Required | What it is |
|---|---|---|
| `version` | yes | Always `1` for now. |
| `name` | no | A label for the collection. |
| `themes[]` | no | Custom Ondara themes in this repository. |
| `themes[].path` | yes | The theme's folder, `themes/<slug>`. |
| `themes[].name` | no | Display name; defaults to the slug in title case. |
| `omarchy[]` | no | Omarchy themes hosted elsewhere on GitHub. |
| `omarchy[].url` | yes | The repository URL, without `/tree/...`. |
| `omarchy[].ref` | no | Branch, tag or commit; defaults to the default branch. |
| `omarchy[].path` | no | The theme's folder, for repositories holding several themes. |
| `omarchy[].name` | no | Display name; defaults to one made from the repository name. |

[`schema/ondara-themes.schema.json`](schema/ondara-themes.schema.json)
describes the same format, so editors that read `$schema` (VS Code does)
check the file as you type.

## Adding a custom Ondara theme

Make a folder under `themes/` and list it in `themes`:

```
themes/harbor-night/
├── colors.toml        # required
├── light.mode         # optional, empty: marks a light theme
└── backgrounds/       # optional: .jpg, .jpeg, .png or .webp wallpapers
```

`colors.toml` uses the same keys as Omarchy's, which is what Ondara reads:

```toml
accent = "#7aa2f7"
background = "#1a1b26"
foreground = "#c0caf5"
cursor = "#c0caf5"
selection = "#283457"
color0 = "#15161e"
color1 = "#f7768e"
color2 = "#9ece6a"
color3 = "#e0af68"
color4 = "#7aa2f7"
color5 = "#bb9af7"
color6 = "#7dcfff"
color7 = "#a9b1d6"
color8 = "#414868"
color9 = "#f7768e"
color10 = "#9ece6a"
color11 = "#e0af68"
color12 = "#7aa2f7"
color13 = "#bb9af7"
color14 = "#7dcfff"
color15 = "#c0caf5"
```

Only `#rrggbb` colors are kept, and a theme needs at least `background` and
`foreground`. Nothing else in the folder runs.

## Adding an Omarchy theme

Add the repository URL to `omarchy`. Omarchy themes keep their colors in
`colors.toml`, or `alacritty.toml` for older themes; Ondara takes those and the
`backgrounds/` folder and ignores everything else.

When one repository holds many themes, as
[bjarneo/100-themes](https://github.com/bjarneo/100-themes) does, give the
repository URL in `url` and the theme's folder in `path`. For
`https://github.com/bjarneo/100-themes/tree/main/synthwave/dark` that is
`"url": "https://github.com/bjarneo/100-themes"`, `"ref": "main"`,
`"path": "synthwave/dark"`.
