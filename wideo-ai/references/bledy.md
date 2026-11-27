# 56 błędów, które kosztowały ok. 9 000 kredytów

Lista z dwóch filmów na konkurs w Higgsfield i kilkunastu wcześniejszych testów. Pierwsze podejście: 67 ujęć wygenerowanych naraz w niecałe półtorej godziny, 5 852 kredyty, werdykt „straszna kupa”. Drugie: scena testowa, szkice, montaż roboczy, finał tylko z ujęć w filmie. Razem ok. 8 875 kr, czyli ok. 380 $ po cenie planu Ultra.

Liczby to wyniki moich testów na różnych modelach. Traktuj je jako kierunek, nie jako stałą.

## Plan

1. **Wszystko naraz.** Plan etapami był rozpisany dzień wcześniej, a i tak poszło 67 ujęć od razu w 1080p. Najpierw jedna scena testowa i ocena, potem reszta.
2. **Ocena po stopklatkach.** Na stopklatce wszystko wygląda dobrze. Prawda wychodzi po sklejeniu sceny.
3. **Zmiana założeń w trakcie przebiegu.** Robot dostał nowy wygląd w połowie przebiegu, a kredyty leciały dalej. W jednym ujęciu ma wzrost dziecka, w następnym dorosłego.
4. **Seria krótkich klipów.** 67 klipów po 4 sekundy nie skleja się w film, który kogoś wzruszy. Dramat potrzebuje dłuższych ujęć, komedia krótkich.
5. **Ładne ujęcia bez historii.** To tapeta. Najpierw fabuła i puenta.
6. **Brak budżetu.** Cena za sekundę × sekundy × próby. Sam tekst: 3 próby, gotowe klatki: 1,5.
7. **Cięcie w montażu zamiast w scenopisie.** Całe sceny wyleciały po wygenerowaniu. Kredyty poszły, scen nie ma.
8. **Za duży zakres.** Plan 45–50 ujęć, wyszło 72.
9. **Przesuwanie terminu zamiast cięcia zakresu.** Zdążyliśmy tylko dlatego, że wycięliśmy całe sceny.
10. **Strona i MCP to nie to samo.** Na stronie są gotowe ustawienia gatunku, tempa i kamery. W MCP puszczasz partie i widzisz cenę za darmo.

## Obraz

11. **Poprawianie wideo zamiast obrazka.** Klatka 2 kr, sekunda wideo w finale 16 kr. Trzy poprawki klatki to mniej niż jedna sekunda wideo.
12. **Postać opisana samym tekstem.** Zmienia się co scenę. Karta postaci z kilku stron: 30 klatek, 30 spójnych.
13. **Klatki z dwóch modeli i bez ustalonej skali.** Tak powstał robot raz karzeł, raz olbrzym.
14. **Proporcje zostawione modelowi.** Bramkarz wyglądał jak 15-latek przy bramce na podwórku. Wpisz wymiary.
15. **Brak „exactly one”.** Dwie piłki na boisku.
16. **Bałagan na referencji.** Referencja niesie wszystko, co ma w kadrze: kubki, rekwizyty, kształty cudzych marek.
17. **Wiara w „no logos”.** Laptop i tak dostał jabłko na klapie. Opisz wygląd od zera.
18. **Cyfry w kadrze.** Model trzyma kolory i kompozycję, gubi cyfry. Auto z numerem 3: poprawnie 0 razy na 12.
19. **Napisy w prompcie.** Tekst i logo dokładasz w montażu.

## Wideo i prompt

