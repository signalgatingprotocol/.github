# Brand

Signal Gating looks like a railway signal panel. Messages run along tracks. A level arm stops them.

## Logo

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo-dark.svg" />
  <img src="logo-light.svg" alt="Signal Gating" height="48" />
</picture></p>

| File | Where it goes |
| --- | --- |
| [`logo-light.svg`](logo-light.svg) | White and light pages |
| [`logo-dark.svg`](logo-dark.svg) | Green and dark pages |
| [`icon.svg`](icon.svg) | Browser tabs, or anywhere the name is already close by |
| [`avatar.png`](avatar.png) | Profile pictures |

- The arm always sits on a dark color. On white, that is the green square.
- The arm in the logo is always level. A lowered arm means go. Use it only for an open gate in a diagram or control.
- Leave space the height of the arm on every side.
- Keep the icon at 16 pixels or larger and the logo at 20.
- Do not recolor, tilt, outline or redraw it.

<img src="grid.svg" alt="The icon on its grid" width="160" />

The icon is drawn on 8 by 8 squares. The arm is six by two, the post is one by six and the white band is one wide.

## Name

- **Signal Gating** in a sentence and in the logo.
- **Signal Gating Protocol** as the full name, for the organization and page titles.
- `signal-gating` for the package.
- Spell it out. Do not shorten it to SGP.

## Color

<img src="colors.svg" alt="The six colors, sized by how much to use: mostly green, very little red" width="100%" />

| Color | Hex | Use |
| --- | --- | --- |
| Panel green | `#0c4635` | The main color. Large areas |
| Dark green | `#08271f` | The icon and dark pages |
| Off-white | `#f3f6ef` | Text and tracks on green |
| White | `#ffffff` | Light pages and the band on the arm |
| Ink | `#10231c` | Text on white |
| Signal red | `#ff6a52` | The arm, and messages that were stopped |

Red means stopped. Nothing else is red. Red text on white is `#d13a22`, so it stays readable.

## Type

[Overpass](https://fonts.google.com/specimen/Overpass) for words and [Overpass Mono](https://fonts.google.com/specimen/Overpass+Mono) for code. Both are free. Overpass comes from the lettering on American highway signs.

Headlines are medium weight, headings are semibold and text is regular.

## Words

Say what happened, with the number. Use words a person outside the field knows. Say what it does not do.

| Write | Not |
| --- | --- |
| Twelve alerts in. Three reach the agent. | Reduces handler load by 75% |
| Gates decide which messages each agent sees. | Typed, gated, observable signal flow |
| It runs inside one Python program. | Lightweight in-process runtime |

In one line: A Python library that decides which messages each agent sees, and records every decision.

## Pictures

Draw a real run and name the commit it came from. Tracks go left to right. A white track arrived. A gray-green track ends at the red mark that stopped it.

No gradients, shadows or stock art.
