# Wideo z AI bez przepalania kredytów

Skill do Claude Code z filmu na kanale „Daniel Bartosiewicz – Content i Automatyzacja”. Przepaliłem ok. 9 000 kredytów w Higgsfield na filmy konkursowe i spisałem 56 błędów, które to zrobiły. Ten skill prowadzi Claude'a przez produkcję wideo z AI w kolejności, w której te błędy się nie zdarzają: fabuła, budżet, biblia postaci, klatki, scena testowa, generacja, montaż, finał.

## Co robi

- Rozpisuje scenopis ujęć z jedną akcją na ujęcie i długościami pod gatunek.
- Liczy budżet wzorem: cena za sekundę × sekundy × liczba prób.
- Pilnuje karty postaci, skali i stałej części promptu.
- Zatrzymuje się przed każdą płatną generacją z wyceną i czeka na Twoje „generuj”.
- Każe najpierw zrobić jedną scenę testową, a dopiero potem resztę.
- Prowadzi rejestr prób z saldem przed i po.
- Ma checklistę kontroli klipu i ścieżkę na blokady moderacji.
- Zna parametry MAGI-2 w Higgsfield (4–30 s, 1080p, 2,5 kr/s, klatka startowa albo referencje).

Działa z Higgsfield przez MCP w Claude i na stronie. Zasady planu, promptu i montażu pasują też do innych generatorów wideo.

## Instalacja

```bash
git clone https://github.com/Bartosh16/wideo-ai-bez-przepalania.git
```

Skopiuj folder `wideo-ai` do `~/.claude/skills/` (Windows: `C:\Users\<Ty>\.claude\skills\`). W Claude Code wywołujesz go przez `/wideo-ai` albo zwyczajnie: „zaplanuj reklamę wideo z AI”, „ile to będzie kosztować w kredytach”, „rozpisz ujęcia pod MAGI-2”.

## Co jest w repo

| Plik | Co to jest |
|---|---|
| [`wideo-ai/SKILL.md`](wideo-ai/SKILL.md) | Etapy produkcji, zasady, reguły promptu, ruchu kamery, kontroli i montażu |
| [`wideo-ai/references/bledy.md`](wideo-ai/references/bledy.md) | 56 błędów z liczbami i przykładami |
| [`wideo-ai/references/szablony.md`](wideo-ai/references/szablony.md) | Stała część promptu, szablon ujęcia, karta postaci, tabela budżetu, rejestr prób, checklista klipu |

## Ważne

Liczby w liście błędów to wyniki moich testów na różnych modelach. Ceny i parametry modeli się zmieniają, więc skill każe brać je z aktualnej wyceny, a nie z pamięci. Stan MAGI-2: 27.11.2026.

## Licencja

MIT. Bierz, zmieniaj, wrzucaj do swoich projektów.
