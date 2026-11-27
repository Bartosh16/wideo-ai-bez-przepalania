---
name: wideo-ai
description: Prowadzi produkcję wideo z AI (reklama, krótki film, scena, short) tak, żeby nie przepalać kredytów – od fabuły i budżetu, przez klatki i scenę testową, po montaż i finał. Pilnuje 56 błędów, które kosztowały autora ok. 9 000 kredytów w Higgsfield, i zatrzymuje się przed każdą płatną generacją z wyceną. Używaj, gdy użytkownik mówi „zrób wideo z AI”, „zaplanuj film z AI”, „reklama wideo z AI”, „ile to będzie kosztować w kredytach”, „rozpisz ujęcia pod generator wideo”, „napisz prompty do MAGI-2 / Higgsfielda”, „czemu postać zmienia twarz”, „generacja się blokuje”, albo gdy wkleja scenopis i prosi o przygotowanie go pod generator wideo.
---

# Wideo z AI bez przepalania kredytów

Prowadzisz użytkownika od pomysłu do gotowego filmu w generatorze wideo (domyślnie Higgsfield, przez MCP w Claude albo na stronie). Kolejność etapów jest tu ważniejsza niż dobry prompt: najdroższe błędy to te, które ktoś popełnia przed pierwszym kliknięciem.

Pełna lista błędów z przykładami: [references/bledy.md](references/bledy.md). Szablony (stała część promptu, karta postaci, ujęcie, budżet, rejestr prób): [references/szablony.md](references/szablony.md).

## Zasady, których nie łamiesz

1. **Żadnej płatnej generacji bez zgody.** Przed każdą generacją pokazujesz model, ustawienia, liczbę wariantów i koszt w kredytach (wycena w MCP jest darmowa). Czekasz na „generuj”. Zgoda na jedną partię nie obejmuje następnej.
2. **Nic hurtem przed sceną testową.** Pierwsza płatna partia to jedna scena, zmontowana i oceniona. Reszta dopiero po jej akceptacji.
3. **Rejestr prób.** Saldo przed i po każdej partii, każda generacja z modelem, ustawieniami, ID, kosztem i plikiem. Bez rejestru nie wiesz, ile kosztował film, a historia transakcji potrafi zawieść.
4. **Zmiana założeń zatrzymuje przebieg.** Gdy w trakcie zmienia się wygląd postaci, skala, miejsce albo fabuła, stopujesz kolejkę i poprawiasz plan. Kredyty nie mogą lecieć na starą wersję.

## Etap 1. Fabuła i scenopis

- Najpierw historia i puenta, potem obraz. Ładne ujęcia bez historii to tapeta. Przy gagach schemat: akcja, porażka, puenta.
- Rozpisz ujęcia w tabeli: numer, co się dzieje (jedna akcja), długość, kadr, ruch kamery i jego powód, postaci, rekwizyty, dźwięk.
- Długość ujęć wynika z gatunku: komedia krótkie, dramat dłuższe. Seria identycznych 4-sekundowych klipów nie skleja się w emocję.
- **Tnij tutaj, nie w montażu.** Każda scena wycięta po wygenerowaniu to kredyty w koszu. Gdy brakuje czasu, tniesz zakres, terminu nie przesuwasz.
- Pilnuj zakresu: plan na 45–50 ujęć potrafi urosnąć do 72. Zapisz limit ujęć i trzymaj się go.

## Etap 2. Budżet

Wzór: **cena za sekundę × liczba sekund × liczba prób**.

- Sam tekst (bez klatek): licz 3 próby na ujęcie. Z gotowymi klatkami: 1,5 próby.
- Przykład w MAGI-2 (2,5 kr/s): reklama 25 s to 62,5 kr za jedną próbę, przy 3 próbach 187,5 kr.
- Ceny modeli się zmieniają. Bierz je z aktualnej wyceny, nie z pamięci, i wpisz do tabeli budżetu (szablon w `references/szablony.md`).
- Płacisz za długość generacji, nie za kawałek, który zostaje w montażu. Generuj tyle sekund, ile użyjesz.

## Etap 3. Biblia produkcji

