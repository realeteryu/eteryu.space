+++
title = "Ewolucja zaufania. Aurora Store i mit prywatnego sklepu"
date = 2026-12-17
description = "Dlaczego Aurora Store nie jest prywatniejszym Play Store. Analiza modelu zaufania, weryfikacji podpisów i stanowiska GrapheneOS."
[extra]
toc = true
+++

Aurora Store bywa polecana jako lżejsza i „prywatniejsza” alternatywa dla Play Store. Brzmi sensownie, dopóki nie spojrzy się na to, jak faktycznie działa i co oznacza w praktyce dla modelu zaufania.

Ten tekst nie jest o tym, że Aurora jest zła. Jest o tym, że jako codzienny sklep rozwiązuje inny problem, niż sugeruje jej reputacja. A w przypadku GrapheneOS jej rola jest jeszcze węższa, niż się powszechnie uważa.

## Mit „prywatnego sklepu”

Aurora Store to otwartoźródłowy klient (frontend) katalogu Google Play. Nie jest niezależnym repozytorium; pobiera pliki APK, czyli instalacyjne pliki aplikacji na Androida, z serwerów Play Store. To pierwszy fakt, który zmienia perspektywę: instalacja przez Aurorę nie oznacza instalacji „poza Google”. Oznacza instalację tego samego pakietu, tylko innym klientem.

Drugi fakt to sposób, w jaki Aurora uzyskuje dostęp do katalogu. Domyślnie korzysta ze **współdzielonych kont Google** pobieranych z serwera projektu. To nie jest korzystanie „bez konta”: to korzystanie z konta współdzielonego z innymi użytkownikami, z ich sesją i ich ryzykiem.

## Jak działa Aurora Store

Kluczowe cechy techniczne, opisane przez GrapheneOS[^1]:

- **Współdzielone konta.** Aurora domyślnie korzysta ze współdzielonych kont Google, pobieranych z serwera projektu.
- **Brak weryfikacji podpisów i podpisanych metadanych.** Aurora nie sprawdza, czy pobrany APK pochodzi z Play Store przy użyciu podpisanych metadanych, tak jak robi to oficjalny klient.
- **Domyślne pobieranie niewłaściwych wariantów.** Play Store przygotowuje osobne warianty APK dla różnych modeli urządzeń; w trybie domyślnym Aurora nie przekazuje modelu urządzenia.
- **Brak Play Protect.** To wbudowany skaner Google dostępny wyłącznie w oficjalnym kliencie Play Store.
- **Działa bez Google Play Services.** Nie wymaga GMS ani MicroG do podstawowego działania.

## Ryzyka techniczne: podpisy, warianty, współdzielone konta

Poniższe ryzyka wynikają z oficjalnych wypowiedzi GrapheneOS[^1].

**Brak weryfikacji pochodzenia APK.** Aurora polega wyłącznie na bezpieczeństwie połączenia HTTPS do Play Store. Ufa każdemu CA z WebPKI (czyli urzędom certyfikacji i systemowi zaufania certyfikatów HTTPS) i nie wymusza Certificate Transparency (czyli publicznych rejestrów certyfikatów utrudniających podmianę połączenia), tak jak robi to przeglądarka. GrapheneOS ujmuje to wprost: *„entirely depends on the security of the HTTPS connections it makes to the Play Store”* oraz *„trusts every WebPKI CA rather than reducing the trusted CA set and doesn't enforce Certificate Transparency”*. Oznacza to, że kompromitacja dowolnego CA lub atak MITM, czyli przechwycenie i podmiana ruchu między urządzeniem a serwerem, może skutkować podmianą pliku bez wykrycia.

**Niewłaściwe warianty.** Domyślny tryb pobierania nie przekazuje modelu urządzenia, więc Aurora może pobrać APK przeznaczony dla innego wariantu sprzętowego. GrapheneOS podaje to jako realny problem, a nie teoretyczny.

**Współdzielone konta.** Domyślne korzystanie ze współdzielonych kont Google jest niezgodne z ToS Play Store. Google może wykrywać i blokować takie konta. Współdzielone konta nie ukrywają niczego przed Google: żądania nadal pochodzą z Twojego adresu IP i niosą metadane.

**Brak przewagi w zakresie zawartości pakietów.** Aplikacje pobrane przez Aurorę to te same APK, które pochodzą z Play Store. Wiele z nich zawiera Google Play SDK, biblioteki reklamowe i analityczne. Aurora nie usuwa tych bibliotek, więc nie odcina aplikacji od infrastruktury Google. Aurora może ograniczać ekspozycję na sam klient Play Store, ale nie zmienia zawartości pakietu.

## Stanowisko GrapheneOS

Zespół GrapheneOS konsekwentnie nie rekomenduje Aurora Store. Główne cytaty:

> *„It doesn't verify the APK downloads, fetches wrong variants by default and the account sharing it does by default is a potential security risk in addition to clearly violating Play Store terms of use.”*[^1]

> *„Aurora Store does not verify Play Store package signatures and F-Droid has massive security and trust issues. We recommend using our App Store, the Accrescent app store and obtaining apps directly from developers which the App Verifier app can help to secure. Sandboxed Play Store is the best way to use the Play Store.”*[^2]

> *„Using Aurora Store doesn't require a specific operating system, and it should be noted that it's an insecure frontend to the Play Store not verifying package signatures.”*[^3]

Rekomendowana ścieżka GrapheneOS:

