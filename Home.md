Welcome to the whatsapp-for-linux wiki!

[WhatsApp for Linux](https://github.com/eneshecan/whatsapp-for-linux) is an unofficial WhatsApp desktop application written in C++ with the help of gtkmm and WebKitGtk libraries. It has the abilities that WhatsApp Web client can do except for audio and image capture, and some regular desktop application features such as system tray icon.

# Summary
- [Configuration](#Configuration)
- [FAQ](#FAQ)
- [Contributing](#Contributing)

# Configuration
Default config file can be located at `$HOME/.config/whatsapp-for-linux/settings.conf`. It is used to remember application preferences and advised not to modify manually unless you are certain.

# FAQ
## Why does the linked device show up as Safari (Mac OS) on my phone?
Because WebKit is developed by Apple and it's used as a backend for Safari. We are yet unable to trick WhatsApp server by setting a different user agent.

## Why does the application fails to start by giving some unsupported locale error?
This is most probably due to a configuration error on your system which can be resolved by regenerating your locales. See the related [issue](https://github.com/eneshecan/whatsapp-for-linux/issues/154).

## Why does the tray icon not show up or just show three dots?
There are some inconsistencies across DEs about this since it is a pretty old standard and the communities are trying to get rid of it slowly. See the related [issue](https://github.com/eneshecan/whatsapp-for-linux/issues/98).

## Why does the application freeze, stutter, or not respond?
This is probably an upstream issue on WebKit or WhatsApp web since the latter doesn't support the former very well. We are not planning to switch to a different web engine anytime soon. It's advised to set the Hardware Acceleration policy to `Never` if you experience those issues. See the related [issue](https://github.com/eneshecan/whatsapp-for-linux/issues/181).

# Contributing
We are really happy you're reading this, because we need volunteers to help this project.

## Code

You can contribute by opening issues, and resolving any issue, especially [good first issues](https://github.com/eneshecan/whatsapp-for-linux/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22),
improving documentation etc.

### Submitting changes

Please send a [GitHub Pull Request to WhatsApp for Linux](https://github.com/eneshecan/whatsapp-for-linux/pull/new/master) with a clear list of what you've done.
Read more about [Pull Requests](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request).

## Donations
Donations are accepted through [opencollective](https://opencollective.com/whatsapp-for-linux), [github sponsors](https://github.com/sponsors/eneshecan),
[ko_fi](https://ko-fi.com/xeco19) and [paypal](https://www.paypal.com/paypalme/xeco19).
Money collected via Open Collective is distributed to code contributors.