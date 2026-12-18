# Guia de contribució

Gràcies per voler ajudar a Onbas!  Aquesta guia s'aplica a tots els repositoris de l'organització, tret que un repositori en tingui una de pròpia.

## Abans de començar

- Llegeix el [Codi de Conducta](CODE_OF_CONDUCT.md).
- Mira si ja hi ha una *issue* oberta sobre el que vols fer. Si no n'hi ha, obre'n una abans de fer canvis grans, així en podem parlar primer.
- Les *issues* amb l'etiqueta `good first issue` són un bon punt de partida.

## Com contribuir

1. Fes un *fork* del repositori i crea una branca des de `main`:
   ```bash
   git checkout -b feat/nom-curt-del-canvi
   ```
2. Fes els canvis i comprova que el projecte compila i que els tests passen (consulta el `README.md` de cada repositori).
3. Fes *commits* seguint [Conventional Commits](https://www.conventionalcommits.org/ca/v1.0.0/):
   - `feat: afegeix les sortides de Rodalies`
   - `fix: corregeix l'hora de les sortides de FGC`
   - `docs: actualitza el README`
4. Obre una *Pull Request* cap a `main` i omple la plantilla.

## Normes

- Tot canvi entra per *Pull Request*; no es fa *push* directe a `main`.
- Una PR, un canvi: millor diverses PR petites que una de gegant.
- No pugis mai claus, tokens ni fitxers `.env`. Fes servir `.env.example`.
- Si afegeixes una font de dades nova, indica'n la llicència a la PR.

## Llicència

En contribuir, acceptes que el teu codi es publiqui sota la llicència del repositori on contribueixes (vegeu el fitxer `LICENSE` de cada repositori).
