---
"@markuptips/eureka-css": patch
---

One restyle fewer when a long server-rendered listing starts (10 PERF-23). The rule that sizes the picture in a host
card before its element is defined (02 HTML-66i) matched any child, which made the browser restyle the whole instance
the moment `<eureka-browser>` itself was defined, cards or no cards. It now names the elements a card's picture can be,
and cards look the same. On a page of 5,000 files with the CPU slowed 4 times, the element's first render comes about
200 ms after the script has run instead of about 310 ms; the whole load to that render, about 2.2 s, is some 70 ms shorter.
