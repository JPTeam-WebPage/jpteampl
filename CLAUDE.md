# CLAUDE.md — jpteam.pl

## Repo i deploy

- Repo: `github.com/JPTeam-WebPage/jpteampl`
- Branch `main` → produkcja (jpteam.pl) via Vercel auto-deploy
- Branch `draft` → Vercel preview (prototypy, nie idzie na prod)
- **Zawsze pracuj na `draft` jeśli nie powiedziano inaczej**

### Deploy preview (draft branch)

Po każdym `git push origin draft` — triggeruj deploy hook (URL trzymany poza repo w `JP Team Strona i Web/vercel-deploy-hook.txt`, nie wpisuj go do repo — wszystko z repo jest publiczne na jpteam.pl):
```bash
curl -X POST "$(cat "../vercel-deploy-hook.txt")"
```

Preview URL (gotowe ~1-2 min po curl):
```
https://jpteampl-git-draft-jpteam-webpages-projects.vercel.app
```

Plik draft-jpteam.html dostępny pod:
```
https://jpteampl-git-draft-jpteam-webpages-projects.vercel.app/draft-jpteam.html
```

## Struktura plików

```
index.html                  ← strona główna
poradniki.html              ← lista wszystkich poradników
poradniki/[slug]/index.html ← każdy poradnik to osobny folder z index.html
polityka-prywatnosci.html
favicon.ico
logo-navbar.png
*.webp / *.jpg              ← obrazy (cannes, nice, provence)
```

## Design system

- Brand color: `#FF622E` (--orange)
- Fonts: `Montserrat` (headings), `Inter` (body) — ładowane z Google Fonts
- Język: polski, forma grzecznościowa „Państwo" (nigdy ty/Ty)
- Mobile-first, responsive

## Workflow: testowanie i publikowanie

### Krok 1 — zmiany na draft

Zawsze edytuj na branchu `draft`. Nigdy bezpośrednio `main`.

### Krok 2 — deploy preview

Po każdej zmianie którą chcesz zobaczyć na mobile/preview:

```bash
git add [pliki]
git commit -m "opis"
git push origin draft
curl -X POST "$(cat "../vercel-deploy-hook.txt")"
```

Preview gotowy ~1-2 min pod:
```
https://jpteampl-git-draft-jpteam-webpages-projects.vercel.app
```

> **Uwaga:** Vercel nie deployuje `draft` automatycznie — zawsze wywołaj `curl` po pushu.

### Krok 3 — publikacja na produkcję

Gdy preview wygląda OK → merge do `main`:

```bash
git checkout main
git merge draft
git push origin main
git checkout draft
```

`main` → auto-deploy na jpteam.pl (bez curl, działa automatycznie).

## Nowy poradnik — kroki

1. Utwórz folder: `poradniki/[slug-po-polsku]/`
2. Skopiuj strukturę z istniejącego poradnika jako bazę HTML
3. Wypełnij treść zgodnie z content-agent skill (`99 Systems/Skills/content-agent/SKILL.md`)
4. Dodaj wpis do `poradniki.html` (lista artykułów)
5. Push + curl (patrz Workflow wyżej) → sprawdź preview
6. Gdy OK → merge do `main`

## Zmiana UI — kroki

1. Edytuj plik HTML na branchu `draft`
2. Push + curl → sprawdź preview
3. Gdy OK → merge do `main`

## Kontekst biznesowy

JP Team = polskojęzyczny buyer's agent, Lazurowe Wybrzeże (Cannes, Nicea, Antibes).
Segment: 300k–1M+ EUR. Pełny kontekst: `../../../99 Systems/Context/CONTEXT_01_firma_i_misja.md`
Skill content: `../../../99 Systems/Skills/content-agent/SKILL.md`
