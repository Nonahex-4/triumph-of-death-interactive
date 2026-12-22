# Triumf śmierci

Interaktywny, animowany obraz Pietera Bruegla starszego (ok. 1562, Prado, Madryt). Obraz oddycha, gnije z upływem czasu i komentuje to, na co patrzysz.

Całość to jeden plik HTML, bez bibliotek i bez instalacji.

https://nonahex-4.github.io/triumph-of-death-interactive/

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/9abe2f3d-d656-4ac7-a0aa-8dba23dbcb2e" />

## Uruchomienie

1. Otwórz `index.html` w przeglądarce.
2. Wybierz język: polski albo angielski.
3. Kliknij „Wchodzę”. Najlepiej z włączonym dźwiękiem.

Kopia obrazu jest wbudowana w plik, więc strona działa też prosto z dysku.

> **Uwaga:** strona zawiera migotanie, błyski i nagłe dźwięki.

## Co jest w środku

- 14 scen ze zbliżeniem, własnym dźwiękiem i komentarzem
- licznik odkrytych scen
- ogień z poświatą i odbiciem w wodzie, dym, mgła i burza nad morzem
- kursor jako płomień świecy, który oświetla fakturę farby
- rozkład obrazu, który osiąga maksimum po 6 minutach
- bicie serca, które z czasem przyspiesza
- zakłócenia obrazu, popiół, wrony i żar w oczodołach
- dźwięk generowany na żywo w przeglądarce
- automatyczne obniżanie rozdzielczości na słabszym sprzęcie
- łagodniejszy ruch przy systemowym ustawieniu „ogranicz ruch”

## Sterowanie

| Akcja | Efekt |
| --- | --- |
| Ruch myszy | rozglądanie się i odkrywanie scen |
| Kliknięcie | fala na obrazie |
| Przeciągnięcie palcem | przesuwanie obrazu na telefonie |
| Dotknięcie | otwarcie sceny na telefonie |
| `←` `→` | poprzednia / następna scena |
| `Esc` | zamknięcie kartki |
| `F` | pełny ekran |
| `M` | dźwięk włącz / wyłącz |
| `G` | przyspiesz gnicie o minutę |
| `R` | gnicie od początku |
| `D` | podgląd aktywnych stref |

Parametr `?t=300` w adresie zaczyna od 300. sekundy.

## Konfiguracja

Ustawienia są w obiekcie `CONFIG` na początku skryptu:

| Pole | Domyślnie | Znaczenie |
| --- | --- | --- |
| `IMAGE_SRC` | `triumf.jpg` | plik obrazu; gdy go brak, używana jest wbudowana kopia |
| `DECAY_SECONDS` | `360` | czas do pełnego rozkładu, w sekundach |
| `VOLUME` | `0.8` | głośność |
| `MAX_PIXELS` | `2.4e6` | limit rozdzielczości renderowania |

Teksty są w `TEXTS`, a aktywne miejsca w `HOTSPOTS`.

## Technologie

HTML, CSS, JavaScript, WebGL, Canvas 2D, Web Audio API.

## Źródło obrazu

Pieter Bruegel starszy, *Triumf śmierci*, ok. 1562, olej na desce, 117 × 162 cm, Museo del Prado. Domena publiczna.

## Licencja

Kod na licencji MIT, szczegóły w pliku [LICENSE](LICENSE). Obraz Bruegla należy do domeny publicznej. Fonty EB Garamond i Grenze Gotisch są na licencji SIL Open Font License 1.1.
