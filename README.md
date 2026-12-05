<!-- header:start -->
<h1 align="center">OpenDocument</h1>

<p align="center">
  <a href="https://redzikowski.com/portfolio/openpdf"><img src="docs/readme/icon.png" alt="OpenDocument" width="128" height="128"></a>
</p>

<p align="center">
  <strong>Czytnik, który otwiera PDF, DjVu, EPUB, DOCX i kilka innych formatów jak książkę, i edytor PDF, którego zmiany otworzy potem Acrobat.</strong><br>
  <em>A reader that opens PDF, DjVu, EPUB, DOCX and several other formats like a book, and a PDF editor whose changes Acrobat can open later.</em>
</p>

<p align="center">
  <a href="https://redzikowski.com/portfolio/openpdf"><img alt="download" src="https://img.shields.io/github/v/release/BlackSingularities/OpenPDF?label=download&color=fe7d37&filter=v*"></a>
  <a href="https://buycoffee.to/adamredzikowski"><img alt="support buycoffee.to" src="https://img.shields.io/badge/support-buycoffee.to-ff5f5f"></a>
  <a href="https://paypal.me/AdamRedzikowski"><img alt="support PayPal" src="https://img.shields.io/badge/support-PayPal-0070ba"></a>
  <img alt="Windows 10+" src="https://img.shields.io/badge/Windows-10%2B-0078D4">
  <img alt="Android 10+" src="https://img.shields.io/badge/Android-10%2B-34A853">
  <img alt="iPhone & iPad" src="https://img.shields.io/badge/iPhone%20%26%20iPad-iOS%2016.4%2B-555555">
</p>

<p align="center">
  <img src="docs/readme/screenshot-1.webp" alt="Tryb książki: dwie strony obok siebie z cieniem grzbietu" width="260">
  <img src="docs/readme/screenshot-2.webp" alt="Panel ustawień: układ rozkładówki, papier i przycinanie marginesów" width="260">
  <img src="docs/readme/screenshot-3.webp" alt="Ciągłe przewijanie w pionie z numerem strony" width="260">
</p>
<!-- header:end -->

**Otwarty czytnik dokumentów i pełnoprawny edytor PDF dla Androida i iOS** – PDF, DjVu, EPUB, FB2, DOCX, ODT, RTF, Markdown, HTML i tekst; czytanie w trybie książki, adnotacje zapisywane w standardzie PDF, podpisy, formularze i pełna praca na stronach.

[![Build & Release](../../actions/workflows/android.yml/badge.svg)](../../actions/workflows/android.yml)

## Pobieranie

Najnowsze pliki są zawsze w **[Releases → Latest](../../releases/latest)**. Każdy wypchnięty tag `vX.Y.Z` buduje i publikuje nową wersję na obie platformy automatycznie, a aplikacja sama proponuje aktualizację.

**Android**
1. Pobierz `OpenDocument-x.y.z.apk` na telefon.
2. Otwórz plik i zezwól na instalację z tego źródła.
3. Wymagany Android 10 (API 29) lub nowszy.