20. **Szukanie tańszego szkicu tam, gdzie go nie ma.** Jeśli model wychodzi od razu w docelowej jakości, test to krótki klip, np. 4 s.
21. **Generowanie na zapas.** Klip miał 14 s, w filmie zostały 4, zapłacone za 14.
22. **Przejmowanie się formatem promptu.** Tekst, Markdown, YAML i XML: wyniki w granicach szumu.
23. **Kilka akcji w jednym ujęciu.** Jedna akcja: 24 na 24. Cztery akcje: 0 na 12.
24. **Pisanie wszystkiego od zera przy każdym ujęciu.** Stała część promptu wklejana wszędzie.
25. **Idiomy.** „Bills” w znaczeniu rachunki dało plik banknotów.
26. **Kilka postaci w jednym zdaniu.** „Krzysiek i dwóch kolegów” dało dwóch Krzyśków.
27. **Poprawianie ruchu samym tekstem.** Trzy prompty, ponad 140 kr, trzy razy ten sam zły ruch.
28. **Kwestia na styk.** Mowa startuje po 1–5 s. Dolicz zapas albo skróć kwestię.
29. **Muzyka z generatora.** Każda generacja ma inną, urwaną na cięciu. „No music” w prompcie, podkład w montażu.
30. **Człowiek na referencji.** Przenosi twarz na Twoją postać: piłkarz dostał twarz kibica.
31. **Branie pierwszej wersji.** Ten sam prompt skakał o 25 punktów procentowych między generacjami. Zrób 2–3 wersje.
32. **Zmiana wszystkiego naraz.** Poprawiasz jedną rzecz, inaczej nie wiesz, co zadziałało.

## Ruch i kamera

33. **Ruch dla ruchu.** Ruch w 20 ujęciach na 67, reszta stoi.
34. **Łuki i jazdy boczne w ciasnym wnętrzu.** Tło żyje własnym życiem, statyści się zmieniają.
35. **Duży obiekt na pierwszym planie.** Model ciągnie go przez cały ruch, odjazd wymyśla nowy pokój.
36. **Brak klatki końcowej.** Kamera odjechała poziomo zamiast łukiem. Z klatką końcową tor się zgadza.
37. **Dwa etapy ruchu w jednym klipie.** Dwa klipy ze wspólną klatką.
38. **Zamrożenie w środku akcji.** Wyszło dopiero jako osobny krótki klip z nieruchomą kamerą.
39. **Liczenie na to, że montaż doda uderzenie.** Rzut bez uderzenia o matę. Uderzenie musi być w generacji.

## Głos

40. **Wiara, że postać zachowa głos.** Model losuje głos przy każdym klipie, różnica do półtora półtonu.
41. **Brak kontroli słów.** „I just scored that” zamiast „I'd have scored that”. Sprawdzasz transkrypcją.
42. **Polski w ustach postaci.** Loteria, a droższy model nie mówi lepiej. Postać milczy, głos z text-to-speech.

## Postaci i ciągłość

43. **Bohater w tłumie bez zastrzeżenia.** Model wstawia sobowtóra.
44. **Branie klipu w całości.** Twarz potrafi odpłynąć pod koniec. Bierzesz początek albo krótkie zbliżenie.
45. **Nowe miejsce w każdym klipie.** Następny klip startuje z ostatniej klatki poprzedniego.
46. **Brak kontroli ciągłości.** Przy upadku czysty, przy wstawaniu w błocie. Pilnujesz sam.
47. **Mocne emocje w prompcie.** Model je wzmacnia. AI nie zagra sceny aktorskiej.
48. **Zbliżenia na dłonie z narzędziem.** Młotek w prawej ręce, dłoń lewa. Takie ujęcie wycinasz.

## Moderacja (koszt w czasie, nie w kredytach)

49. **Postać podobna do znanej z filmu.** Blokada praw autorskich w połowie przebiegu.
50. **Nazwy i mocne słowa w prompcie.** „Bomb”, „explode” blokują od razu. Najpierw prosty opis.
51. **Szukanie winy w samym prompcie.** Blokadę wywołuje też klatka.
52. **Upór.** Szkic przeszedł, finał dwa razy nie. W pewnym momencie odpuszczasz ujęcie.
53. **Patrzenie tylko na kredyty.** Odrzucone generacje wracają na konto, czas nie wraca.

## Montaż

54. **Finał przed montażem.** Finalne wersje tylko dla ujęć w montażu. 336 kr poszło na stare wersje, bo dwie sesje się rozjechały.
55. **Generowanie od nowa tego, co naprawisz w edytorze.** Przycięcie, odbicie, przyspieszenie, cięcie na czerń, kolor.
56. **Cięcie na oko.** Tniesz po słowach. Muzyka 4–5 dB pod głosem.
