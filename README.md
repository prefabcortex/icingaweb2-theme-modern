# Modern theme for Icinga Web

A calm theme with a dark and a light mode. Near black or near white, thin quiet lines
instead of shadows, muted text and one accent color. Each mode is a full design of its own.

The module has nothing but the theme. It needs no other module. Made with Icinga Web 2.14,
the light mode needs 2.10 or newer.

![The services in Icinga Web, half in the light and half in the dark mode](screenshots/modern.png)

## Install

```
git clone https://github.com/prefabcortex/icingaweb2-theme-modern.git /usr/share/icingaweb2/modules/moderntheme
icingacli module enable moderntheme
```

Keep the folder name `moderntheme`. With another name the theme works, but without its fonts.

Then choose the theme `moderntheme/modern` under *My Account → Preferences*, or for
everyone under *Configuration → Application → General*. The theme mode (dark, light, as the
system) works as usual.

## Files

All files are in `public/css`:

| File                       | What it does                                                        |
|----------------------------|---------------------------------------------------------------------|
| `themes/modern.less`       | The theme itself. Brings the parts together and adds the light mode |
| `parts/dark.less`          | The dark mode: the colors, as Icinga's variables                    |
| `parts/light.less`         | The light mode: the same colors, as CSS variables                   |
| `parts/type.less`          | The fonts and their sizes                                           |
| `parts/spacing.less`       | The room in lists and between the sections of a page                |
| `parts/menu.less`          | The menu: only the chosen page is marked                            |
| `parts/controls.less`      | Fields, buttons and tabs                                            |
| `parts/frames.less`        | Thin lines, round corners, scrollbars                               |

Only finished themes may be in `themes`: Icinga offers every entry there as a theme,
folders too. So the parts are in `parts`.

The theme changes Icinga's variables and only a few rules. So Icinga and its modules follow
the theme without more work.

Icinga keeps the CSS until the theme file changes. It does not look at the parts. So after
a change to a part, reload with Ctrl+Shift+R, or touch `themes/modern.less`.

## About

Made by Dominic Blaß, https://www.prefabcortex.com. Not a part of Icinga.

## License

GPL-3.0-or-later, see `LICENSE`.

The fonts in `public/img/fonts` are [Inter](https://github.com/rsms/inter) 4.1 and
[JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) 2.304, both under the SIL Open Font
License. The license texts are next to them.
