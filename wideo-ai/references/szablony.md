# Szablony

Prompty do generatora piszesz po angielsku, modele rozumieją go najlepiej. Opisy i decyzje dla użytkownika po polsku.

## Stała część promptu

Wklejasz na końcu każdego promptu wideo w produkcji. Dopisujesz tylko to, co dotyczy tej produkcji.

```
No readable text, no logos, no subtitles, no music.
Exactly one of each prop. Natural anatomy, every hand belongs to its owner.
Understated emotions. The main character appears in the frame only once.
```

## Prompt ujęcia

```
[Kto: postać z referencji / z pierwszej klatki, jedno zdanie na postać: twarz, ubranie, co trzyma]
[Gdzie: miejsce, pora dnia, światło]
[Jedna akcja: co się dzieje od początku do końca klipu, z czasem, jeśli są etapy w obrębie jednej akcji]
[Kamera: statyczna / powolny najazd / odjazd; powód ruchu]
[Skala: wymiary obiektów, wzrost postaci, jeśli ma znaczenie]
[Dźwięk: efekty, ton otoczenia; „no music”; kwestia w cudzysłowie, jeśli postać mówi]
[Stała część promptu]
```

Przykład (reklama produktu, referencje zamiast klatki):

```
Image 1 stands on a dark desk at night next to a glowing monitor. A hand enters the frame, cracks the can open, a small burst of mist. Slow push-in towards the logo. One continuous shot. Sound: can hiss, fizz, quiet keyboard clicks. No music, no speech, no text, no logos except the one on Image 1. Exactly one can.
```

## Karta postaci

```
Character sheet of [opis postaci: wiek, sylwetka, wzrost w cm, twarz, fryzura, ubranie, charakterystyczny detal].
Four views on a plain neutral background: front, left profile, back, close-up of the face.
Same lighting in every view, full body visible in the first three views, no text, no logos.
```

Kartę robisz raz, zatwierdzasz z użytkownikiem i używasz jako referencji do każdej klatki tej postaci.

## Tabela budżetu

| Ujęcie | Model | Sekundy | Cena za s | Próby | Koszt |
|---|---|---|---|---|---|
| 1 | | | | 3 (tekst) / 1,5 (klatki) | sekundy × cena × próby |
| Klatki | | – | cena za obraz | warianty | |
| Zapas | | | | | +20% |
| **Razem** | | | | | |

## Rejestr prób (LEDGER.md)

```
Saldo przed: [kr], [data, godzina]

| # | Ujęcie | Model | Ustawienia (s, proporcje, wejście) | ID generacji | Koszt | Plik | Ocena |
|---|---|---|---|---|---|---|---|

Saldo po: [kr]. Koszt partii: [przed − po].
```

## Kontrola klipu

- [ ] Twarz postaci zgodna z kartą do ostatniej klatki
- [ ] Jedna postać = jedna osoba (brak sobowtóra)
- [ ] Ciągłość z poprzednim ujęciem: miejsce, strój, rekwizyty, strona kadru
- [ ] Dłonie i narzędzia poprawne
- [ ] Liczba rekwizytów zgodna z promptem
- [ ] Brak tekstu, cyfr i logo poza zamierzonymi
- [ ] Mowa sprawdzona transkrypcją, brak muzyki
- [ ] Ruch kamery zgodny z planem
