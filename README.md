# praktikum-slides

Interaktivni slajdovi za Praktikum, objavljeni na GitHub Pages:
**https://fipu-praktikum.github.io/praktikum-slides/**

Svaki tjedan je jedna samostalna HTML datoteka, bez vanjskih biblioteka i bez builda. Radi i bez interneta.

| Tjedan | Slajdovi |
| --- | --- |
| 8 | [Configuration management: Ansible](https://fipu-praktikum.github.io/praktikum-slides/week-08/) |
| 9 | [Kubernetes I: od Composea do clustera](https://fipu-praktikum.github.io/praktikum-slides/week-09/) |
| 10 | [Kubernetes II: Helm, Ingress, Argo CD](https://fipu-praktikum.github.io/praktikum-slides/week-10/) |

## Kretanje

`→` / `Space` naprijed, `←` natrag, `V` povijest izmjena. Na mobitelu swipe.
Svaki slajd ima svoj link: `week-08/#7` otvara 7. slajd.

## Lokalni pregled

```bash
python3 -m http.server 8765
```

pa otvori http://localhost:8765/week-08/

## Novi tjedan

1. Kopiraj `week-08/` u `week-XX/` i promijeni sadržaj.
2. Dodaj karticu u `index.html` i redak u tablicu iznad.
3. `git push`: Pages se osvježi za minutu-dvije.

## Povijest izmjena

Na vrh liste `VERZIJE` u `week-XX/index.html` dodaj novi unos:

```js
{v:'1.2', d:'2026-12-10', sto:['Što se promijenilo'], slides:[6]},
```

`slides` su brojevi slajdova koje je izmjena dirala (prazno = cijela prezentacija).

## Moodle

```html
<iframe src="https://fipu-praktikum.github.io/praktikum-slides/week-08/" width="100%" height="560" style="border:0" allowfullscreen></iframe>
```

Stranica je javna: tko ima link, vidi je.
