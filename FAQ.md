## Why does the linked device show up as Safari (Mac OS) on my phone?
Because WebKit is developed by Apple and it's used as a backend for Safari. We are yet unable to trick WhatsApp server by setting a different user agent.

## Why does the application fails to start by giving some unsupported locale error?
This is most probably due to a configuration error on your system which can be resolved by regenerating your locales. See the related [issue](https://github.com/eneshecan/whatsapp-for-linux/issues/154).

## Why does the tray icon not show up or just show three dots?
There are some inconsistencies across DEs about this since it is a pretty old standard and the communities are trying to get rid of it slowly. See the related [issue](https://github.com/eneshecan/whatsapp-for-linux/issues/98).

## Why does the application freeze, stutter, or not respond?
This is probably an upstream issue on WebKit or WhatsApp web since the latter doesn't support the former very well. We are not planning to switch to a different web engine anytime soon. It's advised to set the Hardware Acceleration policy to `Never` if you experience those issues. See the related [issue](https://github.com/eneshecan/whatsapp-for-linux/issues/181).