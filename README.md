# Lackluster for Zed

A mostly monochrome, low-distraction theme family for the [Zed editor](https://zed.dev/), ported from [slugbyte/lackluster.nvim](https://github.com/slugbyte/lackluster.nvim).

## Included themes

| Variant | Syntax characteristics |
| --- | --- |
| **Lackluster** | Upstream default; cool slate strings and neutral keywords. |
| **Lackluster Hack** | Green `return`, blue exception keywords. |
| **Lackluster Mint** | Green type names and primitive types. |
| **Lackluster Dark** | Deliberately very muted syntax; dusty-red strings. |
| **Lackluster Night** | Yellow strings, blue builtins/returns/exceptions. |

All five variants are dark themes. The original upstream uses the same UI palette for all five and changes syntax highlighting per variant. This port follows that behavior.

## Design and compatibility

The hex palette and syntax-color assignments come from `lua/lackluster/color.lua`, `lua/lackluster/color-special.lua`, and `lua/lackluster/create-theme.lua` in the upstream project. Terminal ANSI colors follow upstream `extra/ghostty/lackluster`, and the UI is adapted to Zed's theme schema v0.2.0.

Zed's syntax captures differ from Neovim's. Specific captures like `keyword.return` and `keyword.exception` will only show their distinctive colors where Zed's language grammar exposes matching captures; otherwise the generic `keyword` rule wins. This is a Zed adaptation, not a byte-for-byte rendering of Neovim.

## Attribution and license

- Original Neovim theme: [Duncan Marsh (slugbyte)](https://github.com/slugbyte).
- Zed port: [Suyog Tandel (lockedmutex)](https://github.com/lockedmutex).
- Upstream project: [lackluster.nvim](https://github.com/slugbyte/lackluster.nvim).

Both the original theme and this port are licensed under the MIT License.
See [LICENSE](LICENSE) for details.

This is an unofficial community port, not endorsed by the upstream
maintainer or Zed.