1. **Własny App Store GrapheneOS** i **Accrescent** dla wolnego oprogramowania (FOSS).
2. **Obtainium + Verified Apps / AppVerifier** dla wydań bezpośrednio od deweloperów.
3. **Sandboxowany Play Store** dla aplikacji z Play: działa w standardowym sandboxie, czyli piaskownicy systemu, w której aplikacja nie widzi danych innych aplikacji, bez przywilejów systemowych, z możliwością odebrania uprawnień i użycia konta wydmuszki.

## Modele zaufania

**F-Droid.** Buduje aplikacje na własnych serwerach i podpisuje je własnym, centralnym kluczem. GrapheneOS krytykuje to jako centralizację ryzyka: kompromitacja infrastruktury F-Droid kompromituje wszystkie aktualizacje. Szerzej opisałem to w tekście *[Ewolucja zaufania. Dlaczego czas F-Droida mija](https://eteryu.space/posts/ewolucja-zaufania-koniec-f-droida/)*.

**Aurora Store.** Zaufanie rozmyte: nie weryfikuje podpisów, polega na HTTPS do Play Store, domyślnie używa współdzielonych kont. Brak kryptograficznej gwarancji pochodzenia pliku. To nie jest „zaufanie do dewelopera” ani „zaufanie do centralnego repozytorium”, tylko zaufanie do łańcucha HTTPS i do tego, że Play Store po drodze nie zostanie podmieniony.

**Obtainium + Verified Apps / AppVerifier.** Obtainium śledzi źródła (GitHub, GitLab itp.) i pobiera wydania bezpośrednio od dewelopera. Sam nie weryfikuje bezpieczeństwa; jest kanałem, który instalowałby wszystko z dowolnego miejsca. Dopiero Verified Apps (lub AppVerifier) porównuje podpis APK z bazą zaufanych certyfikatów. Obtainium wyświetla certyfikat podpisu pobranych aplikacji; do porównania z bazą zaufanych odcisków służy Verified Apps[^5].

**Sandboxowany Play Store.** Google weryfikuje podpisy i integralność pakietów (Play App Signing, *signed metadata*). W GrapheneOS działa w sandboxie bez przywilejów, z możliwością odebrania uprawnień i użycia konta wydmuszki.

## Dane Exodus Privacy i status projektu

Najnowszy dostępny raport Exodus Privacy dla `com.aurora.store` dotyczy wersji **4.8.4** i został utworzony **31 lipca 2026**. Raport dla wersji 4.8.6 (grudzień 2026) nie jest jeszcze dostępny.

Raport dla 4.8.4: **0 trackerów**, **21 uprawnień**, w tym `MANAGE_EXTERNAL_STORAGE`, `QUERY_ALL_PACKAGES`, `REQUEST_INSTALL_PACKAGES`, `REQUEST_DELETE_PACKAGES`, `RECEIVE_BOOT_COMPLETED`, `UPDATE_PACKAGES_WITHOUT_USER_ACTION`, `USE_CREDENTIALS`, `USE_BIOMETRIC`, `USE_FINGERPRINT`, `WAKE_LOCK`[^4]. Brak znanych sygnatur trackerów nie oznacza braku ryzyka; to jedynie wynik analizy statycznej znanych baz.

W wersji 4.8.6 (grudzień 2026) usunięto żądanie dostępu do wszystkich plików, czyli uprawnienie `MANAGE_EXTERNAL_STORAGE`, oraz dodano cichą instalację przez zewnętrzne narzędzie (Dhizuku) i poprawki po zmianach w Play[^6]. Projekt jest aktywnie rozwijany, a raport Exodus nie wykazuje znanych trackerów.

## Wnioski

- Aurora Store **nie jest „prywatniejszym Play Store”**; to alternatywny klient do tego samego katalogu, z innym (słabszym) modelem weryfikacji pochodzenia plików.
- Główne ryzyka techniczne: **brak weryfikacji podpisów, domyślne złe warianty, współdzielone konta niezgodne z ToS i podatne na blokady, poleganie na HTTPS bez Certificate Transparency**.
- GrapheneOS **oficjalnie nie rekomenduje Aurory** i wskazuje sandboxowany Play Store jako bezpieczniejszą ścieżkę dla aplikacji z Play, a Obtainium + Verified Apps dla wydań od deweloperów.
- W moim obecnym setupie (sandboxowany Play Store z kontem wydmuszką, Obtainium, Verified Apps) Aurora Store **nie wnosi nowej funkcji ani warstwy zaufania**, której nie mam już zapewnionej.

## Przypisy

[^1]: GrapheneOS. (2024, June 23). *Post on GrapheneOS Mastodon: Aurora Store does not verify APK downloads, wrong variants, shared accounts*. [Link](https://grapheneos.social/@GrapheneOS/112668316391583336)

[^2]: GrapheneOS. (2024, October 23). *Post on GrapheneOS Mastodon: Aurora Store does not verify Play Store package signatures*. [Link](https://grapheneos.social/@GrapheneOS/113358767116201528)

[^3]: GrapheneOS. (2024, October 23). *Post on GrapheneOS Mastodon: insecure frontend to the Play Store not verifying package signatures*. [Link](https://grapheneos.social/@GrapheneOS/113357097868175959)

[^4]: Exodus Privacy. (2026, July 31). *Report for com.aurora.store 4.8.4*. [Link](https://reports.exodus-privacy.eu.org/en/reports/764457/)

[^5]: Privacy Guides. (2026). *Verified Apps – app signing certificate hash viewer and verifier*. [Link](https://github.com/privacyguides/verified-apps-android)

[^6]: AuroraOSS. (2026, December 16). *AuroraStore 4.8.6 release tag*. [Link](https://gitlab.com/AuroraOSS/AuroraStore/-/tags/4.8.6)
