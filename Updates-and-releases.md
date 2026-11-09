This fork follows upstream slot. When upstream releases a new version, the fork merges it and releases its own version within a day, with the fork's features on top.

## Updating

Use **Network > Check for Updates** on the device. It installs this fork's releases, never upstream's, so you keep the fork's features. Your settings and saves stay on the card.

You can also copy the contents of the `slot-<version>` folder in the release ZIP onto the card.

## Version numbers

A fork release uses upstream's version with a suffix. `v1.15.2-pvaibhav.1` is the first fork release built on upstream 1.15.2, and `v1.15.2-pvaibhav.2` is the second. A fork release always counts as newer than the upstream version it's built on.

## When releases happen

The fork checks for a new upstream release every day at 07:30 in Berlin (01:30 in New York). New fork features ship when they're built and tested, and every later release carries them forward.

Each release lists its changes on the [releases page](https://github.com/pvaibhav/slot/releases). Upstream's changes are in upstream's [changelog](https://github.com/BrandonKowalski/slot/blob/main/CHANGELOG.md).
