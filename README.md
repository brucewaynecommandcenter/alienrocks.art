# Alien Rocks, design preview

A sample website for alienrocks.art: 3D collection, product pages and QR certificates of authenticity.
This is a preview. Nothing can be bought and all certificates are samples.

- `index.html` homepage with the opening animation and the scroll journey
- `piece/` one page per product
- `certificates/` how certificates work, with number lookup
- `verify/` the authenticity page every QR code opens (`?n=number&s=signature`)

Certificates are signed with ECDSA P-256 and checked in the visitor's browser. The private key is not in this repository.

Product photographs, texts, logo and prices belong to Alien Rocks (Top Meteorites s.r.o.). Earth and Moon maps are based on NASA imagery. Typeface: Archivo (SIL Open Font License). 3D: three.js (MIT).
