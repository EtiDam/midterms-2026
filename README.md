# Midterms 2026 — carte des résultats

Module iframe (Blick) : carte en hexagones des États américains, résultats en direct du Sénat, de la Chambre et des gouverneurs.
Données : [civicAPI](https://civicapi.org) (attribution requise).

Paramètres : `lang=fr|de`, `race=senate|house|governor`, `layout=home`, `demo=1` (données fictives).

## Election au Conseil fédéral 2026 (`/bundesrat/`)

Version romande du module alémanique de Blick (succession Guy Parmelin). Lit en direct les mêmes données que lui
(`catnap.blick.tools/.../bundesratswahl-2026-domi/data/latest.json`), toutes les 30 s.
Paramètres : `theme=dark|light`, `demo=1` (chiffres fictifs), `tour=1..4`.
