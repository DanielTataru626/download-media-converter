# Download Media Converter

Aplicație desktop portabilă pentru Windows: descarcă media de pe YouTube și alte site-uri (prin yt-dlp) și convertește fișiere locale (prin ffmpeg). A fost construită de la început pentru cititoarele de ecran NVDA și JAWS, dar este pentru toată lumea: se folosește la fel de comod și cu mouse-ul (player cu imagine și bară de control, butoane, clic dreapta pentru meniuri, tragerea linkurilor și a fișierelor în program; vezi secțiunea 10).

> **In English:** Download Media Converter is a free, portable Windows app (Windows 10/11) that downloads audio and video from YouTube and 1,700+ sites, converts local files (including DVD and device presets), searches YouTube, YouTube Music, SoundCloud, Dailymotion, PeerTube, Internet Archive and eteatru.ro, and plays clips with Romanian translation of subtitles. It is for everyone: built especially for the NVDA and JAWS screen readers and fully usable from the keyboard, and just as comfortable with the mouse (video player with a control bar, buttons, right-click menus, drag and drop). The interface and this documentation are in Romanian. **Download:** [latest release](https://github.com/DanielTataru626/download-media-converter/releases/latest). License: MIT.

**Descărcare:** [ultima versiune](https://github.com/DanielTataru626/download-media-converter/releases/latest) (fișierul `DownloadMediaConverter-portabil.zip`; se dezarhivează și se pornește `Download Media Converter.exe`).

**Versiunea curentă: 1.0.0** (22 noiembrie 2026). Prima versiune stabilă: descărcare, conversie (inclusiv preseturi pentru dispozitive și lipire), căutare pe mai multe platforme (inclusiv YouTube Music și teatrul radiofonic eteatru.ro, cu catalogul pe categorii), redare cu imagine (ecran complet cu F, traducere în română a subtitrărilor sau a textului de pe imagine cu O), albume și playlist-uri redate în ordine și descărcate numerotat. Numărul versiunii este în `src\Program.cs` (`AppVersion`), `src\AssemblyInfo.cs`, `src\app.manifest` și `despre.txt`.

## 1. Tehnologia aleasă și motivul

**C# + Windows Forms pe .NET Framework 4.8**, cu meniul clasic `MainMenu`.

| Cerință | De ce această alegere |
|---|---|
| Meniu clasic real | `MainMenu` din .NET Framework creează un **HMENU Win32 nativ**, nu un `MenuStrip` desenat. NVDA și JAWS anunță „Bara de meniu” la Alt sau F10, ca în Notepad-ul clasic. Varianta pe .NET 8/10 nu mai are `MainMenu`. |
| Controale native | TextBox, ComboBox, CheckBox, Button, ListView, ProgressBar, StatusBar și TabControl sunt controalele Win32 standard (EDIT, COMBOBOX, SysListView32 etc.). Cititoarele de ecran le cunosc de zeci de ani. |
| Anunțuri vocale | .NET 4.8 are `RaiseAutomationNotification`, adică evenimente UI Automation pe care NVDA și JAWS le citesc fără să mute focusul. |
| Portabil | .NET Framework 4.8 este inclus în Windows 10 și 11. Executabilul are în jur de 400 KB și nu cere instalarea unui runtime. |
| Compilare simplă | Se compilează cu `csc.exe`, care există deja în Windows. Nu e nevoie de Visual Studio. |

Alternativele respinse: WPF are un meniu care nu este HMENU nativ, iar Electron sau alte soluții web sunt greoaie și au accesibilitate inconsecventă. wxPython ar funcționa, dar împachetarea cu PyInstaller dă un exe mare, adesea semnalat de antivirusuri.

## 2. Structura proiectului

```
cod sursa\
├─ build.ps1                 compilare + arhivă portabilă
├─ README.md
├─ src\
│  ├─ Program.cs             punct de intrare, TLS, jurnal de erori
│  ├─ AppPaths.cs            căi portabile (date\ lângă exe)
│  ├─ Settings.cs            setari.ini (cheie=valoare, UTF-8)
│  ├─ ProcessRunner.cs       rulare asincronă yt-dlp/ffmpeg, oprire, ghilimele
│  ├─ ComponentUpdater.cs    actualizare securizată yt-dlp / ffmpeg / deno
│  ├─ MediaCommands.cs       construire comenzi și citirea progresului
│  ├─ MediaJoin.cs           analiza fișierelor și comenzile de lipire
│  ├─ MainForm.cs            interfața: meniu, pagini Descărcare și Conversie, anunțuri
│  ├─ MainForm.Search.cs     pagina Căutare, meniul contextual al rezultatelor, redare
│  ├─ JoinForm.cs            fereastra separată „Lipire fișiere” (și fără re-codare)
│  ├─ MediaPlayer.cs         redare cu imagine și sunet (yt-dlp → ffmpeg → waveOut + cadre), pauză, derulare, volum
│  ├─ PlayerForm.cs          fereastra de redare: imaginea, tastele Space, săgeți, P, N, T, F, O, Escape și gesturile de mouse
│  ├─ PlayerControlBar.cs    bara de jos pentru mouse (derulare, butoane, volum), fără focus și fără Tab
│  ├─ ScreenOcr.cs           OCR pe cadre (Windows.Media.Ocr, prin reflecție) și traducere în română
│  ├─ SubtitleTrack.cs       subtitrările clipului (yt-dlp, json3), traduse pe loturi și sincronizate cu redarea
│  ├─ MainForm.UpNext.cs     redare: clipul următor, amestec aleatoriu de listă și sugestii (N și la terminare), repetarea (R)
│  ├─ MainForm.ETeatru.cs    Căutare, doar la eteatru.ro: arborele „Categorii eteatru.ro” și „Nelimitat”
│  ├─ MainForm.YouTubeMusic.cs  Căutare: YouTube Music (piese, albume, playlist-uri), prin interfața de căutare music.youtube.com
│  ├─ SiteSupport.cs         site-uri pe care yt-dlp nu le cunoaște (eteatru.ro); un handler pentru fiecare site
│  ├─ Sounds.cs              sunetele de început, gata și eroare
│  ├─ AssemblyInfo.cs        versiune + TargetFramework 4.8 (activează accesibilitatea)
│  ├─ app.manifest           DPI, căi lungi, controale comune v6, asInvoker
│  └─ app.config             comutatoare explicite de accesibilitate WinForms
└─ dist\Download Media Converter-portabil.zip   arhivă pentru distribuire (exe + config)
```

Tot proiectul stă într-un singur folder (aici numit `Download Media Converter`; poate fi oriunde):

```
Download Media Converter\
├─ Download Media Converter.exe          programul, gata de folosit
├─ Download Media Converter.exe.config
├─ date\                                 creat la prima pornire
│  ├─ setari.ini
│  ├─ erori.log                          doar dacă apar erori neașteptate
│  ├─ sunete\                            opțional: sunete proprii
│  └─ instrumente\                       yt-dlp.exe, ffmpeg.exe, ffprobe.exe, deno.exe
└─ cod sursa\                            structura de mai sus (src, build.ps1, README.md, dist)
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

**Trimiterea programului altei persoane:** trimiteți arhiva `dist\Download Media Converter-portabil.zip`. Ea conține doar exe-ul, fișierul `.exe.config`, `despre.txt` și licența (`LICENSE.txt`). Folderul `date\`, cu setările dumneavoastră și componentele de aproximativ 330 MB, nu intră în arhivă. Nici codul sursă nu intră. Textul din `despre.txt` se editează în `cod sursa\despre.txt` și este copiat lângă exe la fiecare compilare.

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
6. Actualizarea nu pornește cât timp rulează o descărcare sau o conversie.

Setările se găsesc în meniu. **Instrumente → Actualizare automată** are variantele: la fiecare pornire, zilnic (implicit), săptămânal sau niciodată. **Instrumente → Verifică și actualizează componentele acum** (Ctrl+U) face o verificare manuală.

## 5. Interfața nu se blochează

- Toate programele externe rulează prin `ProcessRunner.RunAsync`, pe un fir de fundal, fără fereastră de consolă și cu ieșirea citită linie cu linie.
- Progresul vine dintr-un șablon propriu: `--progress-template` (`[MA]procent|viteză|timp rămas`) pentru yt-dlp și `-progress pipe:1` pentru ffmpeg.
- Actualizările de interfață ajung pe firul principal prin `BeginInvoke` sau `Progress<T>`.
- Butonul **Oprește** închide tot arborele de procese (`taskkill /T`), iar fișierele parțiale ale conversiilor sunt șterse.

## 6. Accesibilitate: ce s-a verificat

Verificarea s-a făcut prin MSAA, interfața folosită și de cititoarele de ecran:

- Bara de meniu are rolul „bară meniu”, cu elementele Fișier (Alt+F), Descărcare (Alt+D), Conversie (Alt+C), Instrumente (Alt+I) și Ajutor (Alt+J). Toate submeniurile au litere subliniate și scurtături afișate.
- Fiecare câmp are un nume clar și tasta Alt preluată de la eticheta lui. De exemplu: „Adrese URL, câte una pe linie” (Alt+A), „Tip conținut” (Alt+T), „Format” (Alt+O), „Calitate” (Alt+E). Controalele nu folosesc literele F, D, C, I și J, care sunt rezervate meniului.
- Ordinea de Tab urmează ordinea vizuală.
- La pornirea, terminarea sau eșecul unei operații, aplicația trimite anunțuri vocale. Progresul se anunță din 10 în 10%, din 25 în 25% sau deloc (Instrumente → Anunțuri de progres). Ultima stare se citește din bara de stare (NVDA+End sau, în JAWS, Insert+Page Down).

## 7. Formate disponibile

### Descărcare (yt-dlp)

| Tip | Formate | Calitate / rezoluție |
|---|---|---|
| Doar audio | MP3, M4A (AAC), AAC, OPUS, OGG (Vorbis), WAV, FLAC, **Format original (fără conversie)** | cea mai bună, 320, 256, 192 sau 128 kbps (nu se aplică la WAV, FLAC și formatul original) |
| Video și audio | MP4, MKV, WEBM, MOV, AVI, FLV, **Format original (fără conversie)** | cea mai bună disponibilă, 2160p, 1440p, 1080p, 720p, 480p sau 360p |

AVI și FLV nu pot conține codecurile moderne folosite de YouTube (VP9, AV1, Opus). De aceea, pentru ele filmul se re-codează după descărcare: AVI ca Xvid cu MP3, FLV ca H.264 cu AAC. Durează mai mult decât celelalte formate.

„Format original” păstrează fluxurile exact cum vin de pe server, fără re-codare. Pentru audio, de obicei rezultă .webm (Opus) sau .m4a. Pentru video, imaginea și sunetul sunt doar combinate, în containerul ales automat de yt-dlp.

**Playlist-urile în subfolder.** Cu opțiunea „Descarcă toată lista de redare (playlist)” bifată, clipurile unui playlist sau ale unui canal se salvează într-un subfolder creat automat, cu numele playlist-ului, în folderul de destinație. Fișierele se **numerotează automat** în ordinea din playlist, album sau canal, cu două cifre: `Descărcări\Numele playlist-ului\01 Titlul clipului.mp3`, `02 ...`, ... `10 ...`. yt-dlp curăță singur caracterele care nu sunt permise în numele de foldere din Windows. Șablonul folosit este `%(playlist_title|.)s/%(playlist_index&{:02d} |)s%(title)s.%(ext)s`: un clip care nu face parte dintr-un playlist primește folderul „.” și niciun număr, adică se salvează direct în folderul de destinație, ca `Titlul clipului.mp3`. Fără opțiunea bifată, clipurile individuale se salvează direct în folderul de destinație, ca până acum. Același lucru se întâmplă la descărcarea unui album, playlist sau canal din pagina Căutare, pe toate platformele (inclusiv YouTube Music și „YouTube, playlist-uri și canale”). Clipurile și piesele descărcate singure rămân fără număr. Exemplu verificat: EP-ul „Yalla (Remixes)” de pe YouTube Music s-a salvat ca `Yalla (Remixes)\01 Yalla.mp3` ... `05 Yalla (Extended Version).mp3`.

**Anunțurile la conversia de după descărcare.** La formatele care se transformă după descărcare (MP3, M4A, AAC, OPUS, OGG, WAV, FLAC, AVI, FLV), programul spune „Se transformă...” o singură dată, la începutul transformării. Apoi spune doar procentele, din 10 în 10: „10 la sută”, „20 la sută” ... „90 la sută”. Coloana Progres arată „Transformare: N%”. yt-dlp nu raportează singur progresul conversiei. De aceea programul îi cere lui ffmpeg să-l scrie într-un fișier temporar (`-progress`), pe care îl citește la fiecare jumătate de secundă și îl raportează la durata clipului. La mai multe adrese, „Se transformă...” are în față numărul elementului, de exemplu „Elementul 2 din 3: Se transformă...”. Fișierul temporar se șterge la sfârșitul descărcării.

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

1. **Preset** (Alt+P): presetul gata făcut, de exemplu „Calitate optimă – 192 kbps (recomandat)” sau „HD 720p – calitate bună”. Formatele fără pierderi (WAV, FLAC, ALAC...) și cele cu bitrate fix (AMR, DTS) au un singur preset. Dispozitivele au preseturile modelelor lor (de exemplu „iPhone, iPad și Apple TV – Full HD 1080p” sau „PSP – 480 × 272”).
2. **Convertește** (Alt+V sau Enter): pornește conversia în formatul și presetul ales, plus lipirea dacă Lipire fișiere este activă.
3. **Salvează fără a converti** (Alt+S): doar reține formatul și presetul ales; conversia pornește mai târziu cu Convertește sau F6.

Escape închide fereastra fără schimbări. Folderul de destinație și suprascrierea se aleg pe pagina Conversie.

Rezoluția video poate fi cea originală, 1080p, 720p sau 480p (la dispozitive și 360p, 272p sau 240p); imaginea doar se micșorează, nu se mărește niciodată.

**Numele fișierelor rezultate.** Fișierul rezultat păstrează numele original al fișierului sursă, cu extensia formatului ales, fără adaosuri. La lipire, numele este al primului fișier din listă: `Partea 1.vob` + `Partea 2.vob` → `Partea 1.mp4`. Destinația implicită este **Descărcări** (Downloads), sau folderul ales cu Răsfoiește. Dacă există deja un fișier cu același nume și suprascrierea nu e activă, se adaugă un număr: `Partea 1 (1).mp4`.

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

Ordinea la Tab: câmpul de căutare → **Caută** → **Rezultate** → **Număr de rezultate** → (doar la eteatru.ro: **Categorii eteatru.ro**) → Folder destinație → Răsfoiește → Pauză / Oprește redarea.

La trecerea pe pagină cu Ctrl+Tab (Ctrl+Shift+Tab, Ctrl+Page Down / Page Up sau meniul Fișier), focusul ajunge direct în controlul paginii noi, înainte ca pagina veche să fie ascunsă. Astfel, NVDA și JAWS nu mai apucă să spună „Desc...” (de la Descărcare) înainte de Căutare.

1. **Câmpul de căutare** (Alt+T): scrieți ce căutați și apăsați **Enter** (caută în modul ales ultima dată) sau Tab până la Caută. Când rezultatele sunt gata, **focusul trece singur în lista Rezultate**, pe primul rezultat, în orice mod (toate platformele, o singură platformă sau YouTube, playlist-uri și canale). NVDA / JAWS citesc rezultatul, apoi numărul lor („4 rezultate.”). Dacă între timp ați trecut în altă parte a programului, focusul nu se mută, iar anunțul amintește de Alt+Z. Dacă nu s-a găsit nimic, focusul rămâne în câmp. **Ctrl+Backspace** șterge cuvântul dinaintea cursorului. Funcționează și în câmpul de adrese și în câmpurile de folder. TextBox-ul din Windows Forms nu face asta singur, ci scrie un caracter invizibil.
2. **Caută** (Alt+A; buton cu meniu), imediat după câmp: Enter, Space sau clic deschide un meniu standard cu două opțiuni:
   - **Clipuri de pe orice platformă**, cu submeniul platformelor:
     - Toate platformele odată (YouTube, YouTube Music, SoundCloud, Dailymotion, PeerTube, Internet Archive, eteatru.ro), cu rezultatele alternate între platforme;
     - YouTube, doar clipuri;
     - YouTube, cele mai recente clipuri;
     - YouTube Music (music.youtube.com; tasta M în submeniu): piese, albume și playlist-uri, direct în rezultate. Întâi câteva albume (și single-uri / EP-uri), apoi câteva playlist-uri, apoi piesele. Coloana „Sursă” spune tipul: „YouTube Music” (piesă), „YouTube Music, album”, „YouTube Music, playlist”; la „Canal / autor” apare artistul sau autorul playlist-ului. Vezi mai jos „YouTube Music”.
     - SoundCloud;
     - Dailymotion;
     - PeerTube (toate serverele publice, prin Sepia Search);
     - Internet Archive (archive.org);
     - eteatru.ro (teatru radiofonic; tasta E în submeniu). Rezultatele sunt spectacole: Titlu, autorul în coloana „Canal / autor”, Sursă „eteatru.ro”. Site-ul nu publică durata în căutare, așa că această coloană rămâne goală.
   - **YouTube, playlist-uri și canale**: întâi canalele, apoi playlist-urile, apoi clipurile.

   Imediat după alegere, focusul trece în câmpul de căutare. Numele câmpului spune modul ales, de exemplu „Caută clipuri pe orice platformă” sau „Caută pe YouTube (clipuri, playlist-uri și canale)”. Se aude și un anunț scurt, de exemplu „Mod ales: SoundCloud”. Dacă termenul era deja scris, căutarea pornește imediat. Modul ales se păstrează și la următoarea pornire.
3. **Rezultate** (Alt+Z): o listă cu coloanele Titlu, Canal / autor, Durată, Sursă (de exemplu „YouTube, clip”, „YouTube, playlist”, „YouTube, canal”, „Dailymotion”) și Stare. Săgețile parcurg rezultatele **fără să pornească redarea**.
4. **Număr de rezultate** (Alt+N), după listă: 10, 20, 30, 50, 100, 200 sau 500 (implicit 500). Doar la sursa eteatru.ro apare și **Nelimitat**, pentru căutare și pentru categorii. La trecerea pe altă sursă, „Nelimitat” dispare din listă, iar numărul revine la 500.
5. **Categorii eteatru.ro** (Alt+G), după Număr de rezultate. Vizibil și accesibil **doar când sursa aleasă este eteatru.ro**. La orice altă sursă (Toate platformele odată, altă platformă, YouTube, playlist-uri și canale) este ascuns complet: nu apare la Tab, iar Alt+G nu face nimic.
   - Este un arbore cu tot catalogul site-ului, încărcat automat la alegerea sursei eteatru.ro, deci nu trebuie să căutați nimic. Câmpul de căutare rămâne activ pentru o piesă anume.
   - Primul nivel: **Spectacole** și **Povești**, ca în meniul site-ului. Al doilea nivel: „Toate spectacolele” (sau „Toate poveștile”, alfabetic), apoi categoriile, de exemplu „Comedii, 45 spectacole”, „Drama”, „Seriale”, „Spectacole pentru Bacalaureat”, „Legende Românești”, „Poveşti Europene”. Al treilea nivel: spectacolele, ca „Titlu, de Autor”.
   - Catalogul se citește de pe site **o singură dată, la pornirea programului**, în fundal, oricare ar fi sursa aleasă. Nu se mai reîmprospătează periodic. Se citesc paginile „Spectacole”, „Povești” și prima pagină, plus pagina întreagă a fiecărei categorii. Durează câteva secunde, timp în care arborele arată „Se încarcă categoriile eteatru.ro...”. Spectacolele retrase de pe site (pagina lor trimite la prima pagină, de exemplu cele de sezon) se verifică și nu apar. Dacă la pornire nu era internet, catalogul se citește la prima alegere a sursei eteatru.ro.
   - **Anunțul verificării catalogului (la fiecare pornire).** Programul păstrează lista spectacolelor de la pornirea anterioară, în fișierul `date\eteatru_catalog.txt`. După ce catalogul se citește de pe site, se spune obligatoriu, o singură dată pentru acea pornire, unul dintre mesaje: „Catalog actualizat: N spectacole noi.” (sau „un spectacol nou”), ori „Catalog verificat: nu au apărut spectacole noi.”. Al doilea mesaj se spune și la prima pornire, când nu există încă o listă cu care să se compare. Mesajul se aude **doar pe pagina Căutare, cu sursa eteatru.ro**: imediat, dacă sunteți deja acolo când se termină verificarea, altfel la intrarea pe pagină, la alegerea sursei din meniul Caută sau la revenirea din fereastra de redare. Pe alte pagini, pe alte surse sau pe „Toate platformele odată” nu se aude. Nu există verificări periodice: catalogul se citește doar la pornire. Lista nouă se salvează abia după anunț.
   - Cu un număr de rezultate mai mic decât o categorie, se arată primele spectacole, iar categoria spune, de exemplu, „Comedii, 10 din 45 spectacole”. Cu „Nelimitat” se arată toate.
   - **Săgeată sus / jos** parcurg, **Săgeată dreapta** intră într-o categorie, **Săgeată stânga** sau **Escape** revin la categoria de deasupra (Backspace nu mai are rol de revenire). Enter pe o categorie o deschide sau o închide.
   - **Enter** pe un spectacol (sau tasta Aplicații, Shift+F10, clic dreapta) deschide **același meniu ca în Rezultate**, cu **„Redare” deja selectat** (Enter, apoi încă un Enter pornește redarea): Redare, Descărcare cu format, Copiază adresa, Deschide în browser. Dublu-clic pornește redarea. Lista de redare este categoria spectacolului (toată categoria, și spectacolele peste „Număr de rezultate”). N (sau sfârșitul spectacolului) trece, după părțile spectacolului curent, la un spectacol **ales la întâmplare din aceeași categorie**, fără spectacolele deja ascultate (vezi „Clipul următor”). La închiderea ferestrei de redare, focusul revine în arbore. La descărcare se aud la fel doar procentele.
6. **YouTube Music, albume și playlist-uri.** Enter (sau tasta Aplicații, Shift+F10) deschide meniul, cu „Redare” selectată, ca la piese:
   - **Redare** (deci Enter, apoi încă un Enter): deschide piesele albumului sau ale playlist-ului în listă și pornește redarea primei piese.
   - **Deschide clipurile (playlist sau canal)**: încarcă piesele în listă (Sursă: „Album: …” sau „Playlist: …”); **Escape** sau butonul „← Înapoi” revin la rezultate.
   - **Descărcare cu format** (Audio / Video, cu formatul și calitatea sau rezoluția): descarcă **toate** piesele, cu aceleași anunțuri (doar procentele), iar focusul rămâne în listă. Piesele se salvează într-un subfolder cu **numele original** al albumului sau al playlist-ului (de exemplu `Yalla (Remixes)`, nu „Album - Yalla (Remixes)”, cum l-ar numi yt-dlp).

   Piesele YouTube Music se redau ca la YouTube, dar **doar cu sunet**: imaginea nu se descarcă și nu se decodează, iar **comenzile O (traducere, OCR) și F (ecran complet) nu există deloc**: tastele nu fac nimic și nu anunță nimic, iar opțiunile lipsesc din meniu și din bară (la fel la eteatru.ro). Pornesc mai repede decât clipurile YouTube (vezi „Pornire mai rapidă” la fereastra de redare). P / N, R, descărcarea și anunțurile sunt la fel ca la celelalte platforme. Exemplu verificat: căutarea „inna” a adus 4 albume, 4 playlist-uri și piese; Enter, Enter pe albumul „Caliente” a pornit piesa, iar EP-ul „Yalla (Remixes)” s-a descărcat ca MP3, toate cele 5 piese, în folderul `Yalla (Remixes)`.
7. **Enter pe un playlist sau pe un canal YouTube** îi încarcă clipurile în aceeași listă (Sursă: „Playlist: …” sau „Canal: …”). **Escape** revine la rezultatele anterioare (Backspace nu mai are rol de revenire, pe nicio platformă). Dacă un canal nu are fila „Videoclipuri” (de exemplu canalele de muzică), se încearcă lista încărcărilor, apoi playlist-urile canalului.
8. **Enter** pe un clip (sau tasta Aplicații, ori Shift+F10 pe orice rezultat) deschide un meniu standard, care se parcurge cu săgețile și se închide cu Escape.

   **„Redare” este selectată automat** când meniul se deschide de la tastatură, pe orice platformă și în orice mod de căutare. NVDA / JAWS citesc imediat „Redare”, deci nu mai e nevoie de Săgeată jos: **Enter, apoi încă un Enter** pornește redarea. Nimic nu pornește singur la deschiderea meniului. Pentru celelalte opțiuni, săgețile funcționează ca până acum. Pe un playlist sau canal YouTube, Enter îi deschide în continuare clipurile (pe un album sau playlist YouTube Music, Enter deschide meniul); tasta Aplicații sau Shift+F10 deschid meniul, cu „Redare” selectată (Enter deschide clipurile și pornește primul). Cu clic dreapta, meniul apare fără selecție, ca până acum.

   Opțiunile meniului:
   - **Redare:** se deschide și se activează singură **fereastra de redare**, cu imaginea clipului (cel mult 480p) și sunetul. Pe un playlist sau canal, Redare îi deschide clipurile și pornește primul. Vezi mai jos tastele ferestrei.
   - **Deschide clipurile (playlist sau canal)**: același lucru ca Enter pe un playlist sau canal.
   - **Descărcare cu format**, cu două submeniuri:
     - **Audio**: MP3, M4A, AAC, OPUS, OGG, WAV sau FLAC, cu calitatea aleasă dintr-un submeniu (cea mai bună, 320, 256, 192 sau 128 kbps).
     - **Video**: MP4, MKV, WEBM, MOV, AVI, FLV sau Format original, cu rezoluția aleasă dintr-un submeniu (cea mai bună, 2160p, 1440p, 1080p, 720p, 480p sau 360p).

     La un album, playlist sau canal se descarcă toate clipurile, numerotate în ordinea din listă („01 Titlu”, „02 Titlu” ...), într-un subfolder cu numele listei.
   - **Copiază adresa** și **Deschide în browser**.

**Anunțurile la „Descărcare cu format”.** Indiferent de format (Audio sau Video), de platformă și dacă descărcați un clip sau un playlist sau canal, programul spune la început „Începe descărcarea.”. Apoi spune doar procentele descărcării, din 10 în 10, fără numele fișierului. La formatele care se transformă (MP3, M4A, AAC, OPUS, OGG, WAV, FLAC, AVI, FLV), spune o singură dată „Se transformă...”, tot fără numele fișierului, apoi doar procentele transformării. La un playlist, procentele pornesc din nou la fiecare clip. Cât timp focusul stă pe rândul care se descarcă, coloana „Stare” a acelui rând nu se mai schimbă în timpul descărcării și al transformării. Orice schimbare a rândului cu focus face NVDA/JAWS să-l recitească întreg, cu titlul și autorul, așa că se aud doar procentele. Rezultatul final („Descărcat” sau eroarea) se scrie în rând la sfârșit, iar celelalte rânduri se actualizează normal. La final se aude „Descărcare încheiată. Reușite: …”, iar dacă apare o eroare, se anunță eroarea. Pe pagina Descărcare, anunțurile rămân cele descrise acolo.

Descărcările din căutare se salvează implicit în Descărcări; **Răsfoiește** (Alt+R) alege alt folder. Progresul apare în coloana Stare a rezultatului, iar focusul rămâne în listă.

**Anunțuri de progres la 10%.** Pe pagina Căutare, progresul se anunță automat la fiecare 10%, fără nicio setare: la căutare („Căutare: 10 la sută”, „20 la sută” ...), la deschiderea unui playlist sau canal, la descărcări și **la pregătirea redării**: de la Redare (sau P / N) până când clipul începe să se audă. Se anunță „Se pregătește...” o singură dată, apoi doar procentele („10 la sută”, „20 la sută” ... „90 la sută”), apoi „Se redă: ...” cu titlul. Așa se face pe orice platformă, în playlist-uri și canale. Pregătirea nu raportează un procent real, așa că progresul se estimează după timpul obișnuit (aproximativ 14 secunde la YouTube, 6 secunde la YouTube Music, 2 secunde la eteatru.ro, 5 secunde la celelalte platforme) și rămâne la 90% dacă durează mai mult. **În timpul redării nu se anunță niciun procent.** Setarea din Instrumente → Anunțuri de progres rămâne valabilă pentru paginile Descărcare și Conversie.

#### Fereastra de redare

Se deschide și primește focusul singură la Redare. Conține imaginea clipului și un singur rând cu focus, „Starea redării” (titlul, timpul, clipul „N din M”, volumul). NVDA / JAWS îl citesc la primirea focusului (și cu NVDA+Tab / Insert+Tab). Nu este un câmp de text: într-un câmp de text, cititoarele de ecran citesc singure rândul la fiecare săgeată (deci titlul și timpul la volum, sau un caracter la derulare). Acum la săgeți se aude doar anunțul programului. Nu există glisoare sau alte controale la Tab. Tastele funcționează direct:

| Tastă | Acțiune |
|---|---|
| Space | pauză / continuare |
| Săgeată stânga / dreapta | înapoi / înainte 5 secunde (cu Ctrl: un minut); se anunță poziția, de exemplu „Înainte: 0:15 din 2:51” |
| Săgeată sus / jos | volum mai tare / mai încet, din 10 în 10% (volumul se păstrează). Se anunță doar procentele, de exemplu „70 la sută”, fără titlu sau timp. |
| P / N | clipul anterior / clipul următor, ales aleatoriu dintr-un amestec (vezi mai jos) |
| T | spune timpul curent |
| R | repetarea clipului, pornită / oprită („Repetare pornită” / „Repetare oprită”) |
| F | ecran complet (pornit / oprit); rămâne așa și la clipul următor. **Nu există la YouTube Music și la eteatru.ro** (doar sunet): tasta F nu face nimic și nu anunță nimic, opțiunea lipsește din meniul de clic dreapta, butonul lipsește din bară, dublu-clicul nu face nimic, iar descrierea câmpului „Starea redării” nu mai pomenește F. Dacă ecranul complet era pornit de la un clip anterior, fereastra revine singură la normal când începe o piesă YouTube Music sau un spectacol eteatru.ro. |
| O | traducere în română, pornit / oprit: subtitrările clipului sau, dacă nu are, textul de pe imagine (OCR). **Nu există la YouTube Music și la eteatru.ro:** tasta O nu face nimic și nu anunță nimic, „Traducere în română” lipsește din meniul de clic dreapta, butonul „Traducere (O)” lipsește din bară, iar descrierea câmpului „Starea redării” nu mai pomenește O. O traducere pornită la un clip YouTube rămâne pornită pentru următoarele clipuri cu imagine, dar nu rulează la YouTube Music și eteatru.ro. |
| Escape (sau Alt+F4) | oprește redarea și închide fereastra; focusul revine în lista de rezultate (sau în arborele „Categorii eteatru.ro”, dacă redarea a pornit de acolo) |

Cum funcționează: yt-dlp găsește fluxurile clipului, iar un ffmpeg decodează sunetul (redat prin waveOut). Alt ffmpeg decodează imaginea (640 × 360, 25 de cadre pe secundă), sincronizată după sunet. La YouTube, care nu permite citirea directă a fluxurilor, yt-dlp le descarcă în paralel în fișiere temporare, iar redarea începe înainte de terminarea descărcării. Fișierele temporare se șterg la oprire, la clipul următor și la pornirea programului. Un clip YouTube pornește în aproximativ 10–15 secunde (analiza yt-dlp), iar unul de pe celelalte platforme în câteva secunde. Clipurile fără imagine (de exemplu SoundCloud) se redau doar cu sunet.

**Pornire mai rapidă la YouTube Music și eteatru.ro.**
- **YouTube Music:** doar sunetul se descarcă (fără imagine). Se folosește întâi clientul YouTube „tv_simply”, care dă fluxul fără pauza de 5 secunde cerută de varianta obișnuită, iar ffmpeg citește fișierul pe măsură ce se descarcă (`-seekable 0`), fără să aștepte terminarea lui. Varianta obișnuită pornește doar dacă tv_simply eșuează (de exemplu cu un yt-dlp mai vechi) sau nu aduce date în 7 secunde. Atunci rămâne descărcarea care aduce prima date. Cele două nu pornesc deodată, pentru că se încetinesc reciproc. Măsurat pe aceeași piesă: aproximativ 7 secunde, față de 10,5–13 secunde înainte. Procentele pregătirii se calculează pentru aproximativ 6 secunde.
- **eteatru.ro:** părțile spectacolelor sunt fișiere MP3 directe, deci nu mai trec prin analiza yt-dlp (aproximativ 2,7 secunde câștigate). ffmpeg le citește direct, iar durata vine de la ffprobe (sub o secundă). Spectacolul pornește în aproximativ 2,5 secunde de la Redare (înainte, aproximativ 4 secunde). Procentele pregătirii se calculează pentru aproximativ 2 secunde. Derularea, durata și „din ...” funcționează ca înainte.

**Traducere în română (tasta O).** Pentru seriale, documentare sau orice clip cu subtitrări ori texte pe ecran. Textul tradus apare sus pe imagine și este citit de NVDA/JAWS. A doua apăsare pe O oprește traducerea („Traducere oprită”). Traducerea rămâne pornită și la clipul următor (P / N).

1. **Subtitrările clipului (prima variantă).** Multe clipuri, mai ales pe YouTube, au subtitrarea separat de imagine (butonul CC), deci nu se vede în imagine. La O, programul află printr-o singură interogare yt-dlp (aproximativ 6 secunde) ce subtitrări are clipul. Le alege în ordinea: subtitrarea scrisă de autor în română, în engleză sau în altă limbă, apoi subtitrarea automată în limba originală a clipului (de exemplu documentarele fără CC). Fișierul se descarcă direct (json3 la YouTube, VTT sau SRT în rest). Dacă serverul refuză temporar (HTTP 429), încearcă din nou de 3 ori. Dacă tot nu reușește, se anunță motivul („Subtitrarea nu s-a putut descărca acum: ...”) și se trece pe OCR; O apăsat de două ori încearcă din nou. Rezultatul se notează și în jurnal (Instrumente → Salvează jurnalul). Se anunță ce s-a găsit, de exemplu „Subtitrare în engleză, tradusă în română.”. Rândurile se traduc pe loturi, începând cu cele de la poziția curentă; primele sunt gata în câteva secunde. Apoi fiecare rând se afișează și se citește exact când apare în clip, inclusiv după derulare. Varianta tradusă automat de YouTube nu se folosește, pentru că YouTube o refuză des („HTTP 429”).
   Fiecare rând nou se trimite la NVDA/JAWS ca anunț important (UI Automation, „ImportantMostRecent”), din câmpul „Starea redării”, care are focusul. Așa se citește imediat, fără să mute focusul, și în timpul redării, și după reluarea din pauză. Un rând nou întrerupe citirea celui vechi, ca vocea să rămână sincronizată cu clipul. După o derulare se citește rândul de la noua poziție.

   Detaliu tehnic, important pentru citirea în timp real:
   - Verificările de subtitrare și OCR nu folosesc timerul Windows Forms (WM_TIMER). Windows trimite acel mesaj doar când firul interfeței e liber, iar în timpul redării e ocupat cu cadrele, așa că rândurile ar ajunge abia la pauză. Verificările pornesc dintr-un timer de fundal, care trimite fiecare pas pe firul interfeței cu BeginInvoke.
   - Imaginea se desenează cu GDI (StretchDIBits), nu cu GDI+. Pe ecran complet, GDI+ avea nevoie de aproximativ 220 ms pentru un cadru și bloca firul interfeței. Cu GDI durează 13–37 ms, iar firul interfeței rămâne liber cel puțin jumătate din timp.
2. **OCR pe imagine (dacă clipul nu are subtitrări).** Se anunță „Clipul nu are subtitrări. Se citește și se traduce textul de pe imagine (OCR).”. Un text format doar din cifre (un an, un scor) se citește ca „Text pe imagine: …”, fără traducere.

Despre OCR: cât timp este pornit, programul ia cam la fiecare 1,5 secunde cadrul curent, îl mărește de 3 ori și recunoaște textul cu motorul OCR inclus în Windows 10/11 (Windows.Media.Ocr). Textul nou se traduce în română prin Google Translate, deci e nevoie de internet. Traducerea apare sus pe imagine, cu galben pe fond închis, pentru cei care văd, și este citită de NVDA/JAWS („Traducere: ...”). Un text care rămâne pe ecran nu se repetă. Dacă e deja în română, se citește așa cum e. Fără internet, se afișează și se citește textul netradus. Nu se adaugă niciun control la Tab. Recunoașterea folosește limbile Windows care au OCR; alte limbi se adaugă din Setări Windows → Oră și limbă → Limbă. Motorul se încarcă la rulare, prin reflecție, așa că programul se compilează în continuare doar cu csc.exe, fără Windows SDK.

**Clipul următor și sugestiile „Up next” (N și automat la sfârșit).** La sfârșitul unui clip, redarea continuă singură, fără să apăsați N. N, butonul „Clipul următor” din bară și meniul de clic dreapta fac același lucru:

- **Bula aceluiași artist și a aceleiași teme se sparge, pe toate platformele** (YouTube, YouTube Music, playlist-uri și canale, SoundCloud, Dailymotion, PeerTube, Internet Archive, eteatru.ro). Chiar dacă ați căutat un artist, o trupă, un autor sau o temă anume, clipul următor vine dintr-un amestec aleatoriu de:
  - **sugestii „altceva”**, încărcate în fundal de la pornirea clipului: două căutări pe aceeași platformă, după genuri și teme alese la întâmplare dintr-o listă variată (jazz, blues, reggae, country, gospel, muzică clasică, muzică populară românească, rock românesc, bossa nova, k-pop, coloane sonore etc.), diferite de tema căutată și de artistul curent. Au șanse duble. La eteatru.ro: spectacole luate la întâmplare din tot catalogul;
  - sugestiile platformei pentru clipul curent („Up next”, recomandări), doar cele de la alți artiști și din afara temei. Rezultatele căutării, playlist-ul sau canalul din care ați pornit **nu** se folosesc, pentru că ele sunt chiar bula (căutarea YouTube adaugă și potriviri aproximative, de exemplu „Inana” la „Inna”).
- **Filtrul:** se scot candidații deja redați (același link sau aceeași piesă de pe alt canal; titlul se compară fără paranteze, de exemplu fără „(Official Video)”), cei ai artistului / canalului / autorului clipului curent și ai ultimelor 6 clipuri (artistul se află din titlu, „Artist - Piesă”, sau din canal, fără „- Topic”, „VEVO”, „Official”), cei care îl pomenesc în titlu și cei care conțin cuvintele temei căutate (de exemplu „manele” la căutarea „manele 2025”; nu contează cuvinte ca „muzică”, „official”, „live”, „mix” sau numerele). Doar dacă nu rămâne nimic, se renunță la filtrul de artist și temă, dar tot fără repetări. Excepții: repetarea pornită cu R reia clipul curent, iar părțile unui spectacol eteatru.ro se ascultă în ordine. Exemplu verificat: după „INNA - Morenito”, N a ales pe rând gospel, country și reggae.
- **Excepție, albumele, playlist-urile și canalele** (toate platformele, inclusiv YouTube Music și „YouTube, playlist-uri și canale”, fără eteatru.ro): când redarea pornește dintr-un album, playlist sau canal deschis (sau direct cu Redare pe el), N și sfârșitul clipului trec la elementul următor **în ordinea exactă din listă**, până la ultimul. Abia după ultimul element (sau la N pe ultimul) urmează amestecul aleatoriu din afara bulei, fără repetări. Un clip pornit direct din rezultatele căutării trece imediat la amestec. Exemple verificate: EP-ul YouTube Music „Yalla (Remixes)” s-a redat în ordine, iar după ultima piesă N a ales „Muzică populară românească de petrecere”; un playlist YouTube de muzică clasică s-a redat în ordine (Pachelbel, Bach, Beethoven).
- **Excepție, părțile unui spectacol eteatru.ro:** se ascultă în ordine (Partea 1, apoi Partea 2...). Abia după ultima parte urmează amestecul.
- **Excepție, categoriile eteatru.ro** (redare pornită din arborele „Categorii eteatru.ro”, oricare categorie sau subcategorie, de exemplu „Toate poveștile”): după părțile spectacolului curent, următorul spectacol se alege **la întâmplare doar din categoria aleasă**, fără spectacolele deja ascultate în sesiune (cu R pornit se repetă spectacolul curent). Când s-au ascultat toate, se anunță „Ați ascultat toate spectacolele din această categorie.”. Exemplu verificat: în „Premiere 2026” (10 spectacole), după „1928. Generația Hertz”, N a ales pe rând „Cu capu-n nori”, „Raiul pe pământ”, „Vinovații” și „Alexandru Baltaga”, toate din categorie, fără repetări.
- **Sugestiile** se încarcă în fundal, fără anunțuri, chiar de la pornirea fiecărui clip.
- **Lista de redare:** clipul ales se pune imediat după cel curent, deci P revine la clipul de dinainte.
- **Anunțurile** rămân scurte: „Se pregătește...”, apoi doar procentele, apoi „Se redă: titlul”. Doar dacă sugestiile nu sunt gata încă, se aude o dată „Se caută clipul următor...”.

Sursa sugestiilor, pe platforme:

| Platformă | Sugestii |
|---|---|
| YouTube Music | lista „Up next” a piesei de pe YouTube, deschisă tot pe YouTube Music (doar sunet); sugestiile „altceva” sunt căutări YouTube Music după alte genuri |
| YouTube | lista „Up next” din pagina clipului. Lista „Mix” nu se mai poate citi („This playlist type is unviewable”), iar yt-dlp nu mai oferă clipurile asemănătoare. Dacă pagina nu se poate citi, se face o căutare YouTube după titlu. |
| SoundCloud | recomandările piesei (`/recommended`, prin yt-dlp) |
| Dailymotion | clipurile asemănătoare din API-ul public (`/video/ID/related`) |
| PeerTube, Internet Archive | o căutare pe aceeași platformă, după primele cuvinte din titlu |
| eteatru.ro | întâi părțile spectacolului, în ordine; din categoriile arborelui: un spectacol la întâmplare din aceeași categorie. Altfel, un amestec: spectacolele propuse pe pagina spectacolului și spectacole luate la întâmplare din tot catalogul, fără autorul curent și fără autorii ultimelor spectacole. Un spectacol retras de pe site se sare singur. |

**Repetarea (tasta R).** Spune „Repetare pornită” sau „Repetare oprită” și se găsește și în meniul de clic dreapta de pe imagine („Repetare”, bifat cât e pornită). Cât timp e pornită, la sfârșit clipul pornește din nou de la început, în loc să treacă la următorul. Câmpul „Starea redării” arată „Repetare.”. Repetarea se oprește la R, la trecerea la alt clip (P / N) sau la închiderea ferestrei de redare.

Pauza și oprirea se pot face și cu butoanele de pe pagină, „Pauză sau continuare” (Alt+U) și „Oprește redarea” (Alt+O), sau din meniul Fișier. Scurtăturile Ctrl+P și Ctrl+Shift+P nu mai există.

**Istoricul căutărilor se șterge la ieșire.** La închiderea programului se șterg termenul căutat, rezultatele, playlist-urile și canalele deschise, lista de redare și toate liniile despre căutări din jurnal. Programul nu scrie căutările pe disc; în `setari.ini` rămân doar modul de căutare, numărul de rezultate, folderul de destinație și volumul.

Bilibili, Niconico, Google Video și Yahoo au și ele căutare în yt-dlp. La test, însă, n-au dat rezultate sau au refuzat cererile, așa că nu sunt în listă.

### Sunete

| Moment | Sunet |
|---|---|
| Începe o descărcare, o conversie sau o lipire | două note scurte, urcătoare |
| Operația s-a terminat (măcar un element reușit) | acord major de patru note, ca un clopoțel |
| Operația a eșuat complet | două note grave, coborâtoare |

La oprirea manuală nu se aude niciun sunet de final. Meniul are două comenzi pentru sunete:

- **Instrumente → Sunete la începutul și la sfârșitul operațiilor** le activează sau le dezactivează.
- **Instrumente → Ascultă sunetele** redă câte o probă din fiecare.

Sunetele sunt generate de program. Le puteți înlocui cu fișiere proprii puse în `date\sunete\`, cu numele `inceput.wav`, `gata.wav` și `eroare.wav`; fișierele noi se încarcă la următoarea pornire a programului.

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
- Conținutul privat sau care cere autentificare (Facebook sau Instagram privat, cursuri plătite) nu funcționează încă. Pentru asta ar trebui adăugată în aplicație opțiunea de folosire a cookie-urilor din browser.
- Pentru site-urile fără suport dedicat, yt-dlp încearcă un extractor generic, care găsește uneori videoclipul inclus în pagină.

### Site-uri cu suport propriu în program: eteatru.ro

Unele site-uri nu sunt cunoscute de yt-dlp. Pentru ele, programul are un strat propriu, `src\SiteSupport.cs`, care citește pagina înaintea lui yt-dlp:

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
- **Calitatea MP3 (de exemplu 320 kbps):** fișierele de pe site sunt deja MP3, de aproximativ 137–192 kbps, în funcție de spectacol. Când alegeți tot MP3, yt-dlp nu le recodează („Not converting audio …; file is already in target format mp3”), deci calitatea aleasă nu s-ar aplica; așa se obțineau în jur de 196 kbps la o alegere de 320 kbps. De aceea, după descărcare, **programul recodează singur fișierul cu ffmpeg** (libmp3lame, bitrate constant) la calitatea aleasă: 320, 256, 192 sau 128 kbps. Metadatele, inclusiv titlul, se păstrează, iar originalul e înlocuit doar dacă recodarea reușește. Anunțurile sunt cele ale conversiei: „Se transformă...” o singură dată pe pagina Descărcare, apoi procentele din 10 în 10; în Căutare, doar procentele. Exemplu verificat: piesa „Legenda Dunării” (21 de minute) a ieșit la exact 320 kbps. Cu „Cea mai bună disponibilă” nu se recodează nimic, iar fișierul rămâne exact cel de pe site. De reținut: recodarea la un bitrate mai mare decât al sursei face fișierul mai mare, dar nu adaugă calitate care lipsește din original. La celelalte formate (M4A, AAC, OPUS, OGG, WAV, FLAC), conversia are loc ca de obicei, cu calitatea aleasă.
- **În pagina Căutare, categoriile:** la sursa eteatru.ro apare arborele „Categorii eteatru.ro” (Alt+G), cu tot catalogul site-ului pe categorii și subcategorii (vezi secțiunea Căutare). Enter pe un spectacol deschide meniul cu „Redare” deja selectat, deci Enter, Enter pornește redarea. Catalogul se citește o dată, la pornirea programului. La fiecare pornire se aude o dată rezultatul verificării, doar pe pagina Căutare, cu sursa eteatru.ro: „Catalog actualizat: N spectacole noi.” sau „Catalog verificat: nu au apărut spectacole noi.”.
- **În pagina Căutare:** eteatru.ro este o sursă de căutare (vezi secțiunea Căutare), cu toate acțiunile din meniul rezultatelor:
  - **Redare** citește pagina spectacolului și pornește prima parte în fereastra de redare. E doar sunet, cu anunțurile scurte de pregătire („Se pregătește...” și procentele). Durata, care lipsește din fișierele directe, se află cu ffprobe, ca să meargă bara de derulare și timpul.
  - **N și sfârșitul unei părți:** urmează partea următoare a spectacolului. După ultima parte, sau dacă spectacolul are o singură parte, urmează spectacolele propuse pe pagina lui, iar cele deja ascultate în sesiunea curentă se sar.
  - **P și R:** P revine la partea sau spectacolul anterior, iar R repetă partea curentă.
  - **Descărcare cu format** descarcă toate părțile, ca în pagina Descărcare, cu anunțurile doar din procente ale paginii Căutare.

Limitări eteatru.ro:

- **Structura paginii:** programul depinde de atributele `data-src` și `data-title` ale butoanelor de redare. Dacă site-ul își schimbă pagina, descărcarea se oprește cu un mesaj clar („nu am găsit nicio înregistrare”), iar handler-ul trebuie actualizat.
- **Paginile fără spectacol:** prima pagină a site-ului și listele de spectacole nu conțin înregistrări. Trebuie deschisă pagina unui spectacol.
- **Durata:** înregistrările sunt lungi (de exemplu 2 ore și 32 de minute, aproximativ 150 MB pentru „A doua scrisoare pierdută”). Descărcarea durează după viteza conexiunii.
- **Căutarea site-ului** nu dă rezultate pentru cuvinte foarte scurte (de exemplu „de”). Folosiți cel puțin un cuvânt întreg din titlu sau numele autorului.

## 9. Comenzi rapide

Lista completă este și în aplicație, la Ajutor → Comenzi rapide (F1).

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
| Enter pe un playlist / canal; Escape (lista de rezultate) | deschide clipurile; înapoi la rezultatele anterioare |
| Escape în câmpurile de text, în lista de rezultate și în arborele „Categorii eteatru.ro” | fără sunetul de eroare („ding”): tasta se oprește în fereastra principală (`ProcessCmdKey`) înainte să ajungă la control |
| Fereastra de redare: Space; Săgeată stânga / dreapta (cu Ctrl: un minut); Săgeată sus / jos; P / N; T; R; F; O; Escape | pauză; derulare; volum (anunțat doar în procente); clipul anterior / următor (în album, playlist sau canal: în ordine, apoi amestec aleatoriu; altfel amestec aleatoriu); timpul; repetarea clipului; ecran complet; traducere în română (subtitrări sau OCR); închide. F și O nu există la YouTube Music și eteatru.ro. |
| Ctrl+U | actualizează componentele |

## 10. Folosire cu mouse-ul sau touchpad-ul

Toate funcțiile se pot folosi și cu mouse-ul, ca într-un player sau convertor obișnuit. Pentru NVDA și JAWS nu se schimbă nimic: ordinea la Tab, meniul clasic și toate tastele rămân la fel. Controalele vizuale noi nu sunt opriri de Tab și nu iau focusul la clic.

**Fereastra de redare**

- **Bara de jos:**
  - bara de derulare: clic sau tragere sare la orice poziție, iar timpul punctului de sub mouse apare deasupra barei;
  - Clipul anterior, Redare / Pauză, Clipul următor;
  - timpul curent și durata;
  - Mut și bara de volum (clic sau tragere);
  - Traducere (O) și Ecran complet (F); aceste două butoane lipsesc la YouTube Music și eteatru.ro.

  Este un singur control desenat, fără focus. „Starea redării” rămâne singura oprire de Tab.
- **Pe imagine:**
  - clic: Redare / Pauză, după ce se vede că nu urmează un dublu-clic;
  - dublu-clic: Ecran complet (nu și la YouTube Music și eteatru.ro);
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

Programul nu are cont, nu are reclame și nu colectează și nu trimite date despre utilizator. Se conectează la internet doar pentru ce cereți:

- **Descărcare și redare:** adresa clipului ajunge la yt-dlp, care o deschide pe site-ul respectiv (YouTube, Dailymotion etc.), ca un browser.
- **Căutare:** termenul căutat se trimite la platforma aleasă: YouTube, YouTube Music (interfața de căutare a site-ului music.youtube.com), SoundCloud (prin yt-dlp), API-ul public Dailymotion, Sepia Search (PeerTube), Internet Archive și căutarea site-ului eteatru.ro. Sugestiile „Up next” se cer de la aceeași platformă ca clipul redat.
- **Traducere (tasta O, în redare):** textul subtitrărilor clipului sau textul recunoscut pe imagine se trimite la Google Translate (translate.googleapis.com), ca să fie tradus în română. Recunoașterea textului de pe imagine (OCR) se face pe calculator, cu motorul din Windows; imaginile nu se trimit nicăieri.
- **Componente:** yt-dlp, FFmpeg și Deno se descarcă doar din sursele oficiale (GitHub yt-dlp, gyan.dev, GitHub Deno), cu acordul utilizatorului, iar fiecare fișier se verifică cu amprenta SHA-256 publicată de sursă (vezi secțiunea 4).

Istoricul căutărilor nu se scrie pe disc și se șterge la ieșirea din program. Jurnalul (Instrumente → Salvează jurnalul) se salvează doar când îl cereți.

## 12. Limitări cunoscute

- **YouTube refuză uneori temporar** descărcarea sau redarea (eroarea HTTP 403 sau 429), mai ales după multe cereri la rând. De obicei merge din nou după câteva minute. Pentru subtitrări, programul reîncearcă singur de 3 ori.
- **Traducerea cu O** are nevoie de subtitrări (scrise de autor sau automate) sau de text vizibil pe imagine. Un clip doar vorbit, fără subtitrări, nu are ce traduce. Așa sunt multe clipuri de pe alte platforme decât YouTube. Recunoașterea vorbirii (de exemplu Whisper) nu este inclusă. La YouTube Music și eteatru.ro (doar sunet) tasta O nu există.
- **Traducerea are nevoie de internet** și depinde de serviciul Google Translate. Subtitrările automate sunt mai puțin exacte decât cele scrise de autor, deci și traducerea lor.
- **Programul nu este semnat digital.** La prima pornire, Windows SmartScreen poate afișa „Windows a protejat computerul”; se alege „Mai multe informații”, apoi „Executare oricum”.
- **Cu JAWS** programul a fost încercat mai puțin decât cu NVDA. Orice problemă de citire este binevenită ca raport.
- **Nu descarcă** de pe servicii protejate la copiere (Netflix, Spotify, Disney+) și nici conținut privat care cere autentificare.

## 13. Pașii următori propuși

- Test manual complet cu NVDA și JAWS. Ajustarea textelor anunțate se face în `MainForm.cs` (`Announce`).
- Fișiere de limbă (ro/en) pentru traducerea interfeței.
- Un dialog de selectare a folderului mai modern (IFileOpenDialog) în locul `FolderBrowserDialog`.
- Descărcări paralele, cu un număr configurabil.
- Opțiuni avansate de conversie: tăiere, normalizare volum, alegerea pistei audio din DVD.
- Verificarea semnăturii GPG a fișierului `SHA2-256SUMS.sig` pentru yt-dlp.

## 14. Autor și licență

Aplicația a fost realizată cu ajutorul lui Claude, un asistent de inteligență artificială dezvoltat de Anthropic. Ideea, cerințele, testarea pe Windows și verificarea cu NVDA și JAWS au fost făcute de autor, Daniel Tataru.

Oferită gratuit, așa cum este, fără garanții, sub [licența MIT](LICENSE).

Componentele descărcate automat la prima pornire nu fac parte din acest program. Nu sunt incluse în arhivă: programul le descarcă direct din sursele lor oficiale, cu acordul utilizatorului. Fiecare are licența proprie:

- [yt-dlp](https://github.com/yt-dlp/yt-dlp): Unlicense (domeniu public);
- [FFmpeg](https://ffmpeg.org) (ffmpeg.exe și ffprobe.exe), varianta „release essentials” de pe [gyan.dev](https://www.gyan.dev/ffmpeg/builds/): GPL v3;
- [Deno](https://github.com/denoland/deno) (folosit de yt-dlp pentru YouTube): MIT.
