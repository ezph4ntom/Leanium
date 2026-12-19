# Changelog

Leanium versions follow the Helium release they are built from. A rebuild of the same Helium
version gets a suffix, for example `0.21.3.1-r2`.

## 0.23.4.1

Based on Helium 0.23.4.1 (Chromium 159.0.8154.112). Newer Chromium with its security fixes (Chrome
159.0.8154.107 was reported to fix 236 security bugs, 22 of them Critical); use this instead of 0.23.1.1.

- **Leanium now keeps Helium's own look.** It only changes the name, the cup logo and the built-in
  password manager. Helium's tabs (with their separator lines), layout, colours and new-tab page are
  back. The five look patches (page card, one-row layout, squarer tabs, purple accent, new-tab page)
  are kept, unused, in `patches/optional/` in case they are wanted again.
- Existing profiles keep the settings the old look saved: if the colour stays purple, choose
  *Settings → Appearance → Reset to default*; the one-row layout can be changed there too. Saved
  passwords are not affected.
- Brings Helium's changes since 0.23.1.1, such as clearer contrast for toggles and tabs, a selected-tab
  outline in high-contrast mode, page preloading turned off, and blank new tabs that stay in their
  container.
- Built-in password manager, *Autofill and passwords* in Settings, *⋮ → Password Manager*, the
  "passwords are local only" note, the About-page update notice and the branding are unchanged.
- Build scripts: `scripts/update_src.py` understands the wildcard lines Helium 0.23 added to its
  resource list.

## 0.23.1.1

Based on Helium 0.23.1.1 (Chromium 159.0.8154.58). Newer Chromium with its security fixes (Chrome 159
was reported to fix 273 security bugs, 6 of them Critical); use this instead of 0.22.7.1.

- Brings Helium's changes since 0.22.7.1, such as cheaper rounded page corners and a prompt before
  Widevine (DRM video) is installed and used.
- Leanium's look (including the squarer tabs of 0.22.7.1-r2), built-in password manager, About-page
  update notice and branding are unchanged.
- Patches rebuilt for Chromium 159: *Autofill and passwords* in Settings (the settings menu and main
  page are now `.html.ts` files), the "passwords are local only" note, the purple accent theme and the
  new-tab page (its voice/Lens setting moved to `ntp_load_time_data.cc`).

## 0.22.7.1-r2

Same browser as 0.22.7.1 (Helium 0.22.7.1, Chromium 158.0.8127.107) with a new tab shape.

- Tabs are squarer: rounded rectangles with 6 px corners instead of pills. They stay separate shapes
  with no separator lines, and narrow tabs get smaller corners.
- Unchanged and checked: the close button (×) shows on the active tab, and on any other tab only while
  the mouse is over it, where it can be clicked; tab colours follow the theme chosen in *Settings →
  Appearance*, and the default is still Leanium's purple.
- The About page does not announce this rebuild, because its version number is still 0.22.7.1.

## 0.22.7.1

Based on Helium 0.22.7.1 (Chromium 158.0.8127.107). Newer Chromium with its security fixes
(Chromium 158.0.8127.88 and .107 fixed 230 security bugs, 22 of them Critical, among them bugs in
Passkeys and Autofill).

- Brings Helium's changes since 0.22.2.1, such as the new settings menu and tab strip, and the
  optional *clear data on exit* settings (all off by default; saved passwords are not among them).
- Leanium's look, built-in password manager, About-page update notice and branding are unchanged.
- Scripts: `apply.py` supports Helium 0.22.7's new layout, where Helium's own files live in
  `helium-chromium/chromium/`; the About-page update check patch was rebuilt for it.

## 0.22.2.1

Based on Helium 0.22.2.1 (Chromium 158.0.8127.36). Newer Chromium with its security fixes.

- The About page (*⋮ → Help → About Leanium*) now says when a newer Leanium is on GitHub, with a
  link to download it. It only asks GitHub while that page is open and never downloads or installs
  anything by itself. It follows the *Allow automatic browser updates* switch in
  *Settings → Privacy and security → Leanium services*.
- The "Import from other browsers" step of the first-run setup shows the Leanium cup instead of
  Helium's icon (the last visible Helium logo).
- Includes everything from 0.21.3.1-ui-r3: the new look, the kept theme colour, and the installer
  that replaces the files of a same-version rebuild.
- Scripts: support Helium 0.22's new build layout; `update_src.py` only copies the logo files that
  changed, so a small change no longer recompiles for an hour.

## 0.21.3.1-ui-r3

Based on Helium 0.21.3.1 (Chromium 157.0.8103.78). Installer fix for 0.21.3.1-ui-r2.

- Installing over an earlier build of the same version now really replaces the browser files.
  Before, the installer kept the old files when their sizes matched, so installing 0.21.3.1-ui-r2
  over 0.21.3.1-ui changed nothing and the theme fix never arrived.
- Includes the theme fix from 0.21.3.1-ui-r2 (the chosen colour is kept after a restart).

## 0.21.3.1-ui-r2

Based on Helium 0.21.3.1 (Chromium 157.0.8103.78). Bug fix for 0.21.3.1-ui.

- The colour you pick in *Customize Leanium* is kept after closing and reopening the browser.
  Before, the grey colour was replaced by the purple accent at every start.

## 0.21.3.1-ui

Based on Helium 0.21.3.1 (Chromium 157.0.8103.78). Same browser as 0.21.3.1 with a new look.

- One top bar: tabs and address bar in a single row (Helium's compact layout, now the default).
- Pill-shaped tabs without separator lines; the page floats as a rounded card.
- Purple accent from the cup logo for tabs, toggles, buttons and the frame.
- New-tab page with the cup logo, a search box (your default search engine) and a soft gradient.
- First-run setup page uses the cup logo and Leanium colours.
- *Password Manager* in the main menu, a "passwords are local only" reminder in password settings,
  and "Leanium, based on Helium" on the About page.
- uBlock Origin's lists are named "Helium filters (via Leanium)".
- Existing profiles that still use the grey default switch once to the new theme and layout; both
  can be changed back in *Settings → Appearance*.

## 0.21.3.1

Based on Helium 0.21.3.1 (Chromium 157.0.8103.78). First release with a downloadable installer.

- *Autofill and passwords* is back in Settings. Helium hides it, so saved passwords were only
  reachable by typing `leanium://password-manager/passwords`.
- Internal pages now use `leanium://` instead of `helium://`.
- New logo: a larger cup with a sparkle, and a matching new-tab icon.
- The first-run setup page and uBlock Origin's labels now say Leanium.
- The setup page no longer claims there is no built-in password manager.
- Fixed "Helium" still showing in the Korean, Amharic, Telugu, Gujarati and Odia translations.

## 0.21.1.1

Based on Helium 0.21.1.1 (Chromium 157.0.8103.38). Build-it-yourself only.

- Chromium's built-in password manager enabled, with saving on by default.
- Renamed to Leanium with its own logo, install IDs and profile, so it installs next to Helium.
