| Feature | Complexity in libass | Complexity in xy-VSFilter | Complexity in MPC-HC |
|---------|----------------------|---------------------------|----------------------|
| `LayoutResX`, `LayoutResY` | Shipped | Shipped | Shipped |
| Non-integer `FontSize`, `\fs` | Shipped | Shipped | Trivial |
| Non-integer vector drawing coordinates | Shipped | Shipped | Very easy; currently parsed but rounded to integers |
| Non-integer `Margin*` | Trivial | Trivial | Trivial |
| `\t(\pos)` | Trivial | Trivial | Trivial |
| Non-truncated `\blur` kernel | Shipped | Easy? | Easy? |
| Baseline-relative `\fax` variant | Easy | Easy | Easy |
| Cumulative `\fay` variant | Easy | Easy | Easy |
| `BorderStyle` 4 | Shipped | Medium | Medium |
| Anamorphic `\blur` | Shipped | Shipped | Easy (if keeping existing low-quality blur); currently, anamorphic subtitles using `\blur` are not reproduced faithfully |
| `\xblur`, `\yblur` | Easy (add syntax to control existing functionality) | Easy (add syntax to control existing functionality) | Easy add-on to anamorphic `\blur` |
| Camera distance override tag | Easy (add syntax to control existing functionality) | Easy (add syntax to control existing functionality) | Easy (add syntax to control existing functionality) |
| Some way to include literal `{` in text | Easy (needs an agreed-upon syntax); `\{` shipped but incompatible with including literal `\` in text | Easy (needs an agreed-upon syntax) | Easy (needs an agreed-upon syntax) |
| Some way to include literal HTML in text | HTML override tags not supported, always rendered literally | Easy (needs an agreed-upon syntax) | Easy (needs an agreed-upon syntax) |
| `\be` scaling | [Bitrotten branch exists](https://github.com/libass/libass/issues/407#issuecomment-651420225) for implementation, needs rebase & assembler code | libass branch port (currently, `\be` is scaled poorly) | libass branch port (currently, `\be` is not scaled) |
| `\be` with an explicit scale parameter | Easy add-on to `\be` scaling | Easy add-on to `\be` scaling | Easy add-on to `\be` scaling |
| Explicit enabling of kerning + ligatures | Whole-file control shipped: `Kerning: yes`, ligatures always on | [WIP commit exists](https://github.com/astiob/xy-VSFilter/commit/complex-shaping) for implementation | xy-VSFilter commit port |
| Explicit disabling of kerning + ligatures without `\fsp` | Easy | ? (probably same as individual OpenType feature control) | ? (probably same as individual OpenType feature control) |
| OpenType feature override tags | Easy | ? | ? |
| OpenType language overrides | Easy; whole-file control shipped: `Language: en` | ? | ? |
| Alpha gradients | Medium hard ([PR exists](https://github.com/libass/libass/pull/666) for `fadeawaywidth`/`fadeawayheight`) | Medium hard (perhaps similar to `fadeawaywidth`/`fadeawayheight`) | Medium hard (perhaps similar to `fadeawaywidth`/`fadeawayheight`) |
| `fadeawaywidth`/`fadeawayheight` scale independence | Questioned in the PR | Easy | Currently exhibits mysterious behaviour, needs debugging |
| Blurred vector clips | Medium (functionality exists but doesn’t fit pipeline) | Medium (functionality exists but doesn’t fit pipeline) | Medium (functionality exists but doesn’t fit pipeline) |
| Colour gradients | Hard | Hard? (but VSFilterMod did it) | Hard? (but VSFilterMod did it) |
| Bidirectional text layout across override tags | Easy; shipped with `Encoding` `-1` | Hard | Hard |