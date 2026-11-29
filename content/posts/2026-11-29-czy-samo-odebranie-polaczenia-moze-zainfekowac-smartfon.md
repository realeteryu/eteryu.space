+++
title = "Czy samo odebranie połączenia może zainfekować smartfon?"
date = 2026-11-29
description = "Czy odebranie połączenia z nieznanego numeru może zainstalować wirusa, trojana lub podsłuch? Wyjaśniam, dlaczego w przypadku zwykłego połączenia GSM jest to technicznie niemożliwe."

[taxonomies]
tags = ["bezpieczeństwo", "smartfon", "cyberbezpieczeństwo", "prywatność"]

[extra]
toc = true
+++

Odebranie połączenia z nieznanego lub zastrzeżonego numeru budzi uzasadniony niepokój. Szczególnie gdy po drugiej stronie słychać tylko ciszę. Wiele osób zastanawia się wtedy, czy ktoś właśnie zainstalował na telefonie wirusa, trojana lub podsłuch.

Krótka odpowiedź brzmi: nie. W przypadku standardowego połączenia GSM w natywnej aplikacji Androida lub iOS jest to technicznie niemożliwe. Poniżej wyjaśniam dlaczego.

## Dźwięk to nie kod

Standardowe połączenie w sieci komórkowej przesyła strumień audio. To dźwięk, a nie aplikacja, plik wykonywalny czy fragment kodu, który mógłby zostać uruchomiony na urządzeniu.

Można to porównać do radia. Odbierasz dźwięk, ale samo radio nie instaluje programów. Sama cisza w słuchawce nie ma zdolności przeniknięcia do pamięci urządzenia i przekształcenia się w złośliwy program.

## Natywna aplikacja telefoniczna nie ma takich uprawnień

Nowoczesne systemy operacyjne izolują aplikacje i procesy. Android i iOS stosują mechanizmy piaskownicy (*sandbox*), które ograniczają, do czego dana aplikacja ma dostęp.

Domyślna aplikacja do obsługi połączeń nie ma uprawnień pozwalających na potajemne pobieranie, instalowanie czy uruchamianie czegokolwiek bez wiedzy i aktywnej zgody użytkownika. Samo odebranie połączenia nie uruchamia żadnego mechanizmu instalacji.

> „A normal phone call cannot hack your phone simply by being answered. A voice call on its own cannot install malware or take control of your device through audio alone."[^1]

## Czym była ta cisza?

Najprawdopodobniej trafiłeś na *robocalla* albo tzw. „głuche połączenie". To zautomatyzowany skrypt telemarketingowy lub oszukańczy, który masowo wybiera numery, by sprawdzić, czy pod danym numerem ktoś odbiera[^1].

Mechanizm bywa prozaiczny. Brytyjski regulator rynku telekomunikacyjnego Ofcom wskazuje, że ciche połączenia mogą być generowane przez systemy automatycznego wybierania (ACS) i dialery predykcyjne. Taki system wybiera wiele numerów jednocześnie, zakładając, że część osób nie odbierze. Gdy połączenia odbierze więcej osób, niż jest dostępnych konsultantów, system nie ma komu przekazać rozmowy. Odbiorca słyszy wówczas ciszę, a połączenie zostaje przerwane[^4].

Warto wiedzieć, że samo odebranie potwierdza, że numer jest aktywny i że ktoś go odbiera. To nie infekcja, ale realna konsekwencja. Taki numer może trafić na listę numerów, do których warto dzwonić ponownie, w tym do bardziej rozbudowanych oszustw telefonicznych, określanych jako *vishing*[^5]. Według raportu rocznego CERT Polska za 2025 rok oszustwa komputerowe, w tym telefoniczne, stanowiły 97% wszystkich zgłoszonych incydentów[^9].

## Kiedy jednak warto się martwić

Nie samo odebranie, ale to, co robisz po odebraniu, może być niebezpieczne. Prawdziwe ryzyko zaczyna się, gdy wykonasz jedną z tych czynności:

- klikniesz link przesłany w wiadomości SMS,
- zainstalujesz aplikację polecaną przez dzwoniącego,
- podasz kod weryfikacyjny lub dane logowania,
- oddzwonisz na numer premium albo niezweryfikowany numer.

To klasyczne mechanizmy socjotechniczne. CERT Polska opisuje schemat, w którym przestępca kontaktuje się telefonicznie, przedstawia pilną sytuację (np. próbę zaciągnięcia kredytu na dane ofiary) i nakłania do zainstalowania oprogramowania do zdalnego dostępu, takiego jak AnyDesk, a następnie do zalogowania się na konto bankowe[^6]. Odebranie połączenia jest tylko pierwszym krokiem. Reszta zależy od tego, czy dasz się nakłonić do dalszych działań.

## Kiedy połączenie może być niebezpieczne i dlaczego to inna kategoria

Uwaga w tym artykule dotyczy standardowego połączenia GSM w natywnej aplikacji Androida lub iOS. Warto jednak wyraźnie oddzielić ten przypadek od dwóch innych sytuacji, które bywają mylone z odebraniem zwykłego telefonu.

**Połączenia VoIP w komunikatorach.** W 2026 roku badacze z Calif opisali `WeWorm`, robaka, który rozprzestrzeniał się przez połączenia w WeChacie. Atak wykorzystywał lukę w stosie VoIP aplikacji i działał podczas dzwonienia, zanim ofiara odebrała połączenie. Ofiara nie musiała nawet dotknąć telefonu. Wymagał jednak, aby dzwoniący był na liście kontaktów ofiary. Tencent załatał lukę w sierpniu 2026 roku.[^2]

To nie jest ten sam przypadek co zwykłe połączenie GSM. WeChat ma własny stos sieciowy i własną powierzchnię ataku. Połączenie VoIP w komunikatorze to inna warstwa systemu niż natywna aplikacja telefoniczna odbierająca połączenie z sieci komórkowej.

**Funkcje asystentów.** Google potwierdził błąd w funkcji „Take a Message" na niektórych Pixelach 4 i 5, który powodował, że dzwoniący słyszeli dźwięki z otoczenia, mimo że telefon nie został odebrany. Google wyłączył funkcję z ostrożności.[^3] To był błąd prywatności, a nie infekcja malware. Pokazuje jednak, że granica między odebraniem a nieodebraniem nie zawsze jest tak ostra, jak mogłoby się wydawać.

> **Wniosek:** samo odebranie zwykłego połączenia GSM nie infekuje telefonu. Połączenia VoIP i funkcje asystentów to osobne warstwy systemu i osobne zagadnienia.

## Co robić po odebraniu podejrzanego połączenia

Jeśli odebrałeś połączenie, które wydało Ci się podejrzane:

- rozłącz się. Nie kontynuuj rozmowy, jeśli nie masz pewności, kto dzwoni.
- nie oddzwaniaj na niezweryfikowany numer. Przestępcy potrafią sfałszować numer, który wyświetla się na ekranie (*spoofing*). Aby zweryfikować rozmówcę, rozłącz się i zadzwoń na numer znaleziony na oficjalnej stronie instytucji[^7].
- nie udostępniaj haseł, kodów ani danych logowania.
- nie instaluj oprogramowania polecanego przez dzwoniącego. Pracownicy banków nigdy nie proszą o zdalny dostęp do komputera czy telefonu[^6].
- zablokuj numer, jeśli to możliwe.

Nie ma potrzeby resetowania telefonu tylko dlatego, że odebrało się podejrzane połączenie. Jeśli telefon działa poprawnie, nie ma powodów do obaw.[^1]

Jeśli otrzymasz podejrzaną wiadomość SMS, możesz przekazać ją do CERT Polska na bezpłatny numer **8080**. Numer działa 24/7, a zgłoszenia trafiają do analityków, którzy wykorzystują je do tworzenia nowych wzorców złośliwych wiadomości[^8].