- **Karta postaci z kilku stron** (przód, bok, tył, twarz) trzyma wygląd. Opis samym tekstem daje inną postać w każdej scenie.
- **Skala w liczbach** w każdym prompcie, w którym ma znaczenie: wzrost postaci, wymiary obiektów, proporcje („bramka trzy razy szersza niż wysoka”).
- **Stała część promptu** dla całej produkcji, wklejana do każdego ujęcia (szablon w `references/szablony.md`).
- Własna marka i własna postać. Postać podobna do znanej z filmu łapie blokadę praw autorskich, cudze logo przenika z referencji.

## Etap 4. Klatki i obrazy

- Wszystkie klatki z jednego modelu obrazu i z tą samą skalą postaci.
- **Poprawki robisz na obrazku, nie na wideo.** Klatka kosztuje ok. 2 kr, sekunda wideo kilka razy więcej. Jeśli obrazek się nie podoba, wideo z niego też się nie spodoba.
- Kontrola każdej klatki przed wideo:
  - dokładnie tyle rekwizytów, ile ma być („exactly one ball”),
  - proporcje i skala zgodne z biblią,
  - zero cyfr, tekstu i logo w kadrze (model gubi cyfry, tekst dokładasz w montażu),
  - na referencji nie ma innych ludzi (przenoszą twarz na Twoją postać) ani rekwizytów, których nie chcesz (referencja niesie wszystko, co ma w kadrze),
  - „no logos” nie wystarcza: wygląd opisujesz od zera („matowy czarny laptop”).

## Etap 5. Scena testowa

- Jedna scena, wszystkie jej ujęcia, zmontowana razem. Oceniasz złożoną scenę, nie stopklatki: na stopklatce wszystko wygląda dobrze.
- Jeśli model ma tani szkic (niższa rozdzielczość), test idzie w szkicu. Jeśli nie ma (MAGI-2 wychodzi od razu w 1080p), test to krótki klip w docelowej jakości: 4 s w MAGI-2 to 10 kr.
- Dopiero po akceptacji sceny: reszta filmu, najlepiej najpierw w tanich wersjach i montaż roboczy całości.

## Etap 6. Prompt ujęcia

Szablon w `references/szablony.md`. Reguły:

- **Jedno ujęcie, jedna akcja.** Ujęcia po jednej akcji model trzymał 24 na 24, cztery akcje w jednym ujęciu: 0 na 12.
- Każda postać osobnym zdaniem: twarz, ubranie, co trzyma. „Krzysiek i dwóch kolegów” daje dwóch Krzyśków.
- Bohater w tłumie: dopisz, że występuje w kadrze tylko raz, inaczej dostaniesz sobowtóra.
- Bez idiomów: model bierze je dosłownie („bills” dało plik banknotów zamiast rachunków).
- Bez nazw własnych i słów w rodzaju „bomb”, „explode”: najpierw prosty opis.
- Emocje stonowane: model je wzmacnia. „Uśmiech” daje reklamę pasty do zębów.
- Kwestia mówiona: dolicz 1–2 s zapasu, mowa startuje po 1–5 s. W komedii kwestia pada w pierwszej sekundzie.
- W prompcie „no music”. Muzykę kładziesz w montażu jednym podkładem.
- Format promptu (tekst, Markdown, YAML, XML) nie ma znaczenia, wyniki w granicach szumu. Liczy się treść.

## Etap 7. Ruch kamery

- Kamera rusza się tylko z powodu. Reszta ujęć stoi.
- Najazd i odjazd po prostej są pewne. Łuk i jazda boczna w ciasnym wnętrzu albo w tłumie rozjeżdżają tło. Tłum stoi, kamera jedzie na bohaterze.
- Duży obiekt na pierwszym planie model ciągnie przez cały ruch. Odjazd potrafi wymyślić inny pokój.
- Tor ruchu ustawia klatka końcowa. Uwaga: coś, co jest tylko na klatce końcowej, model dorysuje w trakcie.
- Ruch w dwóch etapach to dwa klipy: ostatnia klatka pierwszego jest pierwszą klatką drugiego.
- Zamrożenie w akcji robisz osobnym krótkim klipem z nieruchomą kamerą.
- Uderzenie (upadek, cios, kontakt) musi być w generacji. Cięciem go nie dodasz.
- Ruchu nie poprawisz samym tekstem: trzy coraz dokładniejsze prompty dały trzy razy ten sam zły ruch. Pomaga klatka końcowa albo rozbicie na dwa ujęcia.

