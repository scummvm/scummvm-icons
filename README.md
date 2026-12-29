# ScummVM Game Icons

This repository contains high-resolution icons of [ScummVM-compatible games](https://www.scummvm.org/compatibility/) that can be used in the [ScummVM launcher](https://docs.scummvm.org/en/latest/use_scummvm/the_launcher.html#the-launcher), with the [taskbar integrations](https://docs.scummvm.org/en/latest/use_scummvm/taskbar_integration.html), for the [Discord integration](https://docs.scummvm.org/en/latest/settings/misc.html#discord), or plain old desktop shortcuts. See [the ScummVM documentation](https://docs.scummvm.org/en/latest/settings/gui.html#updateicons) for instructions on how to use those icons in ScummVM.

## Contributing

Check the [Table of Contents](TOC.md) to see what icons we're missing. This covers every stable ScummVM game, so prioritize mainstream titles over minor fan games and tech demos.

To send us your icons:

- If you're familiar with Git, use a [pull request](https://github.com/scummvm/scummvm-icons/pulls). Be sure to update the `TOC.md` accordingly.
- Otherwise just open an [issue](https://github.com/scummvm/scummvm-icons/issues) with your icons attached. Put them inside a ZIP so Github doesn't mangle the images.

Icons should follow this format:

- PNG format with an alpha transparent background.
- 512x512px size.
- `<engine>-<game>.png` filename (use the IDs in the TOC).

## Icon Guidelines

When designing or preparing a new icon:

- **Subject**: Focus on a recognizable element from the game, such as a main character, iconic item, or clean title logo, rather than cropping a raw rectangular screenshot.
- **Scalability**: Keep details clear at all sizes supported by the ScummVM launcher, including smaller sizes also used by the taskbar and Discord Rich Presence.
- **Background contrast**: Ensure light and dark edges and text stay visible against both white and black backgrounds (this can be accomplished by adding a thin contrasting outline or edge highlight around dark text).
- **Avoid drop shadows**: Avoid adding heavy outer drop shadows to the PNG itself, since the ScummVM screenshots page already applies CSS drop shadows to icons.
- **Avoid unmodified source material**: Do not copy third-party icons (such as unmodified GOG icons) or copyrighted box art verbatim; derive icons cleanly from in-game artwork, title screens, or original vector/pixel work with proper transparency.

Commits should follow this message format in order to comply with our standards:

`ICONS: Add icon for The Great Adventures of ScummVM` or  
`ICONS: Update icons for The Even Greater Adventures of ScummVM`

Variants of the same game can have the same icon. For engines with lots of games (eg. Wintermute, Glk) it might be better to have a generic `<engine>.png` icon to cover all the games.