## Uwaga dla dociekliwych: warstwa baseband

Powyższe wyjaśnienie dotyczy warstwy aplikacji, czyli tej, z którą użytkownik ma bezpośredni kontakt. Na znacznie niższym poziomie, w tzw. warstwie baseband (odpowiedzialnej za łączność radiową), mogą istnieć inne, ściśle określone wektory ataku. Badacze z Google Project Zero opisali podatności w modemach Exynos, które pozwalały na zdalne wykonanie kodu z internetu do basebandu bez interakcji użytkownika. Wystarczał do tego numer telefonu ofiary[^10]. To poważne problemy, ale wymagają zaawansowanej wiedzy i specyficznych warunków. Nie są tym samym co „infekcja przez zwykłe odebranie połączenia". Warto o tym wiedzieć, ale nie zmienia to praktycznego wniosku: standardowe odebranie połączenia GSM nie instaluje malware.

## Podsumowanie

Samo odebranie zwykłego połączenia GSM nie może zainfekować smartfona. Dźwięk to nie kod, a natywna aplikacja telefoniczna nie ma uprawnień do instalowania czegokolwiek. Cisza w słuchawce to najczęściej głuche połączenie, robocall albo opóźnienie automatu, a nie atak.

Ryzyko zaczyna się dopiero wtedy, gdy wykonasz akcję. Klikniesz link, zainstalujesz aplikację, podasz kod albo oddzwonisz na podejrzany numer. Warto o tym pamiętać, nie klikać w linki z nieznanych numerów i przekazywać podejrzane SMS-y na numer 8080.

## Przypisy

[^1]: Sync.me. (2026, July 30). *Can a Scam Call Hack Your Phone? Myths and Facts Explained*. [Link](https://sync.me/blog/can-a-scam-call-hack-your-phone-myths-and-facts-explained/)

[^2]: Calif. (2026, September 8). *WeWorm*. [Link](https://calif.io/research/weworm)

[^3]: Weatherbed, J. (2026, January 29). *Google disables Take a Message on older Pixel phones amid audio leak bug*. The Verge. [Link](https://www.theverge.com/news/869965-google-pixel-4-5-take-a-message-disabled-audio-leak)

[^4]: Ofcom. (2026, January 22). *Refresher messaging on Silent and Abandoned Calls*. [Link](https://www.ofcom.org.uk/phones-and-broadband/unwanted-calls-and-messages/refresher-messaging-on-silent-and-abandoned-calls)

[^5]: Gravis IT. (2026, August 18). *Deepfake w telefonie od szefa: jak AI zmieniło phishing i quishing w 2026 roku*. [Link](https://gravis.pl/blog/ai-phishing-deepfake-quishing-2026)

[^6]: CERT Polska. (2023, February). *Ataki socjotechniczne*. [Link](https://cert.pl/posts/2023/02/scam-anydesk/)

[^7]: Urząd Komunikacji Elektronicznej. (2024, July 23). *Rekomendacje dotyczące informacji o CLI spoofing*. [Link](https://bip.uke.gov.pl/bezpieczenstwo/rekomendacje-dotyczace-informacji-o-cli-spoofing,23,2.html)

[^8]: CANARD GITD. (2026, October 20). *UWAGA!!! Próby wyłudzenia SMS - Naruszenia na Autostradzie A2*. [Link](https://www.canard.gitd.gov.pl/cms/web/guest/o-nas/aktualnosci/-/asset_publisher/bhfq/content/wyludzenie_naruszenia_na_a2)

[^9]: CERT Polska. (2026, April 8). *Raport roczny z działalności CERT Polska w 2025 roku*. [Link](https://cert.pl/uploads/docs/Raport_CP_2025.pdf)

[^10]: SecurityWeek. (n.d.). *Project Zero: Samsung Mobile Chipsets Vulnerable to Baseband Code Execution Exploits*. [Link](https://www.securityweek.com/project-zero-samsung-mobile-chipsets-vulnerable-to-baseband-code-execution-exploits/)
