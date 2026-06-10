# FLERO — Rezerve & Periuțe la super preț

Landing page (un singur fișier) trimis prin SMS clienților care au cumpărat deja o periuță FLERO.
Stil identic cu pagina FLERO de pe eMAG (temă orange + buton oficial eMAG albastru cu badge roșu de coș).

## Structură
1. **Rezerve — acum în vânzare** (până acum nu existau în vânzare, au apărut acum):
   - Rezerve Professional Care (Medium) — **79,99 Lei** → https://cutme.ro/proffcare
   - Rezerve Sensitive (Soft) — **79,99 Lei** → https://cutme.ro/sensitive
2. **Periuțe — Revoluția Prețurilor pe eMAG** (badge campanie pe imagine + preț „WOW / Super ofertă"):
   - Periuță Graphite — **129,99 Lei** → https://cutme.ro/graph
   - Periuță Gold — **119,99 Lei** → https://cutme.ro/gold

Butoanele „Cumpără de la eMAG" sunt în stilul oficial eMAG actual (buton albastru-gradient
`#2d5acc→#0082e6`, badge roșu de coș `#ff1d25`, logo eMAG alb) și deschid linkurile cutme.ro în tab nou.

Badge-ul „Revoluția Prețurilor" de pe imaginile periuțelor folosește exact stilul eMAG
(roșu `#ef2100`), la fel ca pe listările din campanie.

## Tehnic
- `index.html` — fișier autonom (~1 MB). Imaginile produselor sunt HD (descărcate full-res de pe eMAG)
  și embedded base64, deci pagina se deschide/hostă direct, fără dependențe.

## SMS asociat
> Salut! Referitor la periuța ta preferată de la FLERO... - [link]
