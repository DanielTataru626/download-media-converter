# Download Media Converter

Aplicație desktop portabilă pentru Windows: descarcă media de pe YouTube și alte site-uri (prin yt-dlp) și convertește fișiere locale (prin ffmpeg). A fost construită de la început pentru cititoarele de ecran NVDA și JAWS, dar este pentru toată lumea: se folosește la fel de comod și cu mouse-ul (player cu imagine și bară de control, butoane, clic dreapta pentru meniuri, tragerea linkurilor și a fișierelor în program; vezi secțiunea 10).

> **In English:** [README in English](README.en.md). Download Media Converter is a free, portable Windows app (Windows 10/11) that downloads audio and video from YouTube and 1,700+ sites, converts local files (including DVD and device presets), searches YouTube, YouTube Music, SoundCloud, Dailymotion, PeerTube, Internet Archive, eteatru.ro, TVR Plus (watch only, free TVR Plus account required), TRM, the public broadcaster of Moldova (live TV, live radio and shows, play only) and Radio România, the Romanian public radio (31 live stations, schedules and podcasts), plays clips with subtitles translated into the program language, and records from TVR Plus, TRM and Radio România for personal use. From version 1.1.0 on it updates itself, after a Yes / No question. It is for everyone: built especially for the NVDA and JAWS screen readers and fully usable from the keyboard, and just as comfortable with the mouse (video player with a control bar, buttons, right-click menus, drag and drop). The interface is available in 20 languages, including English (translations have not been reviewed by native speakers); this documentation is in Romanian. It is an independent program, not affiliated with the platforms it can access (see section 14). **Download:** [latest release](https://github.com/DanielTataru626/download-media-converter/releases/latest). License: MIT.

**Descărcare:** [ultima versiune](https://github.com/DanielTataru626/download-media-converter/releases/latest) (fișierul `DownloadMediaConverter-portabil.zip`; se dezarhivează și se pornește `Download Media Converter.exe`).

**Versiunea curentă: 2.1.1**. Nou în 2.1.1: conversia de după descărcare anunță procentele și când site-ul nu dă durata fișierului (durata se citește din fișierul descărcat). Nou în 2.1.0 (1 ianuarie 2027): interfața în 20 de limbi, cu limba luată la prima pornire din Windows și schimbată din Setări, fila Schimbare limbă; lista de comenzi de la F1 se citește rând cu rând, într-o fereastră care încape pe ecran; sunete noi: harpă la deschiderea și după închiderea completă a programului, cutiuță muzicală mecanică la începutul și sfârșitul operațiilor, cu bife separate în Setări; Setările se deschid cu focusul pe numele filei General. Nou în 2.0.0 (24 decembrie 2026): la TVR Plus, TRM și Radio România, înregistrarea unei transmisiuni în direct pornită în primele 50 de secunde are și începutul redării; procentele de la pregătirea redării se pot debifa din Setări (Numerotare redare), iar atunci redarea pornește în liniște, pe toate platformele; versiunile noi se verifică la fiecare pornire, iar componentele se descarcă în fundal și se instalează doar când nu le folosește nimic; meniul Instrumente a dispărut: opțiunile lui sunt în fereastra **Setări** (Ctrl+virgulă, din meniul Ajutor), iar comenzile în meniul Ajutor; se pot debifa separat actualizarea automată a programului și cea a componentelor, numerotarea la redare și la descărcare, anunțurile de progres și cele de la conversie; progresul se anunță clasic, cu procentul la care s-a ajuns, ca la Windows Update. Nou în 1.1.1: postul „Radio România Regional, Colinde non-stop”, la Radio România, în direct. Nou în 1.1.0: programul se actualizează singur, cu o confirmare Da / Nu (secțiunea 4); platforma TVR Plus (cu un cont gratuit), cu programul TV al canalelor; platforma TRM (Moldova 1, Moldova 2 și posturile Radio Moldova în direct, cu emisiunile și programul lor, fără cont); platforma Radio România (30 de posturi în direct, programul lor și emisiunile cu episoade, fără cont); înregistrarea audio și video de la TVR Plus, TRM și Radio România; conversia audio pornește implicit de la 320 kbps; pornirea direct pe filele Descărcare, Căutare, Conversie; căutarea nu mai are număr limită de rezultate; albumele se numerotează după lista oficială a pieselor; la Conversie se aud doar procentele; calitățile se citesc fără număr de ordine; pagina Căutare pornește mereu de la „Toate platformele odată”; YouTube primește mai puține cereri, iar refuzul lui este explicat în română. Versiunea 1.0.0 (publicată la 8 decembrie 2026) nu se actualizează singură, deci se înlocuiește manual, o singură dată.

Ce conține programul: descărcare, conversie (inclusiv preseturi pentru dispozitive și lipire), căutare pe mai multe platforme (inclusiv YouTube Music, teatrul radiofonic eteatru.ro, TVR Plus, TRM și Radio România, ultimele patru cu catalogul pe categorii), redare cu imagine (ecran complet cu F, traducere în limba programului a subtitrărilor sau a textului de pe imagine cu O), înregistrare audio și video (doar la TVR Plus, TRM și Radio România), albume și playlist-uri redate în ordine, iar albumele descărcate numerotate ca pe copertă. Numărul versiunii este în `src\Program.cs` (`AppVersion`), `src\AssemblyInfo.cs`, `src\app.manifest` și `despre.txt`.

## 1. Tehnologia aleasă și motivul

**C# + Windows Forms pe .NET Framework 4.8**, cu meniul clasic `MainMenu`.

| Cerință | De ce această alegere |
|---|---|
| Meniu clasic real | `MainMenu` din .NET Framework creează un **HMENU Win32 nativ**, nu un `MenuStrip` desenat. NVDA și JAWS anunță „Bara de meniu” la Alt sau F10, ca în Notepad-ul clasic. Varianta pe .NET 8/10 nu mai are `MainMenu`. |
| Controale native | TextBox, ComboBox, CheckBox, Button, ListView, ProgressBar, StatusBar și TabControl sunt controalele Win32 standard (EDIT, COMBOBOX, SysListView32 etc.). Cititoarele de ecran le cunosc de zeci de ani. |
| Anunțuri vocale | .NET 4.8 are `RaiseAutomationNotification`, adică evenimente UI Automation pe care NVDA și JAWS le citesc fără să mute focusul. |
| Portabil | .NET Framework 4.8 este inclus în Windows 10 și 11. Executabilul are în jur de 700 KB și nu cere instalarea unui runtime. |
| Compilare simplă | Se compilează cu `csc.exe`, care există deja în Windows. Nu e nevoie de Visual Studio. |

Alternativele respinse: WPF are un meniu care nu este HMENU nativ, iar Electron sau alte soluții web sunt greoaie și au accesibilitate inconsecventă. wxPython ar funcționa, dar împachetarea cu PyInstaller dă un exe mare, adesea semnalat de antivirusuri.

## 2. Structura proiectului

```
cod sursa\
├─ build.ps1                 compilare + arhivă portabilă
├─ README.md
├─ LICENSE                   licența MIT
├─ despre.txt                prezentarea programului, copiată lângă exe la compilare
├─ readme-en.txt             aceeași prezentare, pe scurt, în engleză; copiată și ea lângă exe
├─ README.en.md              prezentarea în engleză pentru pagina de pe GitHub
├─ src\
│  ├─ Program.cs             punct de intrare, TLS, jurnal de erori
│  ├─ AppPaths.cs            căi portabile (date\ lângă exe)
│  ├─ Settings.cs            setari.ini (cheie=valoare, UTF-8)
│  ├─ EntryBox.cs            câmpurile de text: opresc literele repetate de o tastă apăsată în altă parte
│  ├─ ProcessRunner.cs       rulare asincronă yt-dlp/ffmpeg, oprire, ghilimele
│  ├─ ComponentUpdater.cs    actualizare securizată yt-dlp / ffmpeg / deno
│  ├─ ProgramUpdater.cs      actualizarea programului însuși, din pagina Release de pe GitHub
│  ├─ MainForm.ProgramUpdate.cs  întrebarea Da / Nu, repornirea la actualizarea programului și instalarea componentelor descărcate în fundal
│  ├─ SpokenProgress.cs      anunțarea clasică a progresului (procentul real, la câteva secunde)
│  ├─ SettingsForm.cs        fereastra Setări (Ctrl+virgulă), cu filele General și Schimbare limbă
│  ├─ ShortcutsForm.cs       fereastra cu lista de comenzi rapide (F1)
│  ├─ L.cs                   traducerile: detectarea limbii, încărcarea pachetelor, `L.T("text")` și `L.F("text {0}", valoare)`
│  ├─ limbi\                 pachetele de limbi (`en.ini`, `fr.ini`...), incluse în exe
│  ├─ MainForm.Settings.cs   deschiderea ferestrei Setări, aplicarea setărilor și repornirea la schimbarea limbii
│  ├─ MediaCommands.cs       construire comenzi și citirea progresului
│  ├─ MediaJoin.cs           analiza fișierelor și comenzile de lipire
│  ├─ MainForm.cs            interfața: meniu, pagini Descărcare și Conversie, anunțuri
│  ├─ MainForm.Search.cs     pagina Căutare, meniul contextual al rezultatelor, redare
│  ├─ ConvertPresetForm.cs   fereastra „Parametri de ieșire”: preseturile formatelor și ale dispozitivelor
│  ├─ StatusLine.cs          rândul „Starea redării” din fereastra de redare
│  ├─ JoinForm.cs            fereastra separată „Lipire fișiere” (și fără re-codare)
│  ├─ MediaPlayer.cs         redare cu imagine și sunet (yt-dlp → ffmpeg → waveOut + cadre), pauză, derulare, volum
│  ├─ PlayerForm.cs          fereastra de redare: imaginea, tastele Space, săgeți, P, N, T, R, F, O, Escape și gesturile de mouse
│  ├─ PlayerControlBar.cs    bara de jos pentru mouse (derulare, butoane, volum), fără focus și fără Tab
│  ├─ ScreenOcr.cs           OCR pe cadre (Windows.Media.Ocr, prin reflecție) și traducere în limba programului
│  ├─ SubtitleTrack.cs       subtitrările clipului (yt-dlp, json3), traduse pe loturi și sincronizate cu redarea
│  ├─ MainForm.UpNext.cs     redare: clipul următor, amestec aleatoriu de listă și sugestii (N și la terminare), repetarea (R)
│  ├─ MainForm.ETeatru.cs    Căutare: arborele de categorii și anunțul noutăților, la eteatru.ro, TVR Plus, TRM și Radio România
│  ├─ MainForm.TvrPlus.cs    Căutare: TVR Plus (rezultate, episoade, Program TV, „Contul meu” și ferestrele contului); emisiunile, canalele și programul, comune cu TRM și Radio România
│  ├─ MainForm.Record.cs     Înregistrarea: pornirea din fereastra de redare, numele și formatul fișierului, legătura cu fereastra principală
│  ├─ RecordForm.cs          fereastra de înregistrare, cu filele Audio și Video, și fereastra Opțiuni
│  ├─ Recorder.cs            motorul de înregistrare: segmente ffmpeg, pauză, reluare, îmbinare și salvare
│  ├─ TvrPlus.cs             TVR Plus: catalog, căutare, episoade, Program TV, cont și adresa de redare (API-ul site-ului)
│  ├─ Trm.cs                 TRM: canale TV și radio în direct, emisiuni, episoade, program și adresa de redare
│  ├─ RadioRomania.cs        Radio România: posturile în direct, programul lor, emisiuni și episoade (podcast.srr.ro)
│  ├─ MainForm.YouTubeMusic.cs  Căutare: YouTube Music (piese, albume, playlist-uri), prin interfața de căutare music.youtube.com
│  ├─ Tracklist.cs           lista oficială a pieselor unui album (Deezer, iTunes, Electrecord, MusicBrainz) și potrivirea ei
│  ├─ MainForm.Tracklist.cs  numerotarea fișierelor și a metadatelor după lista oficială
│  ├─ YouTubeErrors.cs       mesajul în română pentru refuzul YouTube („not a bot”)
│  ├─ SiteSupport.cs         site-uri pe care yt-dlp nu le cunoaște (eteatru.ro, TVR Plus, TRM, Radio România); câte o clasă pentru fiecare site
│  ├─ Sounds.cs              sunetele de deschidere, închidere, început, gata și eroare
│  ├─ sunete\                harpa (deschidere, închidere) și cutiuța muzicală (început, gata), incluse în exe; sursele și licențele lor
│  ├─ AssemblyInfo.cs        versiune + TargetFramework 4.8 (activează accesibilitatea)
│  ├─ app.manifest           DPI, căi lungi, controale comune v6, asInvoker
│  └─ app.config             comutatoare explicite de accesibilitate WinForms
└─ dist\Download Media Converter-portabil.zip   arhivă pentru distribuire (exe, config, despre.txt, readme-en.txt, LICENSE.txt)
```

Tot proiectul stă într-un singur folder (aici numit `Download Media Converter`; poate fi oriunde):

```
Download Media Converter\
├─ Download Media Converter.exe          programul, gata de folosit
├─ Download Media Converter.exe.config
├─ despre.txt, readme-en.txt, LICENSE.txt
├─ date\                                 creat la prima pornire
│  ├─ setari.ini
│  ├─ eteatru_catalog.txt, tvrplus_catalog.txt, trm_catalog.txt, radioromania_catalog.txt   cataloagele de la pornirea anterioară (pentru noutăți)
│  ├─ tvrplus_cont.dat                   doar după autentificarea la TVR Plus: sesiunea, criptată
│  ├─ erori.log                          doar dacă apar erori neașteptate
│  ├─ sunete\                            opțional: sunete proprii
│  ├─ limbi\                             opțional: traduceri proprii (vezi „Limba programului”)
│  └─ instrumente\                       yt-dlp.exe, ffmpeg.exe, ffprobe.exe, deno.exe
└─ cod sursa\                            structura de mai sus (src, build.ps1, README.md, README.en.md, LICENSE, despre.txt, readme-en.txt, dist)
```

Dacă folderul aplicației nu poate fi scris (de exemplu în Program Files), datele sunt mutate automat în `%LOCALAPPDATA%\DownloadMediaConverter`.

## 3. Compilare și împachetare

Nu trebuie instalat nimic în plus. Din folderul cu codul sursă (`cod sursa`) rulați:

```bash
powershell -ExecutionPolicy Bypass -File build.ps1
```

Programul compilat se scrie în folderul de deasupra codului sursă (de exemplu `Download Media Converter\`, cu `Download Media Converter.exe` și `Download Media Converter.exe.config`), iar arhiva pentru distribuire în `dist\Download Media Converter-portabil.zip`.

- Folderul `date\` de lângă exe, cu setările și componentele descărcate, nu este atins la recompilare.
- Programul trebuie închis înainte de compilare, altfel scriptul se oprește cu un mesaj.
- Pentru alt folder de ieșire: `build.ps1 -OutDir "E:\Alt folder"`.

**Trimiterea programului altei persoane:** trimiteți arhiva `dist\Download Media Converter-portabil.zip`. Ea conține doar exe-ul, fișierul `.exe.config`, `despre.txt`, `readme-en.txt` și licența (`LICENSE.txt`). Folderul `date\`, cu setările, contul TVR Plus (dacă v-ați autentificat) și componentele de aproximativ 330 MB, nu intră în arhivă. Nu trimiteți nimănui acest folder. Nici codul sursă nu intră. Textul din `despre.txt` se editează în `cod sursa\despre.txt` și este copiat lângă exe la fiecare compilare.

Programul se poate muta oricând în alt folder sau pe un stick USB, cu tot cu `date\`. La prima pornire într-un folder nou, fără `date\`, aplicația întreabă dacă să descarce componentele (aproximativ 150 MB).

## 4. Actualizarea automată și securizată a componentelor

| Componentă | Sursa oficială | Cum se află versiunea nouă | Verificarea integrității |
|---|---|---|---|
| yt-dlp | github.com/yt-dlp/yt-dlp | redirecționarea `/releases/latest`, fără API și fără limită de cereri | `SHA2-256SUMS` din aceeași versiune |
| ffmpeg + ffprobe | gyan.dev (build „release essentials”) | `release-version` | fișierul `.sha256` oficial |
| deno (opțional, cerut de yt-dlp pentru YouTube) | github.com/denoland/deno | `/releases/latest` | `.sha256sum` oficial |

Pașii unei actualizări:

1. Se folosește doar HTTPS (TLS 1.2 sau 1.3), către adrese fixe din cod.
2. Etichetele de versiune primite sunt validate cu o expresie regulată strictă.
3. Fișierul se descarcă într-un fișier temporar `*.descarcare`, iar SHA-256 se calculează în timpul descărcării.
4. Dacă suma nu corespunde, fișierul este șters și componenta veche rămâne neatinsă.
5. Instalarea redenumește versiunea veche în `*.vechi`, mută versiunea nouă la locul ei și, dacă ceva eșuează, restaurează versiunea veche.
6. O componentă nu se înlocuiește niciodată cât timp o folosește un proces. Dacă rulează o redare, o înregistrare, o descărcare sau o conversie, versiunea nouă rămâne descărcată (`*.descarcare`) și se instalează după ce se termină.

**Verificarea automată** depinde de două bife din Setări (Ajutor → Setări, Ctrl+virgulă), independente una de alta: **Actualizare automată a programului** și **Actualizare automată a componentelor**. Bifate (implicit): programul, respectiv toate componentele (yt-dlp, ffmpeg, ffprobe, deno), se verifică la fiecare pornire, o singură dată, în fundal, fără să mute focusul și fără anunțuri când nu există nimic nou. După instalare se anunță „Componente actualizate: ...”. Cât timp este deschis, programul nu mai caută versiuni noi; doar instalarea sau întrebarea pentru ce s-a găsit la pornire poate aștepta terminarea unei operații. Debifate: programul, respectiv componentele, nu se verifică automat, ci doar la cerere.

**La cerere:** Ajutor → Verifică și actualizează componentele acum (Ctrl+U), oricare ar fi alegerea din Setări. „Salvează setări” și deschiderea ferestrei nu verifică și nu descarcă nimic.

### Fereastra Setări (Ctrl+virgulă)

Se deschide din meniul Ajutor sau cu Ctrl+virgulă, din fereastra principală, de redare, de înregistrare și de lipire. Are două file, **General** și **Schimbare limbă** (săgețile stânga / dreapta pe numele filei sau Ctrl+Tab, de oriunde din fereastră), iar sub ele, comune, butoanele Salvează setări și Anulează. La deschidere, focusul este pe numele filei **General**, iar la trecerea la cealaltă filă, pe numele ei, **Schimbare limbă**; Tab intră apoi în filă. Salvează setări aplică ce ați schimbat în ambele file.

#### Fila General, în ordinea de Tab

| Control | Bifat | Debifat |
|---|---|---|
| Actualizare automată a programului (Alt+A) | programul se verifică la fiecare pornire | niciodată, doar la cerere |
| Actualizare automată a componentelor (Alt+M) | yt-dlp, ffmpeg, ffprobe și deno se verifică la fiecare pornire | niciodată, doar la cerere |
| Numerotare redare (Alt+R) | pe toate platformele (YouTube, YouTube Music, SoundCloud, Dailymotion, PeerTube, Internet Archive, eteatru.ro cu părțile spectacolelor, TVR Plus, TRM și Radio România): după Redare se aud „Se pregătește...”, „10 la sută” ... „90 la sută” și „Se redă: titlul”, iar starea redării arată „Clipul 2 din 12” | pe toate platformele, redarea pornește în liniște, iar starea redării nu are numărul; ordinea redării este aceeași |
| Numerotare descărcare (Alt+E) | albumele primesc numărul de pe copertă, „01 - Titlu” | fișierele au doar titlul, iar lista oficială nu se mai caută |
| Anunțuri de progres (Alt+P) | procentul la care s-a ajuns, pe măsură ce crește, la descărcări, actualizări și salvarea înregistrărilor | fără procente; începutul, sfârșitul și erorile se anunță |
| Anunț progres conversie (Alt+O) | aceleași procente la conversie, lipire și transformarea de după descărcare | fără procente |
| Sunete la începutul și la sfârșitul operațiilor (Alt+U) | se aud | nu se aud |
| Sunete la deschiderea și închiderea programului (Alt+I) | se aude harpa când apare fereastra și după ce programul s-a închis complet | nu se aud |
| Ascultă sunetele (Alt+T) | buton: redă probele de deschidere, început, gata, eroare și închidere, chiar dacă sunetele sunt debifate | |
| Salvează setări (Alt+S) | buton: scrie `setari.ini`, aplică imediat și anunță „Setările au fost salvate.” | |
| Anulează (Alt+N sau Escape) | buton: închide fără să salveze | |

#### Fila Schimbare limbă

După trecerea pe filă, Tab intră direct în lista **Limba programului** (Alt+L), apoi urmează Salvează setări și Anulează.

- Lista este un control Windows obișnuit: săgețile trec de la o limbă la alta, iar o literă duce la prima limbă care începe cu ea; apăsată din nou, trece la următoarea (în română, E duce la Engleză, apoi la Estoniană).
- Fiecare limbă apare cu numele ei în limba programului și, în paranteză, în limba ei: „Estoniană (Eesti)”.
- **Plimbarea prin listă nu schimbă nimic.** Limba nouă se aplică doar la Salvează setări; Anulează și Escape păstrează limba de dinainte.
- **Aplicarea repornește programul**, ca toate textele să fie în limba nouă. Dacă nu se pierde nimic, repornește singur și anunță, în limba nouă, „Setările au fost salvate. Limba programului: ...”. Dacă sunt adrese scrise, fișiere în liste, rezultate de căutare sau o redare pornită, întreabă întâi; la Nu, limba se schimbă la pornirea următoare. Cât timp rulează o operație sau o înregistrare, programul nu repornește: limba se schimbă la pornirea următoare și acest lucru se anunță.

### Limba programului

**La prima pornire**, cât timp `setari.ini` nu are rândul `limba=`, programul ia limba de afișare din Windows: `ro-RO` → română, `hu-HU` → maghiară, `de-DE` → germană, orice engleză → engleză. Dacă limba din Windows nu are pachet, pornește în **engleză**. Alegerea se scrie în `setari.ini` (`limba=ro`), deci detectarea se face o singură dată. De atunci se respectă limba salvată, și după actualizări, și pe alt calculator (programul mutat pe un stick USB). Cine actualizează de la o versiune fără acest rând trece o singură dată prin detectare.

**Limbi (20):** bulgară, cehă, croată, engleză, estoniană, franceză, germană, greacă, italiană, maghiară, neerlandeză, poloneză, portugheză, română, rusă, sârbă (cu litere latine), slovacă, spaniolă, turcă, ucraineană.

- **Toate cele 20 de limbi sunt complete**: meniurile, ferestrele, explicațiile, mesajele, anunțurile pentru cititorul de ecran și lista de la F1. Traducerile, în afară de română, nu au fost verificate de vorbitori nativi, deci pot avea formulări de corectat. Un text care ar lipsi dintr-un pachet (de exemplu, într-o traducere proprie) apare în engleză.
- Rămân în română, oricare ar fi limba: datele de pe site-uri (titluri, numele posturilor, programul TV și radio) și jurnalul programului, folosit la depanare.
- **Literele de acces (Alt+literă) sunt aceleași în toate limbile**, cele din română, deci tastele din acest document sunt valabile peste tot. Când litera nu există în textul tradus, apare la sfârșit, în paranteză: „Datei (F)”.

**Pachetele** sunt fișiere text UTF-8, câte un rând pentru fiecare text:

```
&Salvează setări=Save settings
Căutare încheiată: {0} rezultate.=Search finished: {0} results.
```

În stânga este textul românesc din cod, în dreapta traducerea. `\n` înseamnă rând nou, `\t` tab, `\=` semnul egal din textul românesc, iar `{0}`, `{1}` sunt valori și trebuie păstrate. Rândurile care încep cu `#` sunt comentarii. Ordinea de căutare: limba aleasă, apoi engleza, apoi textul românesc.

Pentru a corecta sau completa o traducere fără recompilare, puneți în `date\limbi\` un fișier cu același nume (de exemplu `fr.ini`), doar cu rândurile dorite: ele au prioritate față de cele incluse. Un fișier cu alt cod (`sv.ini`) adaugă o limbă nouă în listă, iar tasta O traduce atunci în ea, dacă Google Translate o are (rândurile „Traducere în română” se traduc cu numele acelei limbi). Pentru o limbă inclusă în exe, fișierul se pune în `src\limbi\` și se rulează `build.ps1`.

### Bifele la prima pornire

**La toată lumea, toate bifele pornesc bifate**: și la o copie nouă, și la prima pornire după actualizarea de la o versiune mai veche de 2.0.0, oricare ar fi fost alegerile de atunci. Se face o singură dată (`setari_bifate_implicit=1` în `setari.ini`): ce debifați apoi rămâne debifat, și după actualizările următoare. Celelalte setări (foldere, formate, volum) se păstrează.

### Actualizarea programului însuși

La fiecare pornire, dacă în **Setări** este bifată **Actualizare automată a programului** (debifată, nu se verifică nimic), programul întreabă GitHub care este ultima versiune publicată. Dacă între timp ați început o redare, o înregistrare, o descărcare sau o conversie, întrebarea așteaptă până se termină și până reveniți în fereastra principală. Butonul implicit este atunci „Nu”, ca un Enter apăsat pentru altceva să nu pornească actualizarea, iar după „Nu” versiunea se propune din nou la pornirea următoare. Dacă nu există una nouă sau nu este internet, nu se aude nimic. Oricând, verificarea se poate cere din **Ajutor → Verifică actualizările programului**, care spune și „Aveți cea mai nouă versiune”.

1. Când există o versiune nouă, apare o casetă standard Windows, cu versiunea, lista „Ce e nou” și butoanele **Da / Nu**. „Da” este butonul implicit; dacă ați început deja să lucrați în program, implicit este „Nu”, ca un Enter apăsat pentru altceva să nu pornească actualizarea.
2. La **Da**, arhiva portabilă se descarcă de pe pagina Release, se verifică și ia locul versiunii vechi. Programul se închide, pornește singur din nou și anunță „Programul a fost actualizat la versiunea ...”.
3. La **Nu**, versiunea respectivă nu se mai propune la pornire; rămâne disponibilă din meniul Ajutor.

Folderul `date\` (setările, componentele, cataloagele, contul TVR Plus) nu este atins. Verificările: doar HTTPS, doar depozitul oficial, SHA-256 (suma calculată de GitHub pentru fișier), iar programul din arhivă trebuie să aibă exact versiunea anunțată. Dacă ceva eșuează, rămâne versiunea veche și se propune pagina de descărcare. La fel și dacă folderul programului nu poate fi scris (de exemplu în Program Files).

Un program pornit nu poate fi șters, dar poate fi redenumit: cel vechi devine `Download Media Converter.exe.vechi` și se șterge la repornire.

**Pentru publicarea unei versiuni noi**, Release-ul de pe GitHub trebuie să aibă: eticheta de forma `v2.1.1`, aceeași cu `AppVersion`; arhiva cu numele exact `DownloadMediaConverter-portabil.zip`; în descriere, un rând `**Ce e nou**` urmat de lista schimbărilor (textul din întrebare) și un rând `**What's new**` cu aceeași listă în engleză. Programul în română arată prima listă, iar cel în altă limbă, pe a doua; dacă una lipsește, o arată pe cealaltă. Versiunile până la 2.0.0 o cunosc doar pe cea în română. Fiecare listă are cel mult 900 de caractere.

## 5. Interfața nu se blochează

- Toate programele externe rulează prin `ProcessRunner.RunAsync`, pe un fir de fundal, fără fereastră de consolă și cu ieșirea citită linie cu linie.
- Progresul vine dintr-un șablon propriu: `--progress-template` (`[MA]procent|viteză|timp rămas`) pentru yt-dlp și `-progress pipe:1` pentru ffmpeg.
- Actualizările de interfață ajung pe firul principal prin `BeginInvoke` sau `Progress<T>`.
- Butonul **Oprește** închide tot arborele de procese (`taskkill /T`), iar fișierele parțiale ale conversiilor sunt șterse.

## 6. Accesibilitate: ce s-a verificat

Verificarea s-a făcut prin MSAA, interfața folosită și de cititoarele de ecran:

- Bara de meniu are rolul „bară meniu”, cu elementele Fișier (Alt+F), Descărcare (Alt+D), Conversie (Alt+C) și Ajutor (Alt+J). Toate submeniurile au litere subliniate și scurtături afișate.
- Fiecare câmp are un nume clar și tasta Alt preluată de la eticheta lui. De exemplu: „Adrese URL, câte una pe linie” (Alt+A), „Tip conținut” (Alt+T), „Format” (Alt+O), „Calitate” (Alt+E). Controalele nu folosesc literele F, D, C și J, care sunt rezervate meniului.
- Ordinea de Tab urmează ordinea vizuală.
- La pornire, focusul este pe file, la „Descărcare”. Săgeată stânga / dreapta trece la Căutare și Conversie, iar Tab intră în pagină. Cataloagele și verificările de la pornire lucrează în fundal și nu mută focusul. Doar o întrebare a programului (versiune nouă sau componente lipsă) deschide o fereastră; după răspuns, focusul revine pe file.
- La pornirea, terminarea sau eșecul unei operații, aplicația trimite anunțuri vocale. Progresul se anunță clasic, ca la Windows Update: procentul la care s-a ajuns (de exemplu „3 la sută”, „17 la sută”, „42 la sută”), pe măsură ce crește, cu cel puțin 5 secunde între anunțuri, sau deloc, după bifele „Anunțuri de progres” și „Anunț progres conversie” din Setări. Ultima stare se citește din bara de stare (NVDA+End sau, în JAWS, Insert+Page Down).

## 7. Formate disponibile

### Descărcare (yt-dlp)

| Tip | Formate | Calitate / rezoluție |
|---|---|---|
| Doar audio | MP3, M4A (AAC), AAC, OPUS, OGG (Vorbis), WAV, FLAC, **Format original (fără conversie)** | cea mai bună, 320, 256, 192 sau 128 kbps (nu se aplică la WAV, FLAC și formatul original) |
| Video și audio | MP4, MKV, WEBM, MOV, AVI, FLV, **Format original (fără conversie)** | cea mai bună disponibilă, 2160p, 1440p, 1080p, 720p, 480p sau 360p |

AVI și FLV nu pot conține codecurile moderne folosite de YouTube (VP9, AV1, Opus). De aceea, pentru ele filmul se re-codează după descărcare: AVI ca Xvid cu MP3, FLV ca H.264 cu AAC. Durează mai mult decât celelalte formate.

„Format original” păstrează fluxurile exact cum vin de pe server, fără re-codare. Pentru audio, de obicei rezultă .webm (Opus) sau .m4a. Pentru video, imaginea și sunetul sunt doar combinate, în containerul ales automat de yt-dlp.

**Playlist-urile în subfolder.** Cu opțiunea „Descarcă toată lista de redare (playlist)” bifată, clipurile unui playlist sau ale unui canal se salvează într-un subfolder creat automat, cu numele playlist-ului, în folderul de destinație. Fișierele au doar titlul: `Descărcări\Numele playlist-ului\Titlul clipului.mp3`. Numărul în față, `01 - Titlu.mp3`, apare numai la albumele la care s-a găsit lista oficială a pieselor (vezi mai jos). Două clipuri cu același titlu devin `Titlu.mp3` și `Titlu (2).mp3`. yt-dlp curăță singur caracterele care nu sunt permise în numele de foldere din Windows. În timpul descărcării, fișierele au în față poziția din listă (șablonul `%(playlist_title|.)s/%(playlist_index&{:02d} |)s%(title)s.%(ext)s`), ca două clipuri cu același titlu să nu fie luate drept același fișier; la sfârșit poziția se scoate. Un clip care nu face parte dintr-un playlist se salvează direct în folderul de destinație, ca `Titlul clipului.mp3`. La fel se întâmplă la descărcarea din pagina Căutare, pe toate platformele (inclusiv YouTube Music și „YouTube, playlist-uri și canale”). La o nouă descărcare a aceleiași liste, fișierele din subfolderul ei se înlocuiesc.

**Numerotarea albumelor după lista oficială.** După descărcarea unui album (din Căutare sau cu „Descarcă toată lista de redare”), programul caută pe internet lista oficială a pieselor, cea de pe copertă: întâi la Deezer, apoi la iTunes, apoi pe site-ul Electrecord, apoi la MusicBrainz (surse publice, fără cont și fără cheie). Dacă o găsește (și în Setări este bifată Numerotare descărcare), fișierele primesc numărul oficial, `01 - Titlul piesei.mp3`, oricare ar fi ordinea din playlist, iar numărul se scrie și în metadate (câmpul „track”, de exemplu 3/12; la AAC simplu și WAV doar în nume, iar la video doar în nume).

- Potrivirea este intenționat strictă: numele albumului și artistul trebuie să corespundă, iar **fiecare** piesă descărcată trebuie să se regăsească exact o dată pe lista oficială, după titlu (fără „(Official Video)”, „(Remastered 2011)” etc.) sau după titlul de bază și durată. Un remix sau o variantă live nu trece drept piesa originală.
- Dacă albumul nu se găsește, o singură piesă nu se potrivește, două ediții au ordini diferite sau nu răspunde internetul (cel mult 40 de secunde), fișierele rămân fără număr: `Titlul piesei.mp3`. Descărcarea nu este blocată, iar motivul apare doar în jurnal.
- **Electrecord:** magazinul electrecord.ro are lista pieselor doar la o parte dintre edițiile și reeditările noi (de exemplu „Maria Tănase – Privighetoarea”). Discurile vechi se caută la MusicBrainz, care are peste 800 de discuri Electrecord.
- La titlurile românești nu contează diacriticele și nici scrierea cu î sau â („Nu-mi cere să cînt” / „Nu-mi cere să cânt”).
- La albumele cu mai multe discuri, numerele continuă de la un disc la altul.
- Nu este nevoie de nicio bibliotecă în plus: totul folosește .NET Framework și ffmpeg-ul programului.

**Anunțurile la conversia de după descărcare.** La formatele care se transformă după descărcare (MP3, M4A, AAC, OPUS, OGG, WAV, FLAC, AVI, FLV), programul spune „Se transformă...” o singură dată, la începutul transformării. Apoi spune doar procentele, de exemplu „3 la sută”, „17 la sută”, „42 la sută”. Coloana Progres arată „Transformare: N%”. yt-dlp nu raportează singur progresul conversiei. De aceea programul îi cere lui ffmpeg să-l scrie într-un fișier temporar (`-progress`), pe care îl citește la fiecare jumătate de secundă și îl raportează la durata clipului. La mai multe adrese, „Se transformă...” are în față numărul elementului, de exemplu „Elementul 2 din 3: Se transformă...”. Fișierul temporar se șterge la sfârșitul descărcării.

### Conversie locală (ffmpeg)

Fișiere de intrare: .vob, .avi, .mkv, .mp4, .mov, .wmv, .flv, .webm, .mpg, .ts, .m2ts, .3gp și altele; audio .mp3, .m4a, .wav, .flac, .wma, .ac3, .dts, .amr și altele. Fișierele .vob sunt deîntrețesute automat.

| Ieșire audio | Codare |
|---|---|
| MP3, MP2 | MPEG audio |
| M4A, AAC, M4R (ton de apel iPhone) | AAC |
| OGG / OPUS | Vorbis / Opus |
| WMA | Windows Media Audio |
| AC3, DTS | Dolby Digital / DTS (DTS la 768 kbps fix) |
| AMR | pentru telefon, 12,2 kbps fix |
| WAV, AIFF, AU | necomprimat |
| FLAC, ALAC (.m4a), WV (WavPack), TTA | fără pierderi |

| Ieșire video | Codare |
|---|---|
| MP4, MKV, MOV, FLV, M4V, F4V, TS | video H.264 + audio AAC |
| 3GP | H.264 profil de bază + AAC, pentru telefoane |
| Blu-ray (M2TS) | H.264 + audio AC3 |
| AVI, DIVX | MPEG-4 (Xvid / DivX) + audio MP3 |
| DVD (VOB) | MPEG-2 la 25 de cadre pe secundă + audio AC3 |
| MPEG (MPG) | MPEG-2 la 25 de cadre pe secundă + audio MP2 |
| WMV, ASF | video și audio Windows Media |
| HTML5 (WEBM) | VP9 + Opus |
| OGV | Theora + Vorbis |
| SWF | video Flash + audio MP3 |

| Dispozitiv (fișier .mp4) | Preseturi |
|---|---|
| Sony | PlayStation 5, PlayStation 4 și televizoare Bravia – 1080p; PlayStation 3 – 720p; PlayStation – 720p, fișier mai mic; PSP – 480 × 272 |
| Xbox | Xbox Series X / S și Xbox One – 1080p; Xbox 360 – 720p; Xbox – 720p, fișier mai mic |
| Samsung | Galaxy S, Note, Tab și Smart TV – 1080p; Galaxy A și alte modele – 720p; Galaxy – 720p, fișier mai mic; Galaxy vechi – 480p |
| Android | Telefon sau tabletă – 1080p; Telefon – 720p; Telefon – 720p, fișier mai mic; Telefon vechi – 480p; Telefon foarte vechi – 360p |
| Apple | iPhone, iPad și Apple TV – 1080p; iPhone și iPad – 720p; iPhone și iPad – 720p, fișier mai mic; iPod touch și iPhone vechi – 480p; iPod nano și classic – 240p |
| Nokia | Nokia cu Android – 720p; Nokia Lumia – 720p, fișier mai mic; Nokia Symbian – 360p; Nokia clasic – 240p |
| BlackBerry | BlackBerry cu Android – 1080p; BlackBerry 10 – 720p; BlackBerry OS 7 – 480p; BlackBerry vechi – 360p |

Profilurile de dispozitive folosesc H.264 cu audio AAC (cel mult 192 kbps, stereo, 48 kHz), cel mult 30 de cadre pe secundă și un debit maxim potrivit rezoluției. Profilul H.264 se alege după rezoluție și dispozitiv: High pentru 720p și 1080p (Main la Nokia și BlackBerry), Main pentru 480p și 360p, Baseline pentru telefoanele vechi și PSP.

Pagina Conversie e construită după structura Freemake Video Converter, cu toate textele în română. Înainte de a deschide vreun fișier, pe pagină sunt doar butoanele **Video**, **Audio** și **DVD**; restul apare după Deschide. Ordinea la Tab urmează pașii:

1. **Video**, **Audio** și **DVD** (fără taste Alt, ca în Freemake). Video și Audio deschid dialogul standard „Deschidere” (Nume fișier), cu filtru pentru fișiere video, respectiv audio. DVD cere discul sau folderul VIDEO_TS și adaugă, în ordine, părțile filmului principal (VTS_xx_1.VOB, VTS_xx_2.VOB ...); dacă sunt mai multe părți, Lipire fișiere se activează singură. După Deschide, focusul revine pe buton și se anunță ce fișier a fost deschis.
2. **Lipire fișiere** (în Freemake „Join files”): buton comutator; Space îl apasă sau îl ridică. Apăsat, Convertește convertește și lipește toate fișierele într-unul singur, în ordinea din listă; neapăsat, fiecare fișier se convertește separat.
3. **Lista fișierelor** (Alt+L), cu numele fișierelor. Delete elimină fișierul selectat, Alt+Săgeată sus / jos îl mută.
4. **Număr de fișiere** („câte din câte”): de exemplu „Se lipesc 2 din 2 fișiere, în ordinea din listă. Partea 1.vob, Partea 2.vob”.
5. **Audio** (Alt+O), **Video** (Alt+V) și **Dispozitive** (Alt+Z): câte un buton pentru fiecare format. Audio: Către MP3, M4A, AAC, OGG, OPUS, WMA, WAV, FLAC, AIFF, ALAC, AC3, DTS, MP2, AMR, M4R, WV, TTA, AU. Video, în ordinea din Freemake: Către AVI, WMV, DVD (VOB), MP4, MPEG (MPG), 3GP, MKV, FLV, Blu-ray (M2TS), SWF, HTML5 (WEBM), apoi OGV, MOV, M4V, TS, ASF, F4V, DIVX. Dispozitive: Către Sony, Xbox, Samsung, Android, Apple, Nokia, BlackBerry. **Fiecare format este o oprire de Tab**: Tab trece pe rând prin toate cele 43 de formate (Audio, apoi Video, apoi Dispozitive), apoi la Convertește; Shift+Tab merge înapoi. **Săgeată jos / sus** face același lucru ca Tab / Shift+Tab. Fiecare format se citește clar („Către WMV”, cu descrierea și poziția în grupare, de exemplu „2 din 18”). La primul și la ultimul format, săgeata nu mai mută focusul și nu se anunță nimic. Săgeată stânga / dreapta nu se folosesc aici.
6. **Convertește** (Alt+N sau F6) pornește conversia (și lipirea, dacă Lipire fișiere este apăsat). **Oprește** (Alt+P) o anulează.
7. Editarea listei (ca meniul Edit din Freemake): **Adaugă fișiere...** (Alt+A), **Elimină** (Alt+E), **Elimină tot** (Alt+T), **Mută mai sus**, **Mută mai jos**.
8. **Format ales** (Alt+M) și **Schimbă parametrii** (Alt+H); **Folder destinație** (Alt+S) cu **Răsfoiește** (Alt+R); **Suprascrie** (Alt+X).

Meniul **Conversie** urmează meniurile din Freemake: Adaugă video (Ctrl+O), Adaugă audio, Adaugă DVD; Elimină, Elimină tot; Lipire fișiere; **Convertește în** → Audio / Video / Dispozitive → „Către ...” pentru fiecare format; Convertește (F6), Oprește (Shift+F6); Alege folderul de destinație; Lipire fără re-codare (fereastră separată).

Space sau Enter pe un format deschide fereastra **Parametri de ieșire**, care are doar trei elemente, în această ordine la Tab:

1. **Preset** (Alt+P): presetul gata făcut, de exemplu „Calitate maximă – 320 kbps (recomandat)”, ales implicit la formatele audio, sau „HD 720p – calitate bună”. Formatele fără pierderi (WAV, FLAC, ALAC...) și cele cu bitrate fix (AMR, DTS) au un singur preset. Dispozitivele au preseturile modelelor lor (de exemplu „iPhone, iPad și Apple TV – Full HD 1080p” sau „PSP – 480 × 272”).
2. **Convertește** (Alt+V sau Enter): pornește conversia în formatul și presetul ales, plus lipirea dacă Lipire fișiere este activă.
3. **Salvează fără a converti** (Alt+S): doar reține formatul și presetul ales; conversia pornește mai târziu cu Convertește sau F6.

Escape închide fereastra fără schimbări. Folderul de destinație și suprascrierea se aleg pe pagina Conversie.

Rezoluția video poate fi cea originală, 1080p, 720p sau 480p (la dispozitive și 360p, 272p sau 240p); imaginea doar se micșorează, nu se mărește niciodată.

**Numele fișierelor rezultate.** Fișierul rezultat păstrează numele original al fișierului sursă, cu extensia formatului ales, fără adaosuri. La lipire, numele este al primului fișier din listă: `Partea 1.vob` + `Partea 2.vob` → `Partea 1.mp4`. Destinația implicită este **Descărcări** (Downloads), sau folderul ales cu Răsfoiește. Dacă există deja un fișier cu același nume și suprascrierea nu e activă, se adaugă un număr: `Partea 1 (1).mp4`.

**Anunțurile în timpul conversiei** sunt doar procentele (de exemplu „3 la sută”, „17 la sută”, „42 la sută”, dacă în Setări este bifat Anunț progres conversie), fără numele fișierului. La mai multe fișiere se aude la trecerea de la unul la altul „Fișierul 2 din 5: conversia a început.”. Rândul pe care stă focusul în listă nu se schimbă în timpul conversiei, pentru că NVDA și JAWS l-ar reciti întreg, cu numele fișierului, la fiecare procent; starea finală se scrie la sfârșit. La fel se întâmplă la lipire.

### Lipire fără re-codare (fereastră separată)

Pentru lipirea fără re-codare (de exemplu părțile aceluiași DVD) există și fereastra separată, din meniul Conversie → Lipire fără re-codare. Deschiderea ferestrei nu pornește nimic; lipirea începe doar la apăsarea butonului **Lipește**.

În fereastra de lipire:

1. **Adaugă fișiere...** (Alt+A) adaugă fișierele, de exemplu părțile unui film de pe DVD (.vob, .avi, .mp4) sau piese audio (.mp3, .m4a, .wav). Fișierele se pot și trage cu mouse-ul în listă.
2. Ordinea se stabilește în listă (Alt+F):
   - **Mută mai sus** (Alt+U sau Alt+Săgeată sus în listă);
   - **Mută mai jos** (Alt+J sau Alt+Săgeată jos în listă);
   - **Șterge din listă** (Alt+T sau Delete), care scoate fișierul doar din listă, nu de pe disc.

   După fiecare mutare se anunță poziția nouă, de exemplu „partea 3.vob mutat pe poziția 2 din 4”.
3. **Format final** (Alt+O):
   - **Format original, fără re-codare (implicit).** E rapid și fără pierderi de calitate. Fișierele trebuie să aibă aceleași codecuri și dimensiuni, cum sunt părțile aceluiași DVD. Dacă nu se potrivesc, aplicația spune ce fișier diferă și ce trebuie ales în loc.
   - **Orice format audio sau video.** Părțile se re-codează și sunt aduse la aceeași rezoluție, cadență și format audio, deci se pot lipi și surse diferite (.vob + .avi + .mp4). Se aplică rezoluția (Alt+Z), calitatea video (Alt+C) și bitrate-ul audio (Alt+B) alese. Părțile fără sunet primesc liniște.
4. **Folder destinație** (Alt+S) este implicit Descărcări; **Răsfoiește** (Alt+R) alege alt folder.
5. **Lipește** (Alt+L) pornește lipirea. **Oprește** (Alt+P) o anulează, iar **Închide** (Alt+N sau Escape) închide fereastra. Lista de fișiere se păstrează până la închiderea programului.

Fișierul lipit **păstrează numele original al primului fișier**, fără adaosuri: `Partea 1.vob` + `Partea 2.vob` devin `Partea 1.vob` în folderul de destinație. Un număr („Partea 1 (1).vob”) se adaugă doar dacă există deja un fișier cu același nume, iar suprascrierea nu e bifată, sau dacă rezultatul ar înlocui unul dintre fișierele sursă. În timpul lipirii, lista arată pentru fiecare parte „În așteptare”, „Se lipește” sau „Lipit”.

### Căutare

Pagina Căutare este a doua: Descărcare → Căutare → Conversie.

Ordinea la Tab: câmpul de căutare → **Caută** → **Rezultate** → (doar la eteatru.ro, TVR Plus, TRM și Radio România: **Categorii**) → Folder destinație → Răsfoiește → Pauză / Oprește redarea.

La trecerea pe pagină cu Ctrl+Tab (Ctrl+Shift+Tab, Ctrl+Page Down / Page Up sau meniul Fișier), focusul ajunge direct în controlul paginii noi, înainte ca pagina veche să fie ascunsă. Astfel, NVDA și JAWS nu mai apucă să spună „Desc...” (de la Descărcare) înainte de Căutare.

1. **Câmpul de căutare** (Alt+T): scrieți ce căutați și apăsați **Enter** (caută în modul ales; la pornirea programului, pe toate platformele odată) sau Tab până la Caută. Când rezultatele sunt gata, **focusul trece singur în lista Rezultate**, pe primul rezultat, în orice mod (toate platformele, o singură platformă sau YouTube, playlist-uri și canale). NVDA / JAWS citesc rezultatul, apoi numărul lor („4 rezultate.”). Dacă între timp ați trecut în altă parte a programului, sau ați început să scrieți alt termen, focusul nu se mută, iar anunțul amintește de Alt+Z. Dacă nu s-a găsit nimic, focusul rămâne în câmp. **Ctrl+Backspace** șterge cuvântul dinaintea cursorului. Funcționează și în câmpul de adrese și în câmpurile de folder. TextBox-ul din Windows Forms nu face asta singur, ci scrie un caracter invizibil. În câmp intră doar ce se tastează în el: dacă litera unei comenzi (de exemplu T din Alt+T sau litera unei opțiuni din meniul Caută) rămâne apăsată după ce focusul a ajuns aici, repetările ei nu se mai scriu. Scrierea obișnuită, tasta ținută apăsat în câmp și diacriticele nu sunt afectate.
2. **Caută** (Alt+A; buton cu meniu), imediat după câmp: Enter, Space sau clic deschide un meniu standard cu două opțiuni:
   - **Clipuri de pe orice platformă**, cu submeniul platformelor:
     - Toate platformele odată (YouTube, YouTube Music, SoundCloud, Dailymotion, PeerTube, Internet Archive, eteatru.ro, TVR Plus, TRM, Radio România), cu rezultatele alternate între platforme;
     - YouTube, doar clipuri;
     - YouTube, cele mai recente clipuri;
     - YouTube Music (music.youtube.com; tasta M în submeniu): piese, albume și playlist-uri, direct în rezultate. Întâi câteva albume (și single-uri / EP-uri), apoi câteva playlist-uri, apoi piesele. Coloana „Sursă” spune tipul: „YouTube Music” (piesă), „YouTube Music, album”, „YouTube Music, playlist”; la „Canal / autor” apare artistul sau autorul playlist-ului. Vezi mai jos „YouTube Music”.
     - SoundCloud;
     - Dailymotion;
     - PeerTube (toate serverele publice, prin Sepia Search);
     - Internet Archive (archive.org);
     - eteatru.ro (teatru radiofonic; tasta E în submeniu). Rezultatele sunt spectacole: Titlu, autorul în coloana „Canal / autor”, Sursă „eteatru.ro”. Site-ul nu publică durata în căutare, așa că această coloană rămâne goală.
     - TVR Plus (tvrplus.ro; tasta V în submeniu): emisiuni, filme, teatru TV și canale în direct. Redarea cere un cont gratuit. Vezi secțiunea „TVR Plus”.
     - TRM (Teleradio-Moldova; tasta O în submeniu): Moldova 1, Moldova 2 și posturile Radio Moldova în direct, plus emisiunile lor. Fără cont. Vezi secțiunea „TRM”;
     - Radio România (tasta N în submeniu): toate posturile Radio România în direct, programul lor și emisiunile cu episoade. Fără cont. Vezi secțiunea „Radio România”.
   - **YouTube, playlist-uri și canale**: întâi canalele, apoi playlist-urile, apoi clipurile.

   Imediat după alegere, focusul trece în câmpul de căutare. Numele câmpului spune modul ales, de exemplu „Caută clipuri pe orice platformă” sau „Caută pe YouTube (clipuri, playlist-uri și canale)”. Se aude și un anunț scurt, de exemplu „Mod ales: SoundCloud”. Dacă termenul era deja scris, căutarea pornește imediat. Modul ales rămâne până la închiderea programului. **La fiecare pornire, pagina Căutare începe de la zero, cu „Toate platformele odată”.**
3. **Rezultate** (Alt+Z): o listă cu coloanele Titlu, Canal / autor, Durată, Sursă (de exemplu „YouTube, clip”, „YouTube, playlist”, „YouTube, canal”, „Dailymotion”) și Stare. Săgețile parcurg rezultatele **fără să pornească redarea**.
4. **Fără număr limită de rezultate.** Lista „Număr de rezultate” nu mai există. Primele rezultate apar în 1–2 secunde, iar focusul trece pe ele („20 rezultate, se mai încarcă.”). Restul se adaugă singur la sfârșitul listei, fără să mute focusul și fără să recitească rândul curent; la final se aude „Căutare încheiată: 620 rezultate.”. Puteți reda sau descărca imediat; dacă deschideți un album sau un playlist, căutarea continuă, iar la revenirea cu Escape lista este completă.
   - Căutarea se oprește când platforma nu mai are rezultate. Există o singură oprire de siguranță, la 1000 de rezultate pe platformă, pentru SoundCloud, PeerTube și Internet Archive, care altfel ar trimite mii de potriviri tot mai îndepărtate (YouTube și Dailymotion se opresc de obicei singure înainte). eteatru.ro, TVR Plus, TRM și Radio România dau toate rezultatele odată.
   - **YouTube și YouTube Music** blochează conexiunile cu prea multe cereri, deci de la ele se cer întâi 100 de rezultate, iar următoarele singure, când ajungeți la ultimele 15 din listă („Încă 200 rezultate.”).
   - La „YouTube, playlist-uri și canale” și la YouTube Music, înaintea clipurilor apar întâi câte 20 de canale / albume și 20 de playlist-uri.
   - Albumele, playlist-urile și canalele se deschid întregi. La cele lungi se aude din când în când câte clipuri s-au citit.
5. **Categorii eteatru.ro** (Alt+G), după Rezultate. Vizibil și accesibil **doar când sursa aleasă este eteatru.ro** (la TVR Plus, TRM și Radio România, în același loc apar „Categorii TVR Plus”, „Categorii TRM”, respectiv „Categorii Radio România”). La orice altă sursă (Toate platformele odată, altă platformă, YouTube, playlist-uri și canale) este ascuns complet: nu apare la Tab, iar Alt+G nu face nimic.
   - Este un arbore cu tot catalogul site-ului, încărcat automat la alegerea sursei eteatru.ro, deci nu trebuie să căutați nimic. Câmpul de căutare rămâne activ pentru o piesă anume.
   - Primul nivel: **Spectacole** și **Povești**, ca în meniul site-ului. Al doilea nivel: „Toate spectacolele” (sau „Toate poveștile”, alfabetic), apoi categoriile, de exemplu „Comedii, 45 spectacole”, „Drama”, „Seriale”, „Spectacole pentru Bacalaureat”, „Legende Românești”, „Poveşti Europene”. Al treilea nivel: spectacolele, ca „Titlu, de Autor”.
   - Catalogul se citește de pe site **o singură dată, la pornirea programului**, în fundal, oricare ar fi sursa aleasă. Nu se mai reîmprospătează periodic. Se citesc paginile „Spectacole”, „Povești” și prima pagină, plus pagina întreagă a fiecărei categorii. Durează câteva secunde, timp în care arborele arată „Se încarcă categoriile eteatru.ro...”. Spectacolele retrase de pe site (pagina lor trimite la prima pagină, de exemplu cele de sezon) se verifică și nu apar. Dacă la pornire nu era internet, catalogul se citește la prima alegere a sursei eteatru.ro.
   - **Anunțul verificării catalogului (la fiecare pornire).** Programul păstrează lista spectacolelor de la pornirea anterioară, în fișierul `date\eteatru_catalog.txt`. După ce catalogul se citește de pe site, se spune obligatoriu, o singură dată pentru acea pornire, unul dintre mesaje: „Catalog actualizat: N spectacole noi.” (sau „un spectacol nou”), ori „Catalog verificat: nu au apărut spectacole noi.”. Al doilea mesaj se spune și la prima pornire, când nu există încă o listă cu care să se compare. Mesajul se aude **doar pe pagina Căutare, cu sursa eteatru.ro**: imediat, dacă sunteți deja acolo când se termină verificarea, altfel la intrarea pe pagină, la alegerea sursei din meniul Caută sau la revenirea din fereastra de redare. Pe alte pagini, pe alte surse sau pe „Toate platformele odată” nu se aude. Nu există verificări periodice: catalogul se citește doar la pornire. Lista nouă se salvează abia după anunț.
   - **Săgeată sus / jos** parcurg, **Săgeată dreapta** intră într-o categorie, **Săgeată stânga** sau **Escape** revin la categoria de deasupra (Backspace nu mai are rol de revenire). Enter pe o categorie o deschide sau o închide.
   - **Enter** pe un spectacol (sau tasta Aplicații, Shift+F10, clic dreapta) deschide **același meniu ca în Rezultate**, cu **„Redare” deja selectat** (Enter, apoi încă un Enter pornește redarea): Redare, Descărcare cu format, Copiază adresa, Deschide în browser. Dublu-clic pornește redarea. Lista de redare este categoria spectacolului (toată categoria). N (sau sfârșitul spectacolului) trece, după părțile spectacolului curent, la un spectacol **ales la întâmplare din aceeași categorie**, fără spectacolele deja ascultate (vezi „Clipul următor”). La închiderea ferestrei de redare, focusul revine în arbore. La descărcare se aud la fel doar procentele.
6. **YouTube Music, albume și playlist-uri.** Enter (sau tasta Aplicații, Shift+F10) deschide meniul, cu „Redare” selectată, ca la piese:
   - **Redare** (deci Enter, apoi încă un Enter): deschide piesele albumului sau ale playlist-ului în listă și pornește redarea primei piese.
   - **Deschide clipurile (playlist sau canal)**: încarcă piesele în listă (Sursă: „Album: …” sau „Playlist: …”); **Escape** sau butonul „← Înapoi” revin la rezultate.
   - **Descărcare cu format** (Audio / Video, cu formatul și calitatea sau rezoluția): descarcă **toate** piesele, cu aceleași anunțuri (doar procentele), iar focusul rămâne în listă. Piesele se salvează într-un subfolder cu **numele original** al albumului sau al playlist-ului (de exemplu `Yalla (Remixes)`, nu „Album - Yalla (Remixes)”, cum l-ar numi yt-dlp).

   Piesele YouTube Music se redau ca la YouTube, dar **doar cu sunet**: imaginea nu se descarcă și nu se decodează, iar **comenzile O (traducere, OCR) și F (ecran complet) nu există deloc**: tastele nu fac nimic și nu anunță nimic, iar opțiunile lipsesc din meniu și din bară (la fel la eteatru.ro, la Radio România și la radioul TRM). Pornesc mai repede decât clipurile YouTube (vezi „Pornire mai rapidă” la fereastra de redare). P / N, R, descărcarea și anunțurile sunt la fel ca la celelalte platforme. Exemplu verificat: căutarea „inna” a adus 4 albume, 4 playlist-uri și piese; Enter, Enter pe albumul „Caliente” a pornit piesa, iar EP-ul „Yalla (Remixes)” s-a descărcat ca MP3, toate cele 5 piese, în folderul `Yalla (Remixes)`.
7. **Enter pe un playlist sau pe un canal YouTube** îi încarcă clipurile în aceeași listă (Sursă: „Playlist: …” sau „Canal: …”). La fel, Enter pe o emisiune TVR Plus, TRM sau Radio România cu episoade îi arată episoadele (Sursă: „Emisiune: …”). **Escape** revine la rezultatele anterioare (Backspace nu mai are rol de revenire, pe nicio platformă). Dacă un canal nu are fila „Videoclipuri” (de exemplu canalele de muzică), se încearcă lista încărcărilor, apoi playlist-urile canalului.
8. **Enter** pe un clip (sau tasta Aplicații, ori Shift+F10 pe orice rezultat) deschide un meniu standard, care se parcurge cu săgețile și se închide cu Escape.

   **„Redare” este selectată automat** când meniul se deschide de la tastatură, pe orice platformă și în orice mod de căutare. NVDA / JAWS citesc imediat „Redare”, deci nu mai e nevoie de Săgeată jos: **Enter, apoi încă un Enter** pornește redarea. Nimic nu pornește singur la deschiderea meniului. Pentru celelalte opțiuni, săgețile funcționează ca până acum. Pe un playlist sau canal YouTube, Enter îi deschide în continuare clipurile (pe un album sau playlist YouTube Music, Enter deschide meniul); tasta Aplicații sau Shift+F10 deschid meniul, cu „Redare” selectată (Enter deschide clipurile și pornește primul). Cu clic dreapta, meniul apare fără selecție, ca până acum.

   Opțiunile meniului:
   - **Redare:** se deschide și se activează singură **fereastra de redare**, cu imaginea clipului (cel mult 480p) și sunetul. Pe un playlist sau canal, Redare îi deschide clipurile și pornește primul. Vezi mai jos tastele ferestrei.
   - **Deschide clipurile (playlist sau canal)**: același lucru ca Enter pe un playlist sau canal.
   - **Descărcare cu format** (nu există la TVR Plus și TRM; la Radio România, doar la episoadele la care și site-ul are butonul „Descarcă”), cu două submeniuri:
     - **Audio**: MP3, M4A, AAC, OPUS, OGG, WAV sau FLAC, cu calitatea aleasă dintr-un submeniu: „Cea mai bună disponibilă”, „320 KBPS”, „256 KBPS”, „192 KBPS”, „128 KBPS” (fără număr de ordine în față).
     - **Video**: MP4, MKV, WEBM, MOV, AVI, FLV sau Format original, cu rezoluția aleasă dintr-un submeniu: „Cea mai bună disponibilă”, „2160P (4K)”, „1440P”, „1080P (Full HD)”, „720P (HD)”, „480P”, „360P”.

     La un album, playlist sau canal se descarcă toate clipurile, într-un subfolder cu numele listei. La albumele cu lista oficială găsită, fișierele se numerotează ca pe copertă („01 - Titlu”); altfel rămân fără număr.
   - **Copiază adresa** și **Deschide în browser**.

**Anunțurile la „Descărcare cu format”.** Indiferent de format (Audio sau Video), de platformă și dacă descărcați un clip sau un playlist sau canal, programul spune la început „Începe descărcarea.”. Apoi spune doar procentele descărcării, fără numele fișierului. La formatele care se transformă (MP3, M4A, AAC, OPUS, OGG, WAV, FLAC, AVI, FLV), spune o singură dată „Se transformă...”, tot fără numele fișierului, apoi doar procentele transformării. La un playlist, procentele pornesc din nou la fiecare clip. Cât timp focusul stă pe rândul care se descarcă, coloana „Stare” a acelui rând nu se mai schimbă în timpul descărcării și al transformării. Orice schimbare a rândului cu focus face NVDA/JAWS să-l recitească întreg, cu titlul și autorul, așa că se aud doar procentele. Rezultatul final („Descărcat” sau eroarea) se scrie în rând la sfârșit, iar celelalte rânduri se actualizează normal. La final se aude „Descărcare încheiată. Reușite: …”, iar dacă apare o eroare, se anunță eroarea. Pe pagina Descărcare, anunțurile rămân cele descrise acolo.

Descărcările din căutare se salvează implicit în Descărcări; **Răsfoiește** (Alt+R) alege alt folder. Progresul apare în coloana Stare a rezultatului, iar focusul rămâne în listă.

**Anunțuri de progres.** Pe pagina Căutare, la descărcări se aud aceleași procente ca în restul programului (de exemplu „3 la sută”, „17 la sută”, „42 la sută”), dacă în Setări sunt bifate Anunțuri de progres. **La redare, pe toate platformele**, dacă în Setări este bifată Numerotare redare (implicit da), se aud „Se pregătește...”, procentele din 10 în 10 („10 la sută” ... „90 la sută”) până când clipul pornește, apoi „Se redă: titlul”; la fel la P / N și la trecerea automată la clipul următor. Procentele sunt estimate după timpul obișnuit de pregătire, deci la un clip care pornește repede nu se aud toate. Debifată, redarea pornește în liniște. Pauza, oprirea și repetarea clipului nu se anunță. Starea se vede în câmpul „Starea redării” și se poate citi oricând la cerere, iar T spune timpul. Se anunță doar erorile care împiedică redarea și sfârșitul listei. Titlul ferestrei de redare îl citește cititorul de ecran însuși, când fereastra se deschide.

#### Fereastra de redare

Se deschide și primește focusul singură la Redare. Conține imaginea clipului și un singur rând cu focus, „Starea redării” (titlul, timpul, clipul „N din M”, volumul). NVDA / JAWS îl citesc la primirea focusului (și cu NVDA+Tab / Insert+Tab). Nu este un câmp de text: într-un câmp de text, cititoarele de ecran citesc singure rândul la fiecare săgeată (deci titlul și timpul la volum, sau un caracter la derulare). Acum la săgeți se aude doar anunțul programului. Nu există glisoare sau alte controale la Tab. Tastele funcționează direct:

| Tastă | Acțiune |
|---|---|
| Space | pauză / continuare |
| Săgeată stânga / dreapta | înapoi / înainte 5 secunde (cu Ctrl: un minut); se anunță poziția, de exemplu „Înainte: 0:15 din 2:51”. Canalele și posturile în direct (TVR Plus, TRM, Radio România) nu se pot derula. |
| Săgeată sus / jos | volum mai tare / mai încet, din 10 în 10% (volumul se păstrează). Se anunță doar procentele, de exemplu „70 la sută”, fără titlu sau timp. |
| P / N | clipul anterior / clipul următor, ales aleatoriu dintr-un amestec (vezi mai jos) |
| T | spune timpul curent |
| R | repetarea clipului, pornită / oprită („Repetare pornită” / „Repetare oprită”) |
| F | ecran complet (pornit / oprit); rămâne așa și la clipul următor. **Nu există la YouTube Music, la eteatru.ro, la Radio România și la radioul TRM** (doar sunet): tasta F nu face nimic și nu anunță nimic, opțiunea lipsește din meniul de clic dreapta, butonul lipsește din bară, dublu-clicul nu face nimic, iar descrierea câmpului „Starea redării” nu mai pomenește F. Dacă ecranul complet era pornit de la un clip anterior, fereastra revine singură la normal când începe o piesă YouTube Music sau un spectacol eteatru.ro. |
| O | traducere în limba programului, pornit / oprit: subtitrările clipului sau, dacă nu are, textul de pe imagine (OCR). **Nu există la YouTube Music, la SoundCloud, la eteatru.ro, la Radio România și la radioul TRM:** tasta O nu face nimic și nu anunță nimic, „Traducere în română” lipsește din meniul de clic dreapta, butonul „Traducere (O)” lipsește din bară, iar descrierea câmpului „Starea redării” nu mai pomenește O. O traducere pornită la un clip YouTube rămâne pornită pentru următoarele clipuri cu imagine, dar nu rulează la YouTube Music, SoundCloud și eteatru.ro. |
| Escape (sau Alt+F4) | oprește redarea și închide fereastra; focusul revine în lista de rezultate (sau în arborele de categorii, dacă redarea a pornit de acolo) |

Cum funcționează: yt-dlp găsește fluxurile clipului (la TVR Plus, adresa vine de la site, cu contul dumneavoastră; la TRM, din pagina canalului sau a episodului; la Radio România, fluxul postului sau fișierul episodului), iar un ffmpeg decodează sunetul (redat prin waveOut). Alt ffmpeg decodează imaginea (640 × 360, 25 de cadre pe secundă), sincronizată după sunet. La YouTube, care nu permite citirea directă a fluxurilor, yt-dlp le descarcă în paralel în fișiere temporare, iar redarea începe înainte de terminarea descărcării. Fișierele temporare se șterg la oprire, la clipul următor și la pornirea programului. Un clip YouTube pornește în aproximativ 10–15 secunde (analiza yt-dlp), iar unul de pe celelalte platforme în câteva secunde. Clipurile fără imagine (de exemplu SoundCloud) se redau doar cu sunet.

**Pornire mai rapidă la YouTube Music și eteatru.ro.**
- **YouTube Music:** doar sunetul se descarcă (fără imagine). Se folosește întâi clientul YouTube „tv_simply”, care dă fluxul fără pauza de 5 secunde cerută de varianta obișnuită, iar ffmpeg citește fișierul pe măsură ce se descarcă (`-seekable 0`), fără să aștepte terminarea lui. Varianta obișnuită pornește doar dacă tv_simply eșuează (de exemplu cu un yt-dlp mai vechi) sau nu aduce date în 7 secunde. Atunci rămâne descărcarea care aduce prima date. Cele două nu pornesc deodată, pentru că se încetinesc reciproc. Măsurat pe aceeași piesă: aproximativ 7 secunde, față de 10,5–13 secunde înainte.
- **eteatru.ro:** părțile spectacolelor sunt fișiere MP3 directe, deci nu mai trec prin analiza yt-dlp (aproximativ 2,7 secunde câștigate). ffmpeg le citește direct, iar durata vine de la ffprobe (sub o secundă). Spectacolul pornește în aproximativ 2,5 secunde de la Redare (înainte, aproximativ 4 secunde). Derularea, durata și „din ...” funcționează ca înainte.

**Traducere în limba programului (tasta O).** Limba este cea aleasă în Setări, fila Schimbare limbă: cu programul în română se traduce în română, cu programul în greacă, în greacă. În sârbă, traducerea apare cu litere latine, ca programul. Exemplele de mai jos sunt pentru română. Pentru seriale, documentare sau orice clip cu subtitrări ori texte pe ecran. Textul tradus apare sus pe imagine și este citit de NVDA/JAWS. A doua apăsare pe O oprește traducerea („Traducere oprită”). Traducerea rămâne pornită și la clipul următor (P / N).

1. **Subtitrările clipului (prima variantă).** Multe clipuri, mai ales pe YouTube, au subtitrarea separat de imagine (butonul CC), deci nu se vede în imagine. La O, programul află printr-o singură interogare yt-dlp (aproximativ 6 secunde) ce subtitrări are clipul. Le alege în ordinea: subtitrarea scrisă de autor în limba programului, în engleză sau în altă limbă, apoi subtitrarea automată în limba originală a clipului (de exemplu documentarele fără CC). Fișierul se descarcă direct (json3 la YouTube, VTT sau SRT în rest). Dacă serverul refuză temporar (HTTP 429), încearcă din nou de 3 ori. Dacă tot nu reușește, se anunță motivul („Subtitrarea nu s-a putut descărca acum: ...”) și se trece pe OCR; O apăsat de două ori încearcă din nou. Rezultatul se notează și în jurnal (Ajutor → Salvează jurnalul). Se anunță ce s-a găsit, de exemplu „Subtitrare în engleză, tradusă în română.”. Rândurile se traduc pe loturi, începând cu cele de la poziția curentă; primele sunt gata în câteva secunde. Apoi fiecare rând se afișează și se citește exact când apare în clip, inclusiv după derulare. Varianta tradusă automat de YouTube nu se folosește, pentru că YouTube o refuză des („HTTP 429”).
   Fiecare rând nou se trimite la NVDA/JAWS ca anunț important (UI Automation, „ImportantMostRecent”), din câmpul „Starea redării”, care are focusul. Așa se citește imediat, fără să mute focusul, și în timpul redării, și după reluarea din pauză. Un rând nou întrerupe citirea celui vechi, ca vocea să rămână sincronizată cu clipul. După o derulare se citește rândul de la noua poziție.

   Detaliu tehnic, important pentru citirea în timp real:
   - Verificările de subtitrare și OCR nu folosesc timerul Windows Forms (WM_TIMER). Windows trimite acel mesaj doar când firul interfeței e liber, iar în timpul redării e ocupat cu cadrele, așa că rândurile ar ajunge abia la pauză. Verificările pornesc dintr-un timer de fundal, care trimite fiecare pas pe firul interfeței cu BeginInvoke.
   - Imaginea se desenează cu GDI (StretchDIBits), nu cu GDI+. Pe ecran complet, GDI+ avea nevoie de aproximativ 220 ms pentru un cadru și bloca firul interfeței. Cu GDI durează 13–37 ms, iar firul interfeței rămâne liber cel puțin jumătate din timp.
2. **OCR pe imagine (dacă clipul nu are subtitrări; la TVR Plus și TRM, direct).** Se anunță „Clipul nu are subtitrări. Se citește și se traduce textul de pe imagine (OCR).”, iar la TVR Plus și TRM doar „Se citește textul de pe imagine.”. Un text format doar din cifre (un an, un scor) se citește ca „Text pe imagine: …”, fără traducere.

Despre OCR: cât timp este pornit, programul ia cam la fiecare 1,5 secunde cadrul curent, îl mărește de 3 ori și recunoaște textul cu motorul OCR inclus în Windows 10/11 (Windows.Media.Ocr). Textul nou se traduce în limba programului prin Google Translate, deci e nevoie de internet. Traducerea apare sus pe imagine, cu galben pe fond închis, pentru cei care văd, și este citită de NVDA/JAWS („Traducere: ...”). Un text care rămâne pe ecran nu se repetă. Dacă e deja în limba programului, se citește așa cum e. Fără internet, se afișează și se citește textul netradus. Nu se adaugă niciun control la Tab. Recunoașterea folosește limbile Windows care au OCR; alte limbi se adaugă din Setări Windows → Oră și limbă → Limbă. Motorul se încarcă la rulare, prin reflecție, așa că programul se compilează în continuare doar cu csc.exe, fără Windows SDK.

**Clipul următor și sugestiile „Up next” (N și automat la sfârșit).** La sfârșitul unui clip, redarea continuă singură, fără să apăsați N. N, butonul „Clipul următor” din bară și meniul de clic dreapta fac același lucru:

- **Bula aceluiași artist și a aceleiași teme se sparge, pe toate platformele** (YouTube, YouTube Music, playlist-uri și canale, SoundCloud, Dailymotion, PeerTube, Internet Archive, eteatru.ro; la TVR Plus, TRM și Radio România, vezi excepțiile de mai jos). Chiar dacă ați căutat un artist, o trupă, un autor sau o temă anume, clipul următor vine dintr-un amestec aleatoriu de:
  - **sugestii „altceva”**, încărcate în fundal de la pornirea clipului: două căutări pe aceeași platformă, după genuri și teme alese la întâmplare dintr-o listă variată (jazz, blues, reggae, country, gospel, muzică clasică, muzică populară românească, rock românesc, bossa nova, k-pop, coloane sonore etc.), diferite de tema căutată și de artistul curent. Au șanse duble. La eteatru.ro: spectacole luate la întâmplare din tot catalogul;
  - sugestiile platformei pentru clipul curent („Up next”, recomandări), doar cele de la alți artiști și din afara temei. Rezultatele căutării, playlist-ul sau canalul din care ați pornit **nu** se folosesc, pentru că ele sunt chiar bula (căutarea YouTube adaugă și potriviri aproximative, de exemplu „Inana” la „Inna”).
- **Filtrul:** se scot candidații deja redați (același link sau aceeași piesă de pe alt canal; titlul se compară fără paranteze, de exemplu fără „(Official Video)”), cei ai artistului / canalului / autorului clipului curent și ai ultimelor 6 clipuri (artistul se află din titlu, „Artist - Piesă”, sau din canal, fără „- Topic”, „VEVO”, „Official”), cei care îl pomenesc în titlu și cei care conțin cuvintele temei căutate (de exemplu „manele” la căutarea „manele 2025”; nu contează cuvinte ca „muzică”, „official”, „live”, „mix” sau numerele). Doar dacă nu rămâne nimic, se renunță la filtrul de artist și temă, dar tot fără repetări. Excepții: repetarea pornită cu R reia clipul curent, iar părțile unui spectacol eteatru.ro se ascultă în ordine. Exemplu verificat: după „INNA - Morenito”, N a ales pe rând gospel, country și reggae.
- **Excepție, albumele, playlist-urile și canalele** (toate platformele, inclusiv YouTube Music și „YouTube, playlist-uri și canale”, fără eteatru.ro): când redarea pornește dintr-un album, playlist sau canal deschis (sau direct cu Redare pe el), N și sfârșitul clipului trec la elementul următor **în ordinea exactă din listă**, până la ultimul. Abia după ultimul element (sau la N pe ultimul) urmează amestecul aleatoriu din afara bulei, fără repetări. Un clip pornit direct din rezultatele căutării trece imediat la amestec. Exemple verificate: EP-ul YouTube Music „Yalla (Remixes)” s-a redat în ordine, iar după ultima piesă N a ales „Muzică populară românească de petrecere”; un playlist YouTube de muzică clasică s-a redat în ordine (Pachelbel, Bach, Beethoven).
- **Excepție, părțile unui spectacol eteatru.ro:** se ascultă în ordine (Partea 1, apoi Partea 2...). Abia după ultima parte urmează amestecul.
- **Excepție, categoriile eteatru.ro** (redare pornită din arborele „Categorii eteatru.ro”, oricare categorie sau subcategorie, de exemplu „Toate poveștile”): după părțile spectacolului curent, următorul spectacol se alege **la întâmplare doar din categoria aleasă**, fără spectacolele deja ascultate în sesiune (cu R pornit se repetă spectacolul curent). Când s-au ascultat toate, se anunță „Ați ascultat toate spectacolele din această categorie.”. Exemplu verificat: în „Premiere 2026” (10 spectacole), după „1928. Generația Hertz”, N a ales pe rând „Cu capu-n nori”, „Raiul pe pământ”, „Vinovații” și „Alexandru Baltaga”, toate din categorie, fără repetări.
- **Excepție, TVR Plus:** episoadele unei emisiuni și canalele în direct merg în ordinea de pe site. Din arborele „Categorii TVR Plus”, după emisiunea curentă urmează alta, la întâmplare, din aceeași categorie. Altfel, urmează filme, teatru și concerte la întâmplare din catalogul TVR Plus.
- **Excepție, TRM:** la fel, episoadele și canalele în direct merg în ordinea de pe site, iar din arborele „Categorii TRM” urmează altă emisiune din aceeași categorie. Altfel, urmează alte emisiuni TRM la întâmplare, de la episodul cel mai nou: radio după radio, televiziune după televiziune.
- **Excepție, Radio România:** episoadele merg în ordinea de pe site, iar posturile în ordinea din grupul lor. Din arborele „Categorii Radio România” urmează altă emisiune din aceeași categorie; altfel, alte emisiuni Radio România la întâmplare, de la episodul cel mai nou.
- **Sugestiile** se încarcă în fundal, fără anunțuri, chiar de la pornirea fiecărui clip. La YouTube și YouTube Music, aceleași sugestii se folosesc pentru mai multe clipuri la rând, iar într-un album sau playlist se cer abia la ultimul element, ca să plece mai puține cereri.
- **Lista de redare:** clipul ales se pune imediat după cel curent, deci P revine la clipul de dinainte.
- **Trecerea la clipul următor** nu anunță nimic; se aude direct clipul. Se spune doar dacă nu mai există un clip următor sau dacă acesta nu poate fi redat.

Sursa sugestiilor, pe platforme:

| Platformă | Sugestii |
|---|---|
| YouTube Music | lista „Up next” a piesei de pe YouTube, deschisă tot pe YouTube Music (doar sunet); sugestiile „altceva” sunt căutări YouTube Music după alte genuri |
| YouTube | lista „Up next” din pagina clipului. Lista „Mix” nu se mai poate citi („This playlist type is unviewable”), iar yt-dlp nu mai oferă clipurile asemănătoare. Dacă pagina nu se poate citi, se face o căutare YouTube după titlu. |
| SoundCloud | recomandările piesei (`/recommended`, prin yt-dlp) |
| Dailymotion | clipurile asemănătoare din API-ul public (`/video/ID/related`) |
| PeerTube, Internet Archive | o căutare pe aceeași platformă, după primele cuvinte din titlu |
| TVR Plus | episoadele emisiunii, respectiv canalele în direct, în ordinea de pe site; din categoriile arborelui: apoi altă emisiune la întâmplare din aceeași categorie. Altfel: filme, teatru și concerte la întâmplare din catalogul TVR Plus. Un canal în direct întrerupt nu trece singur la alt canal. |
| TRM | episoadele emisiunii, respectiv canalele sau posturile în direct, în ordinea de pe site; din categoriile arborelui: apoi altă emisiune la întâmplare din aceeași categorie. Altfel: alte emisiuni TRM la întâmplare (radio sau televiziune, ca emisiunea curentă). O transmisiune în direct întreruptă nu trece singură la alta. |
| Radio România | episoadele emisiunii, respectiv posturile din același grup; apoi altă emisiune la întâmplare (din arbore: din aceeași categorie). Un post întrerupt nu trece singur la altul. |
| eteatru.ro | întâi părțile spectacolului, în ordine; din categoriile arborelui: un spectacol la întâmplare din aceeași categorie. Altfel, un amestec: spectacolele propuse pe pagina spectacolului și spectacole luate la întâmplare din tot catalogul, fără autorul curent și fără autorii ultimelor spectacole. Un spectacol retras de pe site se sare singur. |

**Repetarea (tasta R).** Spune „Repetare pornită” sau „Repetare oprită” și se găsește și în meniul de clic dreapta de pe imagine („Repetare”, bifat cât e pornită). Cât timp e pornită, la sfârșit clipul pornește din nou de la început, în loc să treacă la următorul. Câmpul „Starea redării” arată „Repetare.”. Repetarea se oprește la R, la trecerea la alt clip (P / N) sau la închiderea ferestrei de redare.

Pauza și oprirea se pot face și cu butoanele de pe pagină, „Pauză sau continuare” (Alt+U) și „Oprește redarea” (Alt+O), sau din meniul Fișier. Scurtăturile Ctrl+P și Ctrl+Shift+P nu mai există.

**Istoricul căutărilor se șterge la ieșire.** La închiderea programului se șterg termenul căutat, rezultatele, playlist-urile și canalele deschise, lista de redare și toate liniile despre căutări din jurnal. Programul nu scrie căutările pe disc; de pe pagina Căutare, în `setari.ini` rămân doar folderul de destinație, volumul redării și opțiunile înregistrării (formatul, calitatea, rezoluția). Platforma aleasă nu se păstrează: la pornire, căutarea începe cu „Toate platformele odată”.

Bilibili, Niconico, Google Video și Yahoo au și ele căutare în yt-dlp. La test, însă, n-au dat rezultate sau au refuzat cererile, așa că nu sunt în listă.

### Sunete

| Moment | Sunet |
|---|---|
| Apare fereastra programului | harpă, 1,6 secunde |
| Programul s-a închis complet | harpă, 2,8 secunde, până la capăt |
| Începe o descărcare, o conversie sau o lipire | cutiuță muzicală mecanică: frază urcătoare, ~3 secunde (`inceput`) |
| Operația s-a terminat (măcar un element reușit) | cutiuță muzicală mecanică: acord cald, ~2 secunde (`gata`) |
| Operația a eșuat complet | două note grave, coborâtoare (`eroare`) |

**Sunetul de închidere** se aude numai la închiderea reală. Alt+F4 sau Ieșire nu îl pornesc: dacă rulează o operație ori o înregistrare este nesalvată, programul întreabă întâi, iar dacă renunțați la închidere nu se aude nimic. Se aude abia după ce s-a încheiat și procesul programului, la aproximativ 0,7 secunde. Pentru că un program încheiat nu mai poate reda nimic, la ieșire pornește o copie a lui, fără fereastră (`--sunet-inchidere`), care îi așteaptă închiderea, face o scurtă pauză, redă sunetul și se închide singură, în total cam 4 secunde. Dacă programul nu se închide în 20 de secunde, sunetul nu se mai aude. Cu bifa sunetului scoasă, copia nu pornește.

La oprirea manuală nu se aude niciun sunet de final. În Setări (Ctrl+virgulă) sunt trei opțiuni pentru sunete:

- bifa **Sunete la începutul și la sfârșitul operațiilor** le activează sau le dezactivează pe cele de la descărcare, conversie, lipire și înregistrare;
- bifa **Sunete la deschiderea și închiderea programului** le activează sau le dezactivează pe cele de harpă;
- butonul **Ascultă sunetele** redă câte o probă din fiecare.

Harpa și cutiuța muzicală sunt incluse în exe (`src\sunete`), iar sunetul de eroare este generat de program. Cutiuța este compusă din note reale, înregistrate de Luisalvaz (vezi secțiunea 14). La oprirea Windows, la repornirea după o actualizare și la repornirea pentru schimbarea limbii, sunetul de închidere nu se aude. Le puteți înlocui cu fișiere proprii puse în `date\sunete\`, cu numele `deschidere.wav`, `inchidere.wav`, `inceput.wav`, `gata.wav` și `eroare.wav`; fișierele noi se încarcă la următoarea pornire a programului.

## 8. Platforme de pe care se poate descărca

yt-dlp suportă peste 1.700 de site-uri. Câteva dintre cele mai folosite:

- **Video:** YouTube (inclusiv YouTube Music și Shorts), Vimeo, Dailymotion, Facebook, Instagram, TikTok, X / Twitter, Reddit, Twitch (înregistrări și clipuri), Kick, Rumble, Odysee, PeerTube, Bilibili, VK, Pinterest, Tumblr, Imgur, 9gag, Bluesky, LinkedIn, TED, Khan Academy, Vevo.
- **Audio:** SoundCloud, Bandcamp, Mixcloud, Audiomack, Apple Podcasts, iHeartRadio.
- **Televiziuni și arhive:** BBC iPlayer, ARTE, ZDF, Internet Archive (archive.org).

Lista completă, pentru versiunea instalată:

```bash
date\instrumente\yt-dlp.exe --list-extractors
```

Câteva limite de reținut:

- Nu se pot descărca serviciile cu protecție DRM: Netflix, Spotify, Deezer, Disney+ și altele similare.
- Conținutul privat sau care cere autentificare (Facebook sau Instagram privat, cursuri plătite) nu funcționează. Programul nu folosește conturile sau cookie-urile din browser. Singurul cont din program este cel TVR Plus, doar pentru vizionare.
- Pentru site-urile fără suport dedicat, yt-dlp încearcă un extractor generic, care găsește uneori videoclipul inclus în pagină.

### Site-uri cu suport propriu în program: eteatru.ro, TVR Plus, TRM și Radio România

Unele site-uri nu sunt cunoscute de yt-dlp. Pentru ele, programul are un strat propriu, `src\SiteSupport.cs`, care citește pagina înaintea lui yt-dlp. La eteatru.ro funcționează astfel (pentru TVR Plus, TRM și Radio România, vezi secțiunile lor):

- Fiecare site are un „handler” (interfața `ISiteHandler`): primește adresa și întoarce titlul paginii și adresele directe ale fișierelor.
- yt-dlp descarcă apoi aceste fișiere ca de obicei, cu formatul, calitatea, folderul și anunțurile alese.
- **Pentru un site nou:** se adaugă o clasă care implementează `ISiteHandler` și se trece în lista `SiteSupport.Handlers`. Adresele altor site-uri nu trec prin acest strat, deci se comportă exact ca înainte.

**eteatru.ro** (teatrul radiofonic al Radio România) funcționează astfel:

- **De ce are nevoie de suport propriu:** yt-dlp răspunde „Unsupported URL” pentru paginile site-ului.
- **Ce adresă lipiți:** pagina unui spectacol, de forma `https://eteatru.ro/spectacole/titlu-idNNN.html`, în caseta de adrese din pagina Descărcare. Merge și în lista de adrese, alături de linkuri de pe alte site-uri.
- **Ce găsește programul pe pagină:** înregistrările sunt fișiere MP3 directe, cu titlul lor, și se descarcă fără cont.
- **Numele fișierului** are forma „Titlu de Autor”, cu titlul și autorul complet de pe pagina spectacolului, de exemplu `Legenda Dunării de Alexandru Mitru.mp3`. Eticheta butonului de redare de pe site e uneori prescurtată și fără diacritice („Legenda Dunarii de Al Mitru”), așa că nu se folosește. În metadate, titlul este „Legenda Dunării”, iar artistul „Alexandru Mitru”.
- **Trailerele** se sar, dacă pagina are și altceva.
- **Un spectacol în mai multe părți** se descarcă integral, câte un fișier pe parte, într-un subfolder cu numele spectacolului. Exemplu: „Trilogia Labdacizilor” dă `Trilogia Labdacizilor de Sofocle\Oedip rege.mp3`, `Oedip la Colonos.mp3` și `Antigona.mp3`. Se anunță „N părți de descărcat”, iar apoi fiecare parte („Partea 2 din 3: ...”).
- **Formatul:** originalul este MP3. Cu „Doar audio” se poate converti în orice alt format audio, cu anunțurile obișnuite („Se transformă...” și procentele).
- **Calitatea MP3 (de exemplu 320 kbps):** fișierele de pe site sunt deja MP3, de aproximativ 137–192 kbps, în funcție de spectacol. Când alegeți tot MP3, yt-dlp nu le recodează („Not converting audio …; file is already in target format mp3”), deci calitatea aleasă nu s-ar aplica; așa se obțineau în jur de 196 kbps la o alegere de 320 kbps. De aceea, după descărcare, **programul recodează singur fișierul cu ffmpeg** (libmp3lame, bitrate constant) la calitatea aleasă: 320, 256, 192 sau 128 kbps. Metadatele, inclusiv titlul, se păstrează, iar originalul e înlocuit doar dacă recodarea reușește. Anunțurile sunt cele ale conversiei: „Se transformă...” o singură dată pe pagina Descărcare, apoi procentele; în Căutare, doar procentele. Exemplu verificat: piesa „Legenda Dunării” (21 de minute) a ieșit la exact 320 kbps. Cu „Cea mai bună disponibilă” nu se recodează nimic, iar fișierul rămâne exact cel de pe site. De reținut: recodarea la un bitrate mai mare decât al sursei face fișierul mai mare, dar nu adaugă calitate care lipsește din original. La celelalte formate (M4A, AAC, OPUS, OGG, WAV, FLAC), conversia are loc ca de obicei, cu calitatea aleasă.
- **În pagina Căutare, categoriile:** la sursa eteatru.ro apare arborele „Categorii eteatru.ro” (Alt+G), cu tot catalogul site-ului pe categorii și subcategorii (vezi secțiunea Căutare). Enter pe un spectacol deschide meniul cu „Redare” deja selectat, deci Enter, Enter pornește redarea. Catalogul se citește o dată, la pornirea programului. La fiecare pornire se aude o dată rezultatul verificării, doar pe pagina Căutare, cu sursa eteatru.ro: „Catalog actualizat: N spectacole noi.” sau „Catalog verificat: nu au apărut spectacole noi.”.
- **În pagina Căutare:** eteatru.ro este o sursă de căutare (vezi secțiunea Căutare), cu toate acțiunile din meniul rezultatelor:
  - **Redare** citește pagina spectacolului și pornește prima parte în fereastra de redare. E doar sunet. Durata, care lipsește din fișierele directe, se află cu ffprobe, ca să meargă bara de derulare și timpul.
  - **N și sfârșitul unei părți:** urmează partea următoare a spectacolului. După ultima parte, sau dacă spectacolul are o singură parte, urmează un amestec de spectacole propuse pe pagina lui și spectacole la întâmplare din tot catalogul (din arborele de categorii: doar din categoria aleasă). Cele deja ascultate în sesiunea curentă se sar.
  - **P și R:** P revine la partea sau spectacolul anterior, iar R repetă partea curentă.
  - **Descărcare cu format** descarcă toate părțile, ca în pagina Descărcare, cu anunțurile doar din procente ale paginii Căutare.

Limitări eteatru.ro:

- **Structura paginii:** programul depinde de atributele `data-src` și `data-title` ale butoanelor de redare. Dacă site-ul își schimbă pagina, descărcarea se oprește cu un mesaj clar („nu am găsit nicio înregistrare”), iar handler-ul trebuie actualizat.
- **Paginile fără spectacol:** prima pagină a site-ului și listele de spectacole nu conțin înregistrări. Trebuie deschisă pagina unui spectacol.
- **Durata:** înregistrările sunt lungi (de exemplu 2 ore și 32 de minute, aproximativ 150 MB pentru „A doua scrisoare pierdută”). Descărcarea durează după viteza conexiunii.
- **Căutarea site-ului** nu dă rezultate pentru cuvinte foarte scurte (de exemplu „de”). Folosiți cel puțin un cuvânt întreg din titlu sau numele autorului.

### TVR Plus (tvrplus.ro)

TVR Plus este o sursă de căutare, cu arbore de categorii ca eteatru.ro. **Nu se poate descărca:** site-ul nu oferă descărcare, iar termenii lui interzic copierea fără acordul TVR. De aceea „Descărcare cu format” lipsește din meniu. Pentru uz personal există înregistrarea (vezi „Înregistrare audio / video”).

- **Fără cont** merg căutarea, categoriile, Program TV, listele de episoade și anunțul noutăților. **Redarea cere un cont gratuit**, ca pe site.
- **Autentificarea.** La prima redare (sau din **Contul meu → Intră în cont**) se deschide o fereastră cu Email și Parolă, ca pe site: le scrieți, apăsați Enter, iar redarea pornește. Parola se trimite doar la TVR Plus, prin HTTPS, și nu se păstrează.
- **Conturile făcute cu Google sau Apple:** „Continuă cu Google sau Apple (în browser)” deschide site-ul cu un cod deja completat. Dacă sunteți conectat acolo, codul se confirmă singur; programul verifică la 5 secunde și închide fereastra.
- **„Creează cont”** face înscrierea gratuită direct din program, cu aceleași câmpuri și reguli ca pe site: prenume, nume, email, parolă (cel puțin 8 caractere, cu literă mică, literă mare și cifră) și cele două acorduri, nebifate la început. Apoi contul este deja conectat. Dacă TVR Plus cere confirmarea adresei, linkul se deschide din mesajul primit pe email.
- **„Ai uitat parola?”** cere adresa de email, iar TVR Plus trimite acolo mesajul pentru o parolă nouă.
- **Contul rămâne conectat** la pornirile următoare. Se păstrează în `date\tvrplus_cont.dat`, criptat pentru utilizatorul Windows curent, deci pe alt calculator trebuie o nouă autentificare. Deconectarea: Contul meu → Deconectare.
- **Contul meu** este primul element din „Categorii TVR Plus” și spune dacă sunteți conectat și cu ce adresă. Enter, tasta Aplicații, Shift+F10 sau clic dreapta deschid opțiunile, cu numele de pe site; săgețile le parcurg, Enter alege, iar Escape revine în arbore.
  - Neconectat: **Intră în cont**, **Creează cont**, **Ai uitat parola?** și **Continuă cu Google sau Apple (în browser)**.
  - Conectat: **Setări cont** și **Gestionează profilurile** deschid pagina respectivă a site-ului în browser (acolo conectarea este separată de cea din program). **Lista mea** aduce în Rezultate emisiunile salvate pe site, iar Escape revine la rezultatele dinainte. **Autorizează dispozitiv** cere codul de 6 cifre afișat pe televizor și îl conectează la cont. **Deconectare** scoate imediat contul din program.
  - „Planul tău” și „Achizițiile tale” nu apar, la fel ca pe site, pentru că tot conținutul TVR Plus este gratuit.
- **Categorii TVR Plus (Alt+G):** Contul meu, apoi Prima pagină, Explorează, În direct și Eurovision, în ordinea de pe site, iar la sfârșit Program TV. Săgeată dreapta pe o emisiune îi citește episoadele; Enter pe o emisiune, un episod sau un canal deschide meniul cu „Redare” selectată.
- **Program TV**, ultima categorie din arbore, are datele și structura de pe site: grupurile de canale (generaliste, tematice, regionale, pentru românii de peste hotare), canalele, zilele („Astăzi, 16 decembrie, 29 de programe”, apoi zilele următoare, până la 7, cât a publicat TVR) și programele în ordinea orei.
  - Programul difuzat acum începe cu „Acum” și spune până la ce oră ține, iar cel de după el începe cu „Urmează”. Se recalculează după ceas, la fiecare pas prin listă. Orele sunt cele din România.
  - Programul unui canal se citește la deschiderea lui cu Săgeată dreapta și se aude direct ce este acum și ce urmează. Dacă programul aplicației rămâne deschis până a doua zi, se citește din nou la următoarea deschidere a canalului.
  - Enter pe „Acum” deschide meniul cu „Redare” pentru canalul în direct (cu cont, ca orice redare). Enter pe un program viitor spune când începe, iar pe unul trecut, că s-a încheiat.
  - Ziua TV ține de la 06:00 la 06:00, ca pe site: programele de după miezul nopții sunt la sfârșitul zilei precedente. Unele canale (de exemplu TVR Craiova, TVR Târgu Mureș și TVR Moldova) pot să nu aibă programul publicat; atunci se spune acest lucru.
- **În Rezultate:** căutarea găsește numele emisiunilor și rubricile din catalog („teatru” aduce piesele din „TEATRU TV”). Enter pe o emisiune îi arată episoadele, iar Escape revine; pe un film, un episod sau un canal, Enter deschide meniul cu „Redare” selectată.
- **Redarea** este cu imagine, deci F și O există; O citește direct textul de pe imagine (OCR), cu anunțul „Se citește textul de pe imagine.”; textul în altă limbă se traduce în limba programului. Transmisiunile în direct nu se pot derula.
- **Anunțul catalogului**, o dată pe pornire, doar pe Căutare cu TVR Plus ales: „Catalog actualizat: 2 emisiuni noi, episoade noi la 5 emisiuni.” sau „Catalog verificat: nu au apărut emisiuni sau episoade noi.”. Regulile sunt cele de la eteatru.ro: catalogul se citește în fundal la pornire (sau la prima alegere a sursei, dacă atunci nu era internet), fără reîmprospătare periodică, iar anunțul se aude imediat dacă sunteți deja acolo, altfel la intrarea pe pagină, la alegerea sursei sau la revenirea din redare. Lista se ține în `date\tvrplus_catalog.txt` și se salvează abia după anunț. Program TV nu intră în această verificare.
- **Adresele TVR Plus** lipite pe pagina Descărcare nu se descarcă: programul spune că site-ul nu permite descărcarea.
- **Limitele site-ului:** un cont se poate folosi pe cel mult două dispozitive deodată, iar unele emisiuni sunt disponibile doar în Uniunea Europeană.

### TRM (Teleradio-Moldova)

TRM, radiodifuzorul public al Republicii Moldova, este o sursă de căutare, cu arbore de categorii ca eteatru.ro și TVR Plus. Datele vin de pe moldova1.md, radiomoldova.md și trm.md. **Totul merge fără cont.** Programul oferă redarea și înregistrarea; „Descărcare cu format” lipsește din meniu.

- **Categorii TRM (Alt+G)** are trei părți:
  - **În direct:** Televiziune (Moldova 1, Moldova 2) și Radio (Radio Moldova, Radio Moldova Tineret, Radio Moldova Muzical, Radio Moldova Comrat).
  - **Emisiuni:** Moldova 1 și Radio Moldova, în ordinea de pe site. Săgeată dreapta pe o emisiune îi citește toate episoadele, cele mai noi primele; la o emisiune cu peste o mie de episoade (de exemplu „Mesager”) durează câteva secunde. Emisiunile fără niciun episod nu se arată. O emisiune care există și la televiziune, și la radio are „(radio)” după titlul celei de radio. Unele emisiuni au titlul în rusă sau în ucraineană, ca pe site.
  - **Program TV și radio:** canalele, zilele (de astăzi până duminică, pentru că TRM publică grila săptămânii curente) și programele, cu „Acum” și „Urmează”, ca la TVR Plus. Se citește doar când deschideți canalul. Enter pe „Acum” deschide meniul cu „Redare” pentru transmisiunea în direct. Pentru Radio Moldova Comrat, TRM nu publică programul.
- **Redarea:** Moldova 1, Moldova 2 și emisiunile TV sunt cu imagine, deci F și O există (O citește textul de pe imagine, OCR). Posturile și emisiunile de radio sunt doar cu sunet, fără F și O, ca la eteatru.ro. Transmisiunile în direct nu se pot derula; episoadele da.
- **Adresa transmisiunii** se citește din pagina TRM la fiecare redare, deci o adresă schimbată de TRM nu cere, de obicei, o versiune nouă a programului.
- **În Rezultate:** căutarea găsește numele emisiunilor și al canalelor din catalog (căutarea de pe site găsește doar știri). Enter pe o emisiune îi arată episoadele, iar Escape revine.
- **Anunțul catalogului**, o dată pe pornire, doar pe Căutare cu TRM ales, cu aceleași reguli și mesaje ca la TVR Plus: „Catalog actualizat: o emisiune nouă, episoade noi la 3 emisiuni.” sau „Catalog verificat: nu au apărut emisiuni sau episoade noi.”. Lista se ține în `date\trm_catalog.txt`.
- **Adresele TRM lipite pe pagina Descărcare** nu au suport propriu în program.

### Radio România

Posturile Societății Române de Radiodifuziune sunt o sursă de căutare, cu arbore de categorii ca eteatru.ro, TVR Plus și TRM. Datele vin de pe site-ul fiecărui post și de pe podcast.srr.ro. **Totul merge fără cont** și are doar sunet, deci F și O nu există.

- **Categorii Radio România (Alt+G)** are trei părți:
  - **În direct**, 31 de posturi: „Toate posturile”, apoi „Posturi naționale” (Actualități, Cultural, Muzical, Antena Satelor, 3net, Tezaur), „Posturi internaționale” (Radio România Internațional 1, 2 și 3, Radio Chișinău), „Posturi regionale” (București, Brașov, Cluj, Constanța FM și Folclor, Oltenia Craiova, Iași FM și AM, Reșița, Târgu Mureș, Timișoara FM și AM, Arad, Bacău, posturile în limba maghiară, Conviețuiri, Colinde non-stop) și „Radio Vacanța” (Fresh, Gold, Nostalgia).
  - **Emisiuni:** pe posturi, ca pe podcast.srr.ro. Săgeată dreapta pe o emisiune îi citește episoadele, cele mai noi primele; site-ul arată cel mult ultimele 100. Emisiunile fără niciun episod nu se arată.
  - **Program radio:** posturile, zilele și programele, cu „Acum” și „Urmează”. Se citește doar când deschideți postul. Enter pe „Acum” deschide meniul cu „Redare” pentru postul în direct. O descriere lungă apare scurtată în arbore; Enter pe un alt program o spune pe toată. Știrile și rubricile dintr-o emisiune mai lungă au „În cadrul emisiunii …”.
- **Posturile cu program publicat:** Actualități, Cultural, Muzical, Antena Satelor, Cluj, Iași FM și AM, Reșița, Târgu Mureș, Timișoara FM și AM. La 17 decembrie 2026, celelalte nu publicau un program scris pe site. Pentru unele dintre ele se arată emisiunea difuzată acum, dacă Radio România o anunță în panoul „Ascultă live”.
- **Descărcarea:** „Descărcare cu format” apare doar la episoadele la care și site-ul are butonul „Descarcă” (de exemplu „Smart Box”). Posturile în direct și celelalte episoade se pot asculta și înregistra.
- **Adresele de ascultare** sunt cunoscute de program. Dacă una nu mai răspunde, se caută cea nouă în pagina postului.
- **În Rezultate:** căutarea găsește numele posturilor și al emisiunilor din catalog. Enter pe o emisiune îi arată episoadele, iar Escape revine.
- **Anunțul catalogului**, o dată pe pornire, doar pe Căutare cu Radio România ales, cu aceleași mesaje ca la TVR Plus și TRM. Lista se ține în `date\radioromania_catalog.txt`.

### Înregistrare audio / video (TVR Plus, TRM, Radio România)

Înregistrarea pornește din **fereastra de redare**: porniți redarea unui canal, a unui post, a programului „Acum” sau a unui episod (din Rezultate, din Categorii sau din Program), apoi alegeți una dintre variante:

1. **Direct din redare, cu Tab.** După „Starea redării”, Tab ajunge la butonul **„Înregistrare audio”** sau **„Înregistrare video”**. Programul alege singur: la posturile și emisiunile de radio sau la orice flux fără imagine, audio; la televiziune și la emisiunile cu imagine, video. Enter sau Space pornește înregistrarea, fără altă fereastră, iar butonul devine „Oprire înregistrare audio / video”. Urmează la Tab **„Pauză înregistrare”** (devine „Reluare înregistrare”), **„Previzualizare”** și **„Salvare ca...”**. Înainte de pornire, lângă „Înregistrare” se află doar **„Opțiuni”** (anunțat „Opțiuni înregistrare audio” sau „video”); el dispare la pornire și revine după ce înregistrarea este salvată. Pe aceste butoane Space apasă butonul; celelalte taste (săgeți, P, N, T, R, F, O, I, Escape) rămân ale redării. Previzualizarea se vede și se aude în fereastra de redare. „Starea redării” spune și durata înregistrată.
2. **Fereastra de înregistrare**, cu filele Audio și Video: tasta **I**, clic dreapta → „Înregistrare audio / video...” sau butonul cu punct roșu din bara de jos. Se deschide direct pe fila potrivită, Audio sau Video. Dacă o înregistrare este deja pornită din redare, fereastra o arată pe aceea.

La celelalte platforme butoanele, tasta și opțiunea nu există, iar Tab rămâne doar pe „Starea redării”. Se înregistrează ce se redă în acel moment; la un episod, de la începutul lui, oriunde ați ajuns cu redarea; la o transmisiune în direct, vezi mai jos „De la începutul redării”. Înregistrarea este pentru **uz personal**. Termenii TVR Plus interzic copierea conținutului fără acordul TVR; respectarea lor și a dreptului de autor ține de dumneavoastră.

- **De la începutul redării (transmisiunile în direct).** Când pornește redarea unui canal sau post, programul păstrează în fundal, într-un fișier temporar, ce se transmite. Dacă porniți înregistrarea în primele 50 de secunde, fișierul începe cu începutul redării, nu cu momentul apăsării, iar programul anunță „Înregistrarea audio a început, de la începutul redării”. După 50 de secunde, înregistrarea începe din momentul apăsării. Bufferul se șterge complet după cele 50 de secunde, la oprirea redării, la schimbarea postului și la închiderea programului. La canalele TV se păstrează la rezoluția aleasă în Opțiuni; dacă alegeți între timp una mai mare, înregistrarea începe din momentul apăsării.
- **Fereastra** are două file, Audio și Video (Săgeată stânga / dreapta sau Ctrl+Tab), cu aceleași butoane: **Înregistrare** (devine „Oprire înregistrare”), **Opțiuni** (doar înainte de pornire), **Pauză** (devine „Reluare”), **Previzualizare** și **Salvare ca...**. Urmează formatul ales, starea, fișierul propus la salvare și Închide. La radio, fila Video spune că sursa transmite doar sunet.
- **Redarea continuă** cât timp înregistrați și se poate opri fără să afecteze înregistrarea: Escape în fereastra de redare o închide doar pe ea. O înregistrare pornită cu butonul de la Tab continuă atunci în fereastra de înregistrare, care apare singură. Dacă era deja oprită, dar nesalvată, programul întreabă dacă o salvați. Pauza, volumul și derularea redării nu schimbă înregistrarea. Dacă redarea trece la alt clip, se înregistrează în continuare cel ales (butoanele lui rămân la Tab până îl salvați, chiar dacă noul clip este de pe altă platformă), iar focusul rămâne în fereastra de înregistrare. I readuce în față fereastra unei înregistrări în curs. La închiderea ei, focusul revine în fereastra de redare, dacă este deschisă.
- **Opțiuni** se află doar lângă butonul de pornire, deci formatul se alege înainte de înregistrare. Deschide o fereastră cu două liste și butoanele **Salvează** (Enter) și **Anulează** (Escape, fără nicio schimbare). Alegerile se țin minte separat pentru audio și pentru video, în `setari.ini`, și nu schimbă paginile Descărcare și Conversie.
  - **Audio:** formatul (MP3, M4A, AAC, OPUS, OGG, WAV, FLAC) și calitatea (320, 256, 192, 160, 128 sau 96 kbps; nu se aplică la WAV și FLAC). Cât timp nu ați salvat nimic în Opțiuni, se folosește formatul de pe pagina Conversie (implicit MP3, 320 kbps) sau, dacă acolo este ales un format video, cel audio de pe pagina Descărcare.
  - **Video:** formatul (MP4, MKV, WEBM, MOV, AVI, FLV) și rezoluția (Original, 1080p, 720p, 480p, 360p), cel mult cât oferă sursa. MP4, MKV, MOV și FLV păstrează imaginea neschimbată; WEBM și AVI o recodează, deci salvarea durează mai mult. La fel și o rezoluție pe care sursa nu o are: se obține la salvare, prin micșorare. Cât timp nu ați salvat nimic în Opțiuni, formatul este MP4, iar rezoluția este cea de pe pagina Descărcare, dacă acolo este ales Video, altfel cea de pe pagina Conversie, dacă formatul ales este video; altfel Original.
  - După salvare, „Opțiuni” revine: puteți alege alt format și salva din nou aceeași înregistrare cu „Salvare ca...”.
- **Pauza** nu lasă gol în fișier. La o transmisiune în direct, ce se difuzează în timpul pauzei lipsește; la un episod, înregistrarea continuă de unde a rămas.
- **Episoadele se înregistrează în timp real:** un episod de o oră durează o oră. La sfârșitul lui, înregistrarea se oprește singură și așteaptă să fie salvată.
- **Previzualizarea** redă ce s-a înregistrat, în pauză sau după oprire; Ctrl+Săgeată stânga / dreapta derulează 10 secunde. Cât timp ascultați previzualizarea, redarea obișnuită a programului stă în pauză, apoi continuă singură.
- **Oprirea nu salvează nimic.** După „Oprire înregistrare”, ce s-a înregistrat rămâne păstrat temporar: îl puteți asculta sau vedea cu „Previzualizare” și îl scrieți pe disc cu „Salvare ca...”.
- **„Salvare ca...”** propune folderul pentru descărcări de pe pagina Căutare (implicit Descărcări) și numele emisiunii. Apăsat în timpul înregistrării, aceasta continuă cât alegeți locul și se oprește abia când confirmați; dacă renunțați, nu se schimbă nimic. După salvare puteți salva din nou. Dacă salvarea nu reușește, înregistrarea rămâne și se poate salva în altă parte.
- **Numele fișierului** este doar numele emisiunii (cea difuzată acum sau cea a episodului), fără dată și oră; dacă nu se cunoaște, numele canalului sau al postului. Dacă fișierul există deja, se adaugă (1), (2) și așa mai departe.
- **O singură înregistrare odată.** Dacă internetul se întrerupe, programul reîncearcă și continuă în același fișier; ce s-a difuzat între timp lipsește.
- **Înregistrarea nesalvată nu se pierde fără întrebare.** La închiderea ferestrei sau a programului și la începerea altei înregistrări, programul întreabă: Da deschide „Salvare ca...”, Nu renunță la ea și șterge fișierele temporare, Anulare lasă totul cum era. Dacă renunțați la „Salvare ca...”, închiderea se oprește și ea. Aceeași întrebare apare și în timpul unei înregistrări în curs.
- **Calculatorul** nu intră singur în repaus cât timp se înregistrează. Fișierele temporare se șterg la începerea altei înregistrări și la închiderea ferestrei; până atunci ocupă loc pe disc.

## 9. Comenzi rapide

Lista completă este și în aplicație, la Ajutor → Comenzi rapide (F1). Fereastra are un câmp doar pentru citire, cu cursorul pe primul rând: săgețile sus / jos trec de la un rând la altul, Page Up / Page Down derulează, iar textul se poate selecta și copia (Ctrl+A, Ctrl+C). Enter sau Escape închide, iar Tab duce la butonul Închide. Fereastra se poate mări și încape pe orice ecran.

| Tastă | Acțiune |
|---|---|
| Ctrl+Tab / Ctrl+Shift+Tab | pagina următoare / anterioară: Descărcare → Căutare → Conversie (și meniul Fișier → Pagina ...) |
| Alt+O / Alt+V / Alt+Z (pagina Conversie) | butoanele de format Audio / Video / Dispozitive |
| Tab sau Săgeată jos / Shift+Tab sau Săgeată sus (pe formate) | formatul următor / anterior |
| Ctrl+Shift+V | lipește adresele din clipboard |
| F5 / Shift+F5 | pornește / oprește descărcarea |
| Ctrl+O | adaugă fișiere pentru conversie |
| F6 / Shift+F6 | pornește / oprește conversia |
| Space pe „Lipire fișiere” (pagina Conversie) | activează / dezactivează lipirea |
| Alt+Săgeată sus / jos | mută fișierul selectat în listă (ordinea de lipire) |
| Alt+L (fereastra Lipire fără re-codare) | Lipește: pornește lipirea |
| Enter pe Caută (pagina Căutare) | meniul: Clipuri de pe orice platformă / YouTube, playlist-uri și canale |
| Enter (în lista de rezultate) | meniul cu acțiuni: Redare, Descărcare cu format (Audio / Video); „Redare” e deja selectată, deci Enter, Enter pornește redarea |
| Tasta Aplicații / Shift+F10 (în lista de rezultate, și pe playlist-uri și canale) | același meniu, cu „Redare” selectată |
| Alt+G (pagina Căutare, doar la eteatru.ro) | Categorii eteatru.ro: săgețile parcurg, Săgeată dreapta intră, Săgeată stânga / Escape revin; Enter pe un spectacol: meniul cu „Redare” selectată |
| Alt+G (pagina Căutare, doar la TVR Plus) | Categorii TVR Plus: la fel; Săgeată dreapta pe o emisiune îi arată episoadele; primul element este Contul meu, iar ultimul Program TV |
| Alt+G (pagina Căutare, doar la TRM) | Categorii TRM: În direct, Emisiuni, Program TV și radio; Săgeată dreapta pe o emisiune îi arată episoadele |
| Alt+G (pagina Căutare, doar la Radio România) | Categorii Radio România: În direct, Emisiuni, Program radio; Săgeată dreapta pe o emisiune îi arată episoadele |
| Enter pe un playlist / canal / emisiune TVR Plus, TRM sau Radio România; Escape (lista de rezultate) | deschide clipurile sau episoadele; înapoi la rezultatele anterioare |
| Escape în câmpurile de text, în lista de rezultate și în arborele de categorii | fără sunetul de eroare („ding”): tasta se oprește în fereastra principală (`ProcessCmdKey`) înainte să ajungă la control |
| Fereastra de redare: Space; Săgeată stânga / dreapta (cu Ctrl: un minut); Săgeată sus / jos; P / N; T; R; F; O; I; Escape | pauză; derulare; volum (anunțat doar în procente); clipul anterior / următor (în album, playlist sau canal: în ordine, apoi amestec aleatoriu; altfel amestec aleatoriu); timpul; repetarea clipului; ecran complet; traducere în limba programului (subtitrări sau OCR); fereastra de înregistrare audio / video (doar la TVR Plus, TRM și Radio România); închide. F și O nu există la YouTube Music, eteatru.ro, Radio România și la radioul TRM; la SoundCloud lipsește doar O. |
| Tab în fereastra de redare (TVR Plus, TRM, Radio România) | Înregistrare audio sau video, ales automat, și Opțiuni; după pornire: Oprire înregistrare, Pauză / Reluare înregistrare, Previzualizare, Salvare ca. Enter sau Space apasă butonul |
| Fereastra Înregistrare: Alt+N; Alt+P / Alt+R; Alt+V; Alt+O; Alt+S; Ctrl+Săgeată stânga / dreapta; Escape | pornește / oprește înregistrarea; pauză / reluare; previzualizare; Opțiuni (înainte de pornire); Salvare ca; derularea previzualizării cu 10 secunde; închide |
| Opțiuni înregistrare: Alt+F; Alt+C (audio) / Alt+R (video); Enter sau Alt+S; Escape sau Alt+A | formatul; calitatea / rezoluția; salvează opțiunile; renunță |
| Ctrl+U | actualizează componentele |
| Ctrl+S | salvează jurnalul |
| Enter pe „Contul meu” (Alt+G la TVR Plus, primul element) | opțiunile contului: Intră în cont, Creează cont, Ai uitat parola?; după conectare, Setări cont, Lista mea, Gestionează profilurile, Autorizează dispozitiv, Deconectare |
| Meniul Ajutor → Verifică actualizările programului (Alt+J, apoi V) | caută o versiune nouă a programului |

## 10. Folosire cu mouse-ul sau touchpad-ul

Toate funcțiile se pot folosi și cu mouse-ul, ca într-un player sau convertor obișnuit. Pentru NVDA și JAWS nu se schimbă nimic: ordinea la Tab, meniul clasic și toate tastele rămân la fel. Controalele vizuale noi nu sunt opriri de Tab și nu iau focusul la clic.

**Fereastra de redare**

- **Bara de jos:**
  - bara de derulare: clic sau tragere sare la orice poziție, iar timpul punctului de sub mouse apare deasupra barei;
  - Clipul anterior, Redare / Pauză, Clipul următor;
  - timpul curent și durata;
  - Mut și bara de volum (clic sau tragere);
  - Înregistrare (I), butonul cu punct roșu, doar la TVR Plus, TRM și Radio România;
  - Traducere (O) și Ecran complet (F); aceste două butoane lipsesc la YouTube Music, eteatru.ro, Radio România și la radioul TRM; la SoundCloud lipsește doar Traducere.

  Este un singur control desenat, fără focus. „Starea redării” rămâne singura oprire de Tab; la TVR Plus, TRM și Radio România urmează butoanele de înregistrare.
- **Pe imagine:**
  - clic: Redare / Pauză, după ce se vede că nu urmează un dublu-clic;
  - dublu-clic: Ecran complet (nu și la YouTube Music, eteatru.ro, Radio România și la radioul TRM);
  - rotița: volumul, din 10 în 10%;
  - clic dreapta: un meniu standard cu toate acțiunile și tastele lor.
- **Pe ecran complet**, bara și cursorul se ascund după 2,5 secunde fără mișcarea mouse-ului și reapar la orice mișcare.

**Pagina Căutare**

- **Dublu-clic** pe un clip pornește Redare. Pe un album, playlist sau canal îi încarcă clipurile.
- **Clic dreapta** pe un rezultat îl selectează și deschide meniul cu acțiuni.
- **Butonul „← Înapoi”**, deasupra listei, revine din album, playlist sau canal la rezultatele anterioare, ca Escape. Este activ doar într-un playlist sau canal și nu este oprire de Tab.
- **Clic pe antetul unei coloane** sortează lista după acea coloană. Al doilea clic inversează ordinea, iar durata se compară numeric. Redare, P și N urmează ordinea nouă.

**Paginile Descărcare și Conversie**

- **Tragerea unui link din browser**, sau a unui fișier .url, în caseta de adrese îl adaugă pe o linie nouă.
- **Fișierele trase din Explorer** pe pagina Conversie se adaugă în listă.
- **Clic dreapta pe lista de fișiere** deschide un meniu cu Adaugă fișiere, Elimină, Elimină tot, Mută mai sus, Mută mai jos și Lipire fișiere.
- **Tooltip-uri** la trecerea mouse-ului peste butoane și peste formatele de conversie, cu tasta fiecărei acțiuni. Apar doar la mouse. Varianta standard din .NET 4.8 le-ar afișa și la focusul de la tastatură, iar NVDA/JAWS le-ar citi în plus.

**Paginile:** clicul pe o filă mută focusul direct pe fila apăsată, așa că NVDA și JAWS spun doar numele paginii noi. Am verificat și cu focusul în interiorul paginii anterioare.

## 11. Ce trimite programul pe internet

Programul nu are cont propriu, nu are reclame și nu colectează date despre utilizator. Se conectează la internet pentru ce cereți și, la pornire, pentru cataloagele eteatru.ro, TVR Plus, TRM și Radio România și pentru verificarea versiunilor noi:

- **Descărcare și redare:** adresa clipului ajunge la yt-dlp, care o deschide pe site-ul respectiv (YouTube, Dailymotion etc.), ca un browser.
- **Căutare:** termenul căutat se trimite la platforma aleasă: YouTube, YouTube Music (interfața de căutare a site-ului music.youtube.com), SoundCloud (prin yt-dlp), API-ul public Dailymotion, Sepia Search (PeerTube), Internet Archive și căutările site-urilor eteatru.ro și TVR Plus. La TRM și Radio România se caută în catalogul deja citit, deci termenul nu pleacă din calculator. Sugestiile „Up next” se cer de la aceeași platformă ca clipul redat.
- **Cataloage:** la fiecare pornire se citesc cataloagele publice eteatru.ro, TVR Plus, TRM și Radio România, fără date despre utilizator. Programul TV al unui canal se cere de la TVR Plus, TRM sau Radio România doar când deschideți canalul ori postul.
- **Contul TVR Plus (doar dacă îl folosiți):** emailul și parola, iar la un cont nou și numele, se trimit direct la TVR Plus, prin HTTPS. Parola nu se păstrează. După autentificare, cererile de redare, „Lista mea” și „Autorizează dispozitiv” conțin contul dumneavoastră, ca pe site.
- **Lista oficială a pieselor:** după descărcarea unei liste de cel mult 100 de piese, numele artistului și al albumului (sau titlul listei) se trimit la Deezer și, dacă e nevoie, la iTunes și MusicBrainz. De la electrecord.ro se citește doar lista lor de produse, fără să se trimită ce ați descărcat.
- **Traducere (tasta O, în redare):** textul subtitrărilor clipului sau textul recunoscut pe imagine se trimite la Google Translate (translate.googleapis.com), ca să fie tradus în limba programului. Recunoașterea textului de pe imagine (OCR) se face pe calculator, cu motorul din Windows; imaginile nu se trimit nicăieri.
- **Versiunea programului:** la fiecare pornire, după setarea „Actualizare automată a programului”, programul citește de pe GitHub (api.github.com) ultima versiune publicată. Nu trimite date despre utilizator, doar numele și versiunea programului, ca orice cerere web.
- **Componente:** yt-dlp, FFmpeg și Deno se descarcă doar din sursele oficiale (GitHub yt-dlp, gyan.dev, GitHub Deno). Prima descărcare se face cu acordul utilizatorului, iar actualizările după setarea „Actualizare automată a componentelor”; fiecare fișier se verifică cu amprenta SHA-256 publicată de sursă (vezi secțiunea 4).

Istoricul căutărilor nu se scrie pe disc și se șterge la ieșirea din program. Jurnalul (Ajutor → Salvează jurnalul) se salvează doar când îl cereți.

## 12. Limitări cunoscute

- **YouTube poate refuza toate cererile de pe o conexiune** („Sign in to confirm you're not a bot”), uneori săptămâni la rând. Programul spune atunci: „YouTube refuză deocamdată cererile de pe această conexiune. Încercați mai târziu sau deschideți clipul în browser.”. Programul nu are autentificare la YouTube; celelalte platforme nu sunt afectate.
- **YouTube refuză uneori temporar** descărcarea sau redarea (eroarea HTTP 403 sau 429), mai ales după multe cereri la rând. De obicei merge din nou după câteva minute. Pentru subtitrări, programul reîncearcă singur de 3 ori.
- **Traducerea cu O** are nevoie de subtitrări (scrise de autor sau automate) sau de text vizibil pe imagine. Un clip doar vorbit, fără subtitrări, nu are ce traduce. Așa sunt multe clipuri de pe alte platforme decât YouTube. Recunoașterea vorbirii (de exemplu Whisper) nu este inclusă. La YouTube Music, SoundCloud, eteatru.ro, Radio România și radioul TRM (doar sunet) tasta O nu există.
- **Traducerea are nevoie de internet** și depinde de serviciul Google Translate. Subtitrările automate sunt mai puțin exacte decât cele scrise de autor, deci și traducerea lor.
- **Programul nu este semnat digital.** La prima pornire, Windows SmartScreen poate afișa „Windows a protejat computerul”; se alege „Mai multe informații”, apoi „Executare oricum”.
- **Cu JAWS** programul a fost încercat mai puțin decât cu NVDA. Orice problemă de citire este binevenită ca raport.
- **TVR Plus** cere un cont gratuit și nu permite descărcarea. Redarea și înregistrarea depind de regulile site-ului (cel mult două dispozitive deodată, unele emisiuni doar în Uniunea Europeană).
- **TRM:** fără descărcare. Uneori site-ul trm.md răspunde greu, iar programul unui canal apare abia după câteva secunde.
- **Radio România:** programul este cel publicat de fiecare post, deci poate avea greșeli sau zile lipsă. Cele mai multe episoade nu se pot descărca, ca pe site.
- **Înregistrarea** pornește după câteva secunde, cât durează conectarea la sursă. La televiziunile în direct, îmbinarea de după o pauză poate avea o mică tresărire a imaginii. Înregistrarea oprită, dar nesalvată, există doar temporar: după o oprire forțată a programului sau a calculatorului se pierde.
- **OCR:** Windows recunoaște doar textul scris cu literele limbilor instalate în el; pentru chirilice sau greacă trebuie adăugată limba respectivă în Setări Windows.
- **Limba:** butoanele Da / Nu din întrebări sunt desenate de Windows, deci sunt în limba lui. Traducerile, în afară de română, nu au fost verificate de vorbitori nativi (vezi „Limba programului”).
- **Nu descarcă** de pe servicii protejate la copiere (Netflix, Spotify, Disney+) și nici conținut privat care cere autentificare.

## 13. Pașii următori propuși

- Test manual complet cu NVDA și JAWS. Ajustarea textelor anunțate se face în `MainForm.cs` (`Announce`).
- Verificarea traducerilor de către vorbitori nativi.
- Un dialog de selectare a folderului mai modern (IFileOpenDialog) în locul `FolderBrowserDialog`.
- Descărcări paralele, cu un număr configurabil.
- Opțiuni avansate de conversie: tăiere, normalizare volum, alegerea pistei audio din DVD.
- Verificarea semnăturii GPG a fișierului `SHA2-256SUMS.sig` pentru yt-dlp.

## 14. Autor și licență

Aplicația a fost realizată cu ajutorul lui Claude, un asistent de inteligență artificială dezvoltat de Anthropic. Ideea, cerințele, testarea pe Windows și verificarea cu NVDA și JAWS au fost făcute de autor, Daniel Tataru.

Oferită gratuit, așa cum este, fără garanții, sub [licența MIT](LICENSE).

### Platformele și drepturile asupra conținutului

- **Program independent.** Download Media Converter nu este afiliat cu YouTube, SoundCloud, Dailymotion, PeerTube, Internet Archive, eteatru.ro, TVR, Teleradio-Moldova, Radio România sau alte platforme și nu este aprobat ori sponsorizat de ele. Numele lor apar doar ca să arate sursa și aparțin proprietarilor.
- **Nu găzduiește și nu redistribuie conținut.** Redarea pornește direct de pe serverele platformelor, iar programul nu ocolește protecția la copiere (DRM).
- **Drepturile asupra conținutului** aparțin deținătorilor lor. Descărcați și înregistrați doar pentru uz personal și doar ce vă permit legea din țara dumneavoastră și condițiile fiecărui site. Răspunderea pentru folosire este a utilizatorului.
- **Disponibilitatea** ține de platforme: unele emisiuni pot lipsi în afara României sau a Republicii Moldova, iar platformele își pot schimba oricând site-ul.
- **Reprezentați o platformă** și aveți o cerere despre prezența ei în program? Scrieți la [Issues](https://github.com/DanielTataru626/download-media-converter/issues).

> **In English:** Download Media Converter is an independent program. It is not affiliated with, endorsed or sponsored by any of the platforms it can access; their names belong to their owners and are used only to identify the source. It does not host or redistribute content and does not circumvent copy protection (DRM). Download and record only for personal use and only what the law in your country and the terms of each site allow; you are responsible for how you use it. Some shows may be unavailable outside Romania or Moldova. If you represent a platform and have a request about it, please open an [issue](https://github.com/DanielTataru626/download-media-converter/issues).

### Sunetele și componentele

Sunetele de harpă (`deschidere.wav`, `inchidere.wav`) sunt compuse din note reale din [VSCO 2 Community Edition](https://github.com/sgossner/VSCO-2-CE), de Versilian Studios, oferite sub [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) (domeniu public).

Sunetele de cutiuță muzicală (`inceput.wav`, `gata.wav`) sunt compuse din înregistrările [„Music box notes”](https://commons.wikimedia.org/wiki/File:Music_box_notes_1.ogg) de Luisalvaz (Wikimedia Commons), tăiate, combinate și ajustate ca volum. Atât înregistrările, cât și aceste două sunete sunt sub licența [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.ro), nu sub MIT.

Componentele descărcate automat la prima pornire nu fac parte din acest program. Nu sunt incluse în arhivă: programul le descarcă direct din sursele lor oficiale, cu acordul utilizatorului. Fiecare are licența proprie:

- [yt-dlp](https://github.com/yt-dlp/yt-dlp): Unlicense (domeniu public);
- [FFmpeg](https://ffmpeg.org) (ffmpeg.exe și ffprobe.exe), varianta „release essentials” de pe [gyan.dev](https://www.gyan.dev/ffmpeg/builds/): GPL v3;
- [Deno](https://github.com/denoland/deno) (folosit de yt-dlp pentru YouTube): MIT.
