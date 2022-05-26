# 🐤 Canary

[![HACS Badge](https://img.shields.io/badge/HACS-Default-41BDF5.svg?style=for-the-badge)](https://github.com/hacs/integration)
[![License](https://img.shields.io/github/license/jcwillox/lovelace-canary?style=for-the-badge)](https://github.com/jcwillox/lovelace-canary/blob/main/LICENSE)
[![Latest Release](https://img.shields.io/github/v/release/jcwillox/lovelace-canary?style=for-the-badge)](https://github.com/jcwillox/lovelace-canary/releases)
[![GZIP Size](https://img.badgesize.io/https:/github.com/jcwillox/lovelace-canary/releases/latest/download/canary.js?style=for-the-badge&compression=gzip)](https://github.com/jcwillox/lovelace-canary/releases)

The idea behind Canary is to extend the functionality of Lovelace in a non-drastic way. This is done mainly, by adding extra configuration options (extensions) to pre-existing Lovelace elements.

This plugin could be thought of as almost a staging ground for features that if suitable could end up in core Lovelace, hence the name borrowed from Chrome Canary. It's unclear how well that statement will hold, it could also be called "Extensions".

## Usage

Much like [card-mod] Canary extends the default lovelace cards, so you don't need to actually define a `canary-card` for these options to work. The options are added to their respective cards as 'extensions'.


[card-mod]: https://github.com/thomasloven/lovelace-card-mod