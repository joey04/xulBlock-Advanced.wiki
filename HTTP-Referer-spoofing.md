xulBlock Advanced (xBA) has the ability to filter every [HTTP Referer](https://en.wikipedia.org/wiki/HTTP_referer) and spoof those of 3rd-party requests via global or per-hostname rules.

For a good explanation of the privacy implications and nuance involved, read [this blog post](https://feeding.cloud.geek.nz/posts/tweaking-referrer-for-privacy-in-firefox/).

## Advice

Use your browser's default Referer settings and rely on xBA for all filtering. Browser policies are all-or-nothing, lacking the per-hostname flexibility of xBA.

## Why it was added

While there are existing browser extensions specifically for Referer filtering, xBA had become such an important part of my browser workflow that I wanted this new feature to cleanly integrate with it. Given that uMatrix already had a method, I decided my best option was to port it.

I'm glad I did. When a broken site needs troubleshooting, it helps to have all methods and data in one tool. Referer spoofing is unlikely to be the root cause, but it's been known to happen and thus needs to be accounted for.

## Spoofing rules

They have the same format as per-site switch rules, e.g. `no-large-fonts`.

Enable **global** 3rd-party Referer spoofing by clicking the check box on the Settings tab of the dashboard. This will add the global rule to the My rules tab of the dashboard:

`spoof-3p-referer-to: * true`

Then you can disable spoofing for specific recipient hostnames, such as:

`spoof-3p-referer-to: example.com false`

`spoof-3p-referer-to: virustotalcloud.appspot.com false`

For any hostname set to `false`, all 3rd-party traffic to it will receive the sending site's actual Referer.

## Logging

Referer filtering is a special operation that cannot be logged the same way as regular uBO request filtering. I wanted the ability to see every Referer, in part as a learning tool to become more familiar with how websites use them, so I opted to log them in the [Browser Console](https://developer.mozilla.org/en-US/docs/Tools/Browser_Console). This way they can be viewed in conjunction with the uBO logger to have a full picture of all request filtering activity.

Note that:
* Console Log message types must be enabled to see Referer activity.
* Referer activity is only logged to the Console whenever the uBO logger is opened. This keeps all xBA logging fully consistent and doesn't unnecessarily clutter the Console.
* The spoofed value is *not explicitly logged* because it *always* is the scheme + hostname of the request recipient, which is in the second URL logged for each Console entry. For example, a 3rd-party request to `http://some.site.com/big/image.jpg` will have a spoofed referer value of `http://some.site.com/`.

Tip: use the Console's text filter bar, e.g. 'spoof' or 'referer'.

## Advanced settings

By default, only spoofed Referers are logged to the Console, but there are two [Advanced settings](https://github.com/joey04/xulBlock-Advanced/wiki/Advanced-settings) to change this.

`logEveryHttpReferer` is default `false`, but when set to `true` xBA will log the Referers of every sent request. This can be useful for troubleshooting or as a learning aid. But it's usually unnecessary and will clutter the Console.

`logTruncatedRefererResource` is default `true`, which truncates logged destination URLs longer than 100 characters. This is the second URL for each logged Console entry, which is also the same URL in the uBO logger for each request; thus the full value is redundant in the Console.

Note, however, that the Referer URL value is *never* truncated in the Console. It's important to always log this full value.
