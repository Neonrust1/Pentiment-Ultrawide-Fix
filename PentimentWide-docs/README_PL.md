# Pentiment Wide 0.4.2-test

Wersja testowa 0.4.2 dla Steam. Nie sprawdzono całej gry, granic wszystkich ilustracji, dziennika ani zgodności wszystkich dialogów. Używaj na wolnym slocie. Zgłaszaj problemy z nazwą lokacji, rozdzielczością, językiem i krokami odtworzenia.

Na farmie Gertnerów podczas zwykłego chodzenia kamera może zatrzymać się wcześniej przy obu brzegach, zachowując szeroki widok. Główne menu i rozmowy z wystarczającym tłem mogą działać w 43:18. Gdy brakuje ilustracji, mod zawęża obraz do bezpieczniejszej szerokości lub wraca do 16:9. Inne lokacje nadal używają kontroli marginesu i mogą wracać do 16:9 przy brzegu.

1. Zamknij grę. Zachowaj kopie folderów Saved Games/Pentiment i AppData/LocalLow/Obsidian Entertainment/Pentiment oraz ustawień gry w HKCU. Użyj wolnego slotu. Cel to Windows x64, Steam 1205520, build 25003986.
2. Przy Pentiment.exe sprawdź version.dll, winhttp.dll, dinput8.dll, dxgi.dll, pliki ASI i foldery scripts, plugins, BepInEx. W razie obecności loadera lub innej poprawki kadru przerwij instalację. Nie nadpisuj żadnego pliku.
3. Osobno pobierz [Ultimate ASI Loader v10.1.4](https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases/tag/v10.1.4), Ultimate-ASI-Loader-NoPDB_x64.zip. Skopiuj jego dinput8.dll pod nazwą version.dll obok gry. ZIP moda rozpakuj w tym samym katalogu. Loader uruchamia też inne moduły ASI. Korzystaj tylko z zaufanych plików.
4. Uruchom w pełnym ekranie 16:9 na pulpicie 3440×1440. Automat włącza szerszy bufor bez ramek dla pojedynczej kamery ortograficznej z odpowiednio dużym wielokątem granic. F8 wstrzymuje automat i wraca do poprzedniego rozmiaru bez ramek. Kolejne F8 wznawia automat. Przy zmianie sceny lub blisko krawędzi zmiana rozmiaru może być widoczna. Jeżeli widać puste boki lub nie działa interakcja, użyj F8. Nie zmieniaj trybu ekranu w menu przy aktywnym poszerzeniu.
5. PentimentWide.ini zachowuje Mode=3440x1440 lub eksperymentalne 2560x1080. Rozmiar musi odpowiadać monitorowi. Po starcie działa automatycznie. Log=1 włącza wpisy PentimentWide.log, Enabled=0 wyłącza moduł po restarcie.
Menu=0 wyłącza poszerzenie menu. Dialogue=0 wyłącza poszerzanie rozpoznanych rozmów i ujęć Camera_Cutscene. Viewport=1 pozwala zachować szeroki bufor z wyśrodkowanym węższym kadrem. Przy wielokrotnej szybkiej zmianie kadru mod wraca do ustawień gry do kolejnego uruchomienia. Ekran wczytywania może tymczasowo wrócić do 16:9. Ustaw 0, jeśli występują błędy pasów lub kliknięć. Po zmianie INI uruchom grę ponownie.

6. Przy aktualizacji zachowaj własny INI i wymień tylko PentimentWide.asi. Dokumentacja znajduje się w PentimentWide-docs. Odinstalowanie przy zamkniętej grze wymaga usunięcia PentimentWide.asi i INI, opcjonalnie logu i dokumentacji. Usuń version.dll wyłącznie jeżeli pochodzi z kroku 3 i nic innego z niego nie korzysta. Przywróć ustawienia ekranu w grze.

Kod i tekst opracował OpenAI Codex na podstawie lokalnych pomiarów. Brak zależności dołączonych do archiwum.




