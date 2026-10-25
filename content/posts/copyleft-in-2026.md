+++
date = '2026-10-25T13:51:42+13:00'
draft = false
title = 'Copyleft in 2026'
+++

Almost all the open source software I have written I have released under a [copyleft](https://en.wikipedia.org/wiki/Copyleft) license.
For apps, that has been the [GNU General Public License (GPL)](https://en.wikipedia.org/wiki/GNU_General_Public_License), and LGPL for libraries.
For the Dart packages I developed, I changed to using the [Mozilla Public License (MPL)](https://en.wikipedia.org/wiki/Mozilla_Public_License) since neither GPL nor LGPL let your code be compiled into other programs (modern languages increasingly compile everything together).

Copyleft made a lot of sense to me.
When open source was small and proprietary software was the majority we needed to grow the open source codebase.
Requiring developers who wanted to use open source to contribute back was essential both to bring people into the open source ecosystem and to avoid our hard work being exploited by companies.

There is another set of permissive open source licenses like the MIT license.
These licenses essentially allow you to do anything with the code, and as such were encouraged by the large corporations when they engaged with open source.
This always felt like a bit of an attack on copyleft - they wanted to pick the best parts and discard the rest.
Today permissive licenses have become the dominant form of license in open source.
When I talk to people new to the software industry they often default to using permissive licenses and entire ecosystems like Dart have converged on using the permissive license the project started with.

And now I find myself joining them.
While working on some Dart and Zig libraries I decided why not put them under MIT to match everything else?
It didn't feel to me that using copyleft was necessary.
The open source ecosystem is so big now my license choice is not going to affect engagement.
And if my code was used in a proprietary product, does that really matter?

With AI assisted development code is now so cheap that I have less invested in the work.
Projects that took months now take weeks to develop and any changes others make I could easily reimplement.
Being part of a massive pool of accessible source code that anyone can recombine to build new things feels like a good outcome for all.

Going forward, I think my license choice is "follow the ecosystem" which means permissive in most cases.
Are we losing something or does this mean that open source won?