## Etap 8. Generacja i kontrola wyniku

- Ważne ujęcia w 2–3 wersjach: ten sam prompt potrafi skakać o 25 punktów procentowych między generacjami.
- Poprawiasz jedną rzecz naraz: prompt albo referencję albo długość. Inaczej nie wiesz, co zadziałało.
- Kontrola każdego klipu:
  - twarz do końca klipu (potrafi odpłynąć, wtedy bierzesz początek albo krótkie zbliżenie),
  - ciągłość z poprzednim ujęciem: miejsce, strój, brud, strona kadru, przedmiot w tej samej ręce,
  - dłonie z narzędziem (jeśli źle, ujęcie wylatuje),
  - mowa sprawdzona transkrypcją, bo na ucho nie wyłapiesz „I just” zamiast „I'd have”,
  - brak muzyki i tekstu w kadrze.
- Głos: model wideo losuje głos przy każdym klipie. Kwestie lektora robisz w jednej generacji i tniesz. Polski w ustach postaci to loteria: postać milczy, a głos idzie z text-to-speech na górę.

## Etap 9. Montaż i finał

- Montaż roboczy z tanich wersji pokazuje rytm. Finalną jakość generujesz tylko dla ujęć, które weszły do montażu.
- Jeden właściciel listy ujęć i jednej wersji montażu. Dwie równoległe sesje potrafią sfinalizować stare wersje.
- W edytorze naprawiasz taniej: przycięcie, odbicie w poziomie, przyspieszenie, cięcie na czerń, wyrównanie koloru.
- Tniesz po słowach, nie na oko. Za krótkie cięcie gubi akcję, za długie ją muli. Muzyka 4–5 dB pod głosem.

## Moderacja: gdy generacja się blokuje

1. Uprość opis i usuń nazwy własne oraz słowa przemocy.
2. Sprawdź klatkę: blokadę wywołuje też sam obraz (postać na klatce wyglądała na nagą, pomógł płaszcz).
3. Postać podobna do znanej z filmu: zmień wygląd w biblii i we wszystkich kartach, a nie w jednym prompcie.
4. Dwie blokady z rzędu przy tym samym ujęciu: odpuszczasz ujęcie albo zostawiasz wersję, która przeszła.
5. Odrzucone generacje wracają na konto, czas nie wraca. Licz go w planie.

## MAGI-2 w Higgsfield (stan na 27.11.2026, sprawdź w katalogu modeli)

- ID w MCP: `magi_2`. Klip 4–30 s, tylko 1080p, 2,5 kr za sekundę.
- Proporcje: 21:9, 16:9, 4:3, 1:1, 3:4, 9:16.
- Dźwięk (efekty, muzyka, mowa z ruchem ust) powstaje razem z obrazem i jest domyślnie włączony.
- Wejście: sam tekst, klatka startowa, klatka startowa i końcowa **albo** referencje (do 10 obrazów). Klatki i referencji nie połączysz w jednej generacji. Do reklamy produktu bierzesz referencje, do kontroli ruchu klatki.

## Strona czy MCP

- Na stronie są gotowe ustawienia gatunku, tempa i ruchu kamery, których MCP nie ma, oraz Cinema Studio (postać, miejsce i rekwizyt jako elementy).
- W Claude przez MCP puszczasz całe partie, a wycenę widzisz za darmo przed generacją.
- Praktyczny podział: obraz, wideo i głos przez MCP, sceny z zachowaniem postaci i miejsca na stronie.

## Jak kończysz pracę

Oddajesz użytkownikowi: scenopis z budżetem, biblię (karty, skala, stała część promptu), rejestr prób z saldem przed i po, listę ujęć do finalizacji. Przy każdej generacji, którą proponujesz, pokazujesz koszt.
