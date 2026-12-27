# ATARI SHERWAN PS4 — Shop acceptance checklist

This checklist validates the website interface, not jailbreak reliability.

## Before testing
- Confirm the console system software version in Settings > System > System Information.
- Keep a copy of the current repository commit for rollback.
- Never advertise a firmware as supported solely because it appears in a menu.

## Browser tests
- [ ] Open https://atarisherwan.github.io/ps4/ on a PS4 browser.
- [ ] Confirm ATARI SHERWAN logo, title, and background display correctly.
- [ ] Confirm Home, Firmware, All Versions and Information links work.
- [ ] Confirm the firmware detector either displays the correct version or clearly says it is unknown.
- [ ] Confirm selecting a firmware in All Versions shows an accurate status message.
- [ ] Confirm unavailable versions do not claim to be supported.
- [ ] Confirm the site is readable on mobile and PS4 without horizontal scrolling.
- [ ] Confirm Clear saved host preferences does not falsely claim to delete browser cache.
- [ ] Refresh the page and check for stale cached UI.
- [ ] Confirm official GoldHEN release link opens correctly.

## Firmware page audit
- [ ] Verify each linked HTML page exists and its own relative assets load.
- [ ] Record firmware-specific results separately; do not assume cross-version compatibility.
- [ ] Compare GoldHEN binaries with official upstream releases and their licenses before updating.
- [ ] Avoid replacing binary payloads or exploit chains without explicit version compatibility validation.

## Release status
Interface deployed. Actual GoldHEN execution, exploit stability, offline caching and console-specific compatibility remain unverified until tested on real devices.
