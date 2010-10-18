h2. Objective

p. On this page we intend to collect as much know-how and information about Digital Cinema content protection as possible. We aim at providing a transparent and accessible description how Digital Cinema content can be protected with open source tools.

h2. Basics -- What's missing?

p. a) The DCPs content (trackfiles) gets encrypted. Result: encrypted trackfiles and a key (or a number of keys). If you have the key you can decrypt the content.

p. b) You keep the key in a very safe place. Now you can distribute your encrypted DCP to pretty much anyone. No playback without the key. If you lose the key all distributed DCPs would become unusable. Unfortunate, but not disastrous. You can make a new encrypted DCP and a new key.

p. c) The key is crucial: You want noone to be able to ever read it in cleartext except some digital cinema servers. So when you want to give the key to someone you encrypt it with the public part of a digital cinema server's certificate. The private (secret) part of that certificate is stored in another, supposedly safe, place: secured storage on the cinema server board.

p. d) The encrypted content keys are packed up in a key delivery message (KDM) and you could actually put it on billboards without doing any harm. Only the targeted cinema server(s) can make use of it. This relation to specific cinema servers gives distributors the fine-grained playback control they need.

p. It's a neat system, in theory. You only need 2 safe places and a couple of guardians (for example a list of trusted devices and a mechanism to revoke trust). The communication channel between the 2 safe places can be quite insecure: DCPs on disks anyone can copy, KDMs via email anyone can read.

h2. Related SMPTE Standards -- What's missing?

* SMPTE 429-6-2006 D-Cinema Packaging – MXF Track File Essence Encryption
* SMPTE 430-1-2006 D-Cinema Operations – Key Delivery Message
** Amendment 1-2009 to SMPTE 430-1-2006
* SMPTE 430-2-2006 D-Cinema Operations – Digital Certificate
* SMPTE 430-3-2008 D-Cinema Operations – Generic Extra-Theater Message Format
* SMPTE 430-7-2008 D-Cinema Operations – Facility List Message
* SMPTE 430-9-2008 D-Cinema Operations – Key Delivery Bundle
