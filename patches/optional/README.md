# Optional look patches (not applied)

Since Leanium 0.23.4.1, Leanium keeps Helium's own look: only the rebranding and the password
manager are changed. These patches gave Leanium its earlier look (up to 0.23.1.1). They are kept
here in case they are wanted again; `scripts/apply.py` and `scripts/update_src.py` only use
`patches/*.patch`, so nothing in this folder is applied.

| Patch | What it did |
| --- | --- |
| `tierB-01-floating-content-card.patch` | page floats as a card: 8 px gap, 12 px corners |
| `tierB-02-unified-top-bar.patch` | tabs and address bar in one row by default (one-time migration) |
| `tierB-03-pill-tabs.patch` | separate tabs with 6 dip corners, no separators, faint fill on inactive tabs |
| `tierB-05-leanium-accent-color.patch` | purple accent #B048C4 as the default theme (one-time migration) |
| `tierB-07-new-tab-page.patch` | new-tab page with the cup logo, a search box and a gradient |

To use one again, move it back to `patches/` and rebuild. They were last made against Helium
0.23.1.1 (Chromium 159.0.8154.58); on a newer Helium they may need rebuilding first
(`repatch.sh start|finish <patch>`).