**iPhone i iPad**
1. Pobierz `OpenDocument-x.y.z.ipa`.
2. Zainstaluj go przez [AltStore](https://altstore.io) albo [Sideloadly](https://sideloadly.io) – plik nie jest podpisany, narzędzie podpisuje go Twoim Apple ID (przy darmowym koncie podpis trzeba odświeżać co 7 dni).
3. Wymagany iOS / iPadOS 16.4 lub nowszy.

## Obsługiwane formaty

| Format | Jak jest otwierany |
|---|---|
| **PDF** | Bezpośrednio – pełna edycja, adnotacje, formularze, podpisy. |
| **DjVu** (`.djvu`, `.djv`) | Własny dekoder (JB2, IW44, paleta FGbz, wspólne słowniki kształtów, obrót stron) – strony składane w PDF z wygładzonym tekstem. Pliki wielostronicowe w postaci pakietu („bundled”). |
| **EPUB, FB2** | Książki składane w strony PDF: rozdziały, spis treści, obrazy, dzielenie wyrazów. |
| **DOCX, ODT, RTF** | Dokumenty tekstowe z nagłówkami, listami, tabelami i obrazami. |
| **Markdown, HTML, TXT, CSV** | Tekst z formatowaniem, tabele, kod pismem o stałej szerokości. |
| **Obrazy** | JPG, PNG, WebP, GIF, BMP – jako strony PDF. |

Oryginał pozostaje nietknięty; po zmianach dokument zapisuje się jako nowy PDF.

## Funkcje

### Tryb książki
| Funkcja | Opis |
|---|---|
| **Dwie strony obok siebie** | Automatycznie w poziomie i na rozłożonym ekranie folda (wykrywanie zawiasu), albo zawsze / nigdy. |
| **Okładka osobno** | `1 | 2-3 | 4-5…` jak w drukowanej książce albo `1-2 | 3-4…` – parzystość rozkładówek jednym dotknięciem. |
| **Jeden obraz** | Rozkładówka powiększa się i przesuwa jak jedna ilustracja; przy zbliżeniu widoczny fragment renderuje się ostro. |
| **Przewijanie** | Ciągłe w pionie (z szybkim suwakiem) albo przewracanie stron w poziomie, strefy dotyku i klawisze głośności. |
| **Od prawej do lewej** | Dla mangi i języków RTL. Cień grzbietu, papier zwykły / nocny / sepia. |

### Edycja
- Pióro, zakreślacz, gumka, tekst, notatki, prostokąty, elipsy, linie i strzałki.
- Zakreślanie, podkreślanie i przekreślanie tekstu (przytrzymaj słowo i przeciągnij).
- Podpisy odręczne (zapisywane do ponownego użycia) i obrazy – z przesuwaniem i zmianą rozmiaru.
- Wszystko zapisywane jako **standardowe adnotacje PDF z wyglądem** – widoczne i edytowalne w Acrobacie i przeglądarkach.
- Usuwanie istniejących adnotacji gumką lub z listy, tryb „tylko rysik”.

### Strony i dokument
- Obracanie, usuwanie, powielanie, zmiana kolejności, wstawianie pustych stron, innych PDF-ów i obrazów, wyodrębnianie do nowego pliku.
- **Podział dokumentu** na osobne pliki: według zakresów, co N stron (także każda strona osobno), według zakładek (rozdziałów), rozmiaru pliku albo tekstu rozpoczynającego część; na telefonie części trafiają do jednego archiwum ZIP.
- **Strony na pół** – skan rozkładówki zamienia się w dwie strony (cięcie pionowe lub poziome, także od prawej).
- **Przycinanie marginesów** – ręcznie albo z automatycznym wykrywaniem białych brzegów, dla bieżącej, wszystkich lub wybranych stron, z podglądem.
- Nowy dokument, PDF z obrazów, **scalanie** wielu plików – kolejno albo **na przemian** (strona po stronie, np. skan stron przednich i tylnych, z odwróceniem kolejności).
- Formularze: wypełnianie, **tworzenie pól** (tekstowe i pola wyboru), spłaszczanie formularza.
- **Eksport do Worda (.docx)** – tekst z akapitami i nagłówkami.
- Wszystkie narzędzia działają dla każdego obsługiwanego formatu (EPUB, DjVu, DOCX… są najpierw składane w PDF).
- Wyszukiwanie (bez względu na polskie znaki), spis treści, zakładki, kopiowanie tekstu.
- Hasło AES-256, właściwości dokumentu, kompresja obrazów, eksport stron do PNG/JPG, wyodrębnianie tekstu, druk, udostępnianie.
- Cofanie i ponawianie wszystkich zmian – także operacji na stronach.
- Interfejs po polsku i angielsku – automatycznie według języka systemu albo wybrany w ustawieniach.

## Architektura

```
shared/src/commonMain/   # wspólny kod: interfejs (Compose Multiplatform), PdfViewModel, PageImages, TextIndex,
                         # Geometry, ustawienia, biblioteka; interfejsy Platform i PdfEngine
shared/src/iosMain/      # iOS: silnik PDF na Apple PDFKit, rysowanie przez CoreGraphics, okna systemu
shared/src/androidMain/  # drobne funkcje zależne od Androida
app/                     # aplikacja Android: PdfOps (PdfBox), AnnotationWriter, RenderSession (PdfRenderer),
                         # dostęp do plików, wybór plików, druk, aktualizacje
iosApp/                  # powłoka aplikacji iOS (SwiftUI + XcodeGen)
```

- **Kotlin Multiplatform · Compose Multiplatform · Material 3**
- Android: **PdfBox-Android · systemowy PdfRenderer**. Ponieważ pdfium nie rysuje adnotacji, aplikacja tworzy kopię do wyświetlania z wtopionymi adnotacjami i wypieczonym obrotem stron – plik użytkownika zostaje nienaruszony.
- iOS: **Apple PDFKit** (odczyt, zmiany, adnotacje) i **CoreGraphics** (rysowanie stron).

## Budowanie lokalnie

Android – wymagany JDK 17 i Android SDK (API 36):

```bash
gradle :app:assembleDebug
```

iOS – wymagany macOS z Xcode i [XcodeGen](https://github.com/yonaskolb/XcodeGen):

```bash
gradle :shared:linkReleaseFrameworkIosArm64
cd iosApp && xcodegen generate && open OpenPDF.xcodeproj
```

Wydania podpisuje CI kluczem z sekretów repozytorium (`SIGNING_KEYSTORE_BASE64`, `SIGNING_STORE_PASSWORD`, `SIGNING_KEY_PASSWORD`, `SIGNING_KEY_ALIAS`).

## Licencja

MIT. Wersja na Androida wykorzystuje [PdfBox-Android](https://github.com/TomRoush/PdfBox-Android) (Apache 2.0).

---

**Projekt i wykonanie: [redzikowski.com](https://redzikowski.com)**

<a href="https://buycoffee.to/adamredzikowski" target="_blank"><img src="https://buycoffee.to/static/img/share/share-button-dark--pl.png" style="width: 351px; height: 92px" width="351" height="92" alt="Postaw kawę dla adamredzikowski na buycoffee.to"></a>
<a href="https://paypal.me/AdamRedzikowski" target="_blank"><img src="https://img.shields.io/badge/PayPal-Wesprzyj%20przez%20PayPal-0070ba?style=for-the-badge&logo=paypal&logoColor=white" height="46" alt="Wesprzyj przez PayPal"></a>

## Plakaty

<!-- posters:start -->
<p align="center">
  <img src="docs/posters/android.png" alt="OpenDocument – Android" width="400">
  <img src="docs/posters/windows.png" alt="OpenDocument – Windows" width="400">
</p>

<p align="center"><a href="https://redzikowski.com/portfolio/openpdf">redzikowski.com/portfolio/openpdf</a></p>
<!-- posters:end -->
