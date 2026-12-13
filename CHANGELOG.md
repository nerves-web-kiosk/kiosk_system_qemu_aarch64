# Changelog

## v0.4.0

This is a major Buildroot update with security and feature updates throughout.
It also includes the latest Erlang/OTP security fixes.

It does not appear that custom systems require modification for this upgrade,
but your system might use something not tested by the officially supported ones.

* Changes
  * Use Nerves 2.0.0-pre.13 to create official system artifacts

* Package updates
  * [nerves_system_br 1.36.1](https://github.com/nerves-project/nerves_system_br/releases/tag/v1.36.1)
  * [Buildroot 2026.11](https://lore.kernel.org/buildroot/877bhqpev7.fsf@dell.be.48ers.dk/T/)
  * [Erlang/OTP 29.2](https://erlang.org/download/OTP-29.2.README.md)

## v0.3.5

This is a Linux kernel security release. It fixes CVE-2026-98232.

* Package updates
  * Linux 6.18.66

## v0.3.4

This is an Erlang security and bug fix release.

* Package updates
  * [nerves_system_br 1.35.5](https://github.com/nerves-project/nerves_system_br/releases/tag/v1.35.5)

## v0.3.3

This is a security and bug fix release.

* Package updates
  * [nerves_system_br 1.35.4](https://github.com/nerves-project/nerves_system_br/releases/tag/v1.35.4)
  * [Buildroot 2026.08.2](https://lore.kernel.org/buildroot/buildroot-2026.08.2-announce-1794940330@buildroot.org/T/)
  * [fwup 1.17.2](https://github.com/fwup-home/fwup/releases/tag/v1.17.2)

## v0.3.2

* Changes
  * Use Nerves 2 to create official system artifacts. Generated artifacts work
    on both Nerves 1 and Nerves 2 like in the previous release.
  * Publish SHA256 checksums (checksum.exs) to Hex.pm
  * Remove hardcoded BR2_CCACHE since it's build-time configurable now

## v0.3.1

This is a security and bug fix release.

* Package updates
  * [nerves_system_br 1.35.3](https://github.com/nerves-project/nerves_system_br/releases/tag/v1.35.3)
  * [Buildroot 2026.08.1](https://lore.kernel.org/buildroot/buildroot-2026.08.1-announce-1792682049@buildroot.org/T/)

## v0.3.0

This is a major Buildroot update with security and feature updates throughout.

It does not appear that custom systems require modification for this upgrade,
but your system might use something not tested by the officially supported ones.

* Package updates
  * [nerves_system_br 1.35.2](https://github.com/nerves-project/nerves_system_br/releases/tag/v1.35.2)
  * [Buildroot 2026.08](https://lore.kernel.org/buildroot/878q5hf0yd.fsf@dell.be.48ers.dk/T/)
  * [Erlang/OTP 29.1.2](https://erlang.org/download/OTP-29.1.2.README.md)

## v0.2.2

This is a security and bug fix release.

* Changes
  * Support rendering Cog directly to DRM for improved performance
  * Allow Nerves 2 prereleases to be used

* Package updates
  * [nerves_system_br 1.34.4](https://github.com/nerves-project/nerves_system_br/releases/tag/v1.34.4)

## v0.2.1

This is a security and bug fix release.

* Package updates
  * [nerves_system_br 1.34.1](https://github.com/nerves-project/nerves_system_br/releases/tag/v1.34.1)

## v0.2.0

This is a major update with security and feature updates throughout.

* Changes
  * Use Liberation fonts as defaults. This fixes many rendering issues.
  * Enable WOFF2 support. v2.0.5 was missing a needed option.

* Updated dependencies
  * [nerves_system_br v1.34.0 release notes](https://github.com/nerves-project/nerves_system_br/releases/tag/v1.34.0)
  * GCC 15.3.0
  * [Erlang/OTP 29.0.2](https://erlang.org/download/OTP-29.0.2.README.md)
  * linux 6.18.34
  * [Buildroot 2026.05](https://lore.kernel.org/buildroot/87fr2wpxhj.fsf@dell.be.48ers.dk/T/)

## v0.1.2

This is a security and bug fix release.

* Changes
  * Disable unused Weston shells
  * Enable mime_info to support web inspector
  * Enable brotli to support WOFF2 fonts

* Package updates
  * [nerves_system_br 1.33.9](https://github.com/nerves-project/nerves_system_br/releases/tag/v1.33.9)
    * [Erlang/OTP 28.5.0.1](https://erlang.org/download/OTP-28.5.0.1.README.md)

## v0.1.1

* Changes
  * Fix QEMU video resolution (still only works on Linux)

* Package updates
  * [nerves_system_br 1.33.8](https://github.com/nerves-project/nerves_system_br/releases/tag/v1.33.8)

## v0.1.0

Initial release
