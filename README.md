# GUI lazy apps

`cmu-re-gui-lazy-apps` · Revised Store package · Mazda CMU150, firmware 74.00.324A

The HMI loads the scripts of data-only apps (favorites, network, AM radio, CD, eco energy, DAB, tutorial, system update) after the Home screen instead of before it. Any screen or alert for one of them loads it at once.

## Why

Before the HMI shows the Home screen it parses the script of every app MMUI sends data to, including apps nobody opens during boot (favorites, network, AM radio, CD, eco energy, DAB, tutorial, system update). This package holds their data messages until the Home screen is up and then loads them; any screen, alert or focus change for one of them loads it at once, so nothing is lost.

## What it changes

| File | How | Why |
|---|---|---|
| `/jci/gui/framework/js/GuiFramework.js` | 3way | data messages for favorites, netmgmt, amradio, cd, ecoenergy, dab, tutorial and sysupdate wait until HomeScreen is up, so those apps load after it; any screen or alert for one of them loads it at once |

`xml-node` edits address single nodes by XPath; `3way` edits are small diffs against the stock file. The Store merges them with every other installed package, refuses a real clash, and takes them back out on uninstall. No stock file is replaced as a whole.

## Install and uninstall

Install from the Revised Store app on the unit, then restart. Uninstall the same way: after the restart the unit behaves as stock again.

Safety: every change is recorded in the Store's vanilla index, so the boot-loop tripwire reverts it on its own if the unit fails to boot several times in a row. No package edits the boot script above the tripwire line.

## Requires

- `cmu-re-store (>= 0.13.4)`

## Part of

- `cmu-re-speedup-boot`

## Develop

```sh
sh test/run.sh                                  # manifest and payload checks
sh tools/mkpkg.sh <version> <rvp-pack> out.rvp   # build the .rvp
```

Releases: a `dev/vN` tag on `develop` gives a dev prerelease, a `vN` tag on `main` a release; CI packs the `.rvp` and attaches it to the GitHub release.
