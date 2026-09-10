<div align="center">

# WHO IS MERT?

<hr>

**Computer Engineering Student | Ground Station · Digital Twin · Software**

<br>

<a href="https://github.com/mertey19">
  <img src="https://img.shields.io/badge/GitHub-000000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
</a>
&nbsp;
<a href="https://www.merterdoganyildirim.com.tr">
  <img src="https://img.shields.io/badge/Website-000000?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website" />
</a>
&nbsp;
<a href="mailto:merterdoganyildirim@gmail.com">
  <img src="https://img.shields.io/badge/Email-000000?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
</a>

<br><br>

<img src="https://img.shields.io/badge/Unity-2022.3.62f3-000000?style=flat-square&logo=unity&logoColor=white" alt="Unity 2022.3.62f3" />
<img src="https://img.shields.io/badge/C%23-000000?style=flat-square&logo=csharp&logoColor=white" alt="C#" />
<img src="https://img.shields.io/badge/Python-000000?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/TypeScript-000000?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/Java-000000?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
<img src="https://img.shields.io/badge/C%2B%2B-000000?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
<img src="https://img.shields.io/badge/Kotlin-000000?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
<img src="https://img.shields.io/badge/Dart-000000?style=flat-square&logo=dart&logoColor=white" alt="Dart" />
<img src="https://img.shields.io/badge/ROS%202-000000?style=flat-square&logo=ros&logoColor=white" alt="ROS 2" />
<img src="https://img.shields.io/badge/Mapbox-000000?style=flat-square&logo=mapbox&logoColor=white" alt="Mapbox" />
<img src="https://img.shields.io/badge/SQLite-000000?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
<img src="https://img.shields.io/badge/UDP%20%2F%20TCP-000000?style=flat-square" alt="UDP/TCP" />

</div>

```bash
mert@github:~$ git clone https://github.com/mertey19/mertey19.git

Cloning into 'mertey19'...
remote: Enumerating objects: 100% (12/12), done.
remote: Counting objects: 100% (12/12), done.
remote: Compressing objects: 100% (12/12), done.
Receiving objects: 100% (12/12), done.
Resolving deltas: 100% (12/12), done.

mert@github:~$ cd mertey19
mert@github:~/mertey19$ cat README.md

╭──────────────────────────────────────────────────────────────────╮
│                            M E R T                               │
│                                                                  │
│      Computer Engineering Student | Digital Twin · Software      │
│                       Ankara, Türkiye                            │
╰──────────────────────────────────────────────────────────────────╯

Hacettepe Bilgisayar Mühendisliği.
Public repos: 44  |  featured: groundstation, gazebo, digitaltwin,
skillmatch-ai, circuitlens, cpforge
Unity 2022.3.62f3 ground station — UDP 19090/19091/19092, TCP 19093
commands: upload_route start_mission hold set_speed set_altitude rtl
          emergency_stop
Hardware flight chain (Jetson / RealSense / FC) is not claimed proven.

mert@github:~/mertey19$ ls ~/projects

robotics/     groundstation  gazebo  digitaltwin
ai-data/      skillmatch-ai  circuitlens  cpforge  streamlit
              ai-job-market-intelligence-platform  eyesart
              duplicatephotofinder
desktop/      student-planner  pdfmanager  warranty-and-receipt-tracker
              java-smart-file-organizer  Smart-File-Organizer
              bankcore-lite  yt-playlist-manager-pro
              study-coach-planner-to-universty-exam
              grade-calculator-javafx  spotifyfx-player  txt-comparator
              MP3  devmanager
mobile/       finwallet-android  n-bet-ieczane
web/          mertey19.github.io  tekstil  c-mlek  nakliye  generator
              alperen  ari  gen-kalem  kolej  ahsap
              gurbuz-govrek-website  law  sneaker  k-biwebsite
              dodo-website  doctor-clinic  bayram-mesaj-
              rock-paper-scissors-web
profile/      mertey19

mert@github:~/mertey19$ _
```

## Featured

**[groundstation](https://github.com/mertey19/groundstation)** · C# · Unity 2022.3.62f3  
Yer istasyonu + dijital ikiz. Mapbox uydu/sokak/3D harita, waypoint ve polygon survey, İHA/rover JSON telemetrisi (UDP 19090), komut/ACK yaşam döngüsü (`upload_route` → `applied` olmadan `start_mission` yok), rover için sınırlı 2D grid dolanma, TCP 19093 renkli nokta bulutu (`simurgh-live-map/1`), RealSense/RTAB-Map ROS 2 köprü dosyaları, ORB-SLAM3 yörünge karşılaştırması, JSONL kayıt/replay. Yerel regresyon ve loopback testleri var; gerçek kamera–Jetson–uçuş zinciri doğrulanmadı.

**[gazebo](https://github.com/mertey19/gazebo)** · Python · ROS 2  
Scout İHA bilinmeyen sahayı haritalar, yer istasyonlarındaki QR kodları okur, operatörün istediği hedefe rover için çarpışmasız rota üretir; rover kendi kamerasıyla kodu doğrular. `ros2 launch mission_bringup mission.launch.py` — hedef konum önceden verilmez.

**[digitaltwin](https://github.com/mertey19/digitaltwin)** · HTML / Python  
Tarayıcıda drone fotoğraflarından 3B saha: mozaik + DSM, Three.js sahne, canlı telemetri ve alarm paneli. OpenCV ve WebSocket hattı README’de.

**[skillmatch-ai](https://github.com/mertey19/skillmatch-ai)** · Python / TypeScript  
CV–iş ilanı eşleştirme: yedi açıklanabilir alt skor, kanıtlı eşleşen/eksik beceriler, yerel NLP. React + FastAPI; anahtar kelime sayımı veya tek kosinüs skoru değil.

**[circuitlens](https://github.com/mertey19/circuitlens)** · Python / Dart  
Devreyi fotoğraf veya çizimden alıp sembolik çözer. Sayısal sonuç SymPy solver’dan gelir, LLM’den değil; adım adım açıklama ve MATLAB kodu üretir.

**[cpforge](https://github.com/mertey19/cpforge)** · Python  
Yerel Qwen2.5-Coder-0.5B + LoRA ile C++17 üretimi; isteğe bağlı Docker içinde çalıştırılabilir değerlendirme. Deneysel — üretilen kodun derleneceği veya sorunu çözeceği garanti edilmez.

## All public repositories

44 public repo. Private repo yok sayılmaz, README’ye yazılmaz. Fork / arşiv yok.

| Repo | What it is | Lang |
| --- | --- | --- |
| [groundstation](https://github.com/mertey19/groundstation) | Unity yer istasyonu, UDP/TCP twin, Mapbox, SLAM izi | C# |
| [gazebo](https://github.com/mertey19/gazebo) | ROS 2 otonom İHA + rover QR görevi | Python |
| [digitaltwin](https://github.com/mertey19/digitaltwin) | Drone mozaiğinden tarayıcı 3B dijital ikiz | HTML |
| [skillmatch-ai](https://github.com/mertey19/skillmatch-ai) | Açıklanabilir CV–ilan eşleştirme (FastAPI, React, yerel NLP) | Python |
| [circuitlens](https://github.com/mertey19/circuitlens) | Fotoğraftan devre tanıma + SymPy çözücü | Python |
| [cpforge](https://github.com/mertey19/cpforge) | Yerel Qwen LoRA, Docker’da C++ değerlendirme | Python |
| [streamlit](https://github.com/mertey19/streamlit) | FinGuard AI — Streamlit finansal risk / anomali panosu (KKB hackathon, DataPulse) | Python |
| [ai-job-market-intelligence-platform](https://github.com/mertey19/ai-job-market-intelligence-platform) | İş ilanlarından maaş/kıdem tahmini; XGBoost, SHAP, Streamlit | Python |
| [eyesart](https://github.com/mertey19/eyesart) | Göz fotoğrafından baskıya iris sanatı; PySide6, OpenCV, SQLite. Biyometrik kimlik yok | Python |
| [duplicatephotofinder](https://github.com/mertey19/duplicatephotofinder) | SHA-256 + DCT perceptual hash ile kopya fotoğraf; C++17, Qt 6, OpenCV | C++ |
| [finwallet-android](https://github.com/mertey19/finwallet-android) | Offline-first harcama; CameraX + ML Kit fiş OCR, Room, Compose | Kotlin |
| [n-bet-ieczane](https://github.com/mertey19/n-bet-ieczane) | Nöbetçi Eczanem — konumdan nöbetçi eczane (Flutter). Üretim öncesi beta; varsayılan demo veri | Dart |
| [student-planner](https://github.com/mertey19/student-planner) | Akademik teslim tarihleri; Java 21, JavaFX, SQLite, JUnit 5 | Java |
| [warranty-and-receipt-tracker](https://github.com/mertey19/warranty-and-receipt-tracker) | Garanti / fiş takibi; Java 21, JavaFX, SQLite, PDFBox | Java |
| [bankcore-lite](https://github.com/mertey19/bankcore-lite) | Eğitim amaçlı banka simülasyonu (gerçek ödeme yok); JavaFX, BCrypt, PDFBox | Java |
| [grade-calculator-javafx](https://github.com/mertey19/grade-calculator-javafx) | Ağırlıklı not / GPA; Java 17, JavaFX, çok tema | Java |
| [spotifyfx-player](https://github.com/mertey19/spotifyfx-player) | Yerel MP3 kitaplığı; koyu JavaFX oynatıcı | Java |
| [java-smart-file-organizer](https://github.com/mertey19/java-smart-file-organizer) | Klasör sınıflandırma, önizleme, undo; Java 17 Swing | Java |
| [Smart-File-Organizer](https://github.com/mertey19/Smart-File-Organizer) | Aynı işin Python sürümü; CustomTkinter, watchdog, pytest | Python |
| [pdfmanager](https://github.com/mertey19/pdfmanager) | PDF birleştir / böl / metin / önizleme; CustomTkinter, pypdf, PyMuPDF | Python |
| [yt-playlist-manager-pro](https://github.com/mertey19/yt-playlist-manager-pro) | YouTube API ile playlist ve açıklamalardan PDF arşivi; Tkinter | Python |
| [study-coach-planner-to-universty-exam](https://github.com/mertey19/study-coach-planner-to-universty-exam) | TYT/AYT haftalık plan ve net takibi; Python, Tkinter, JSON | Python |
| [txt-comparator](https://github.com/mertey19/txt-comparator) | Yan yana metin farkı (WinMerge tarzı); Electron | JavaScript |
| [MP3](https://github.com/mertey19/MP3) | Şarkı/sanatçı arama + yasal önizleme + yerel dosya; React 18, Vite, Zustand | TypeScript |
| [devmanager](https://github.com/mertey19/devmanager) | Fikir / todo / GitHub proje paneli; Next.js, Supabase, Electron | TypeScript |
| [doctor-clinic](https://github.com/mertey19/doctor-clinic) | Klinik tanıtım sitesi; Next.js, Tailwind, Prisma fallback veri | TypeScript |
| [bayram-mesaj-](https://github.com/mertey19/bayram-mesaj-) | Next.js bayram mesajı uygulaması | TypeScript |
| [rock-paper-scissors-web](https://github.com/mertey19/rock-paper-scissors-web) | Tek dosyalık taş-kağıt-makas; HTML/CSS/JS | HTML |
| [mertey19.github.io](https://github.com/mertey19/mertey19.github.io) | Kişisel portföy (Hacettepe BM). Site: merterdoganyildirim.com.tr | HTML |
| [tekstil](https://github.com/mertey19/tekstil) | Mikrofiber Deposu ürün kataloğu; Next.js, Tailwind, WhatsApp sipariş | TypeScript |
| [c-mlek](https://github.com/mertey19/c-mlek) | Tarsus Çömlekçilik — el yapımı terracotta vitrin; Next.js 16 (README yok, `app/layout.tsx`) | TypeScript |
| [nakliye](https://github.com/mertey19/nakliye) | Kansu Can Nakliye — arama → telefon/WhatsApp/teklif hunisi | TypeScript |
| [generator](https://github.com/mertey19/generator) | Erensan Jeneratör — Mersin satış/kiralama/servis (statik HTML; README yok) | HTML |
| [alperen](https://github.com/mertey19/alperen) | Alperen Gövrek — Denizli birebir matematik tanıtım sitesi | TypeScript |
| [ari](https://github.com/mertey19/ari) | Bilgili Arı Kurs Kütüphanesi (Mersin); Next.js 16, Tailwind v4 | TypeScript |
| [gen-kalem](https://github.com/mertey19/gen-kalem) | Genç Kalem Eğitim Kurumları kurumsal site + blog | TypeScript |
| [kolej](https://github.com/mertey19/kolej) | Özel Kıvılcım Koleji (Tarsus) Next.js sitesi | TypeScript |
| [ahsap](https://github.com/mertey19/ahsap) | Teker Ahşap — açık hava sınıfı / Montessori mobilya | TypeScript |
| [gurbuz-govrek-website](https://github.com/mertey19/gurbuz-govrek-website) | Gürbüz Gövrek eğitim ve YKS tercih danışmanlığı | TypeScript |
| [law](https://github.com/mertey19/law) | Av. Abdurrahman Akkaş — SSG avukat sitesi; Next.js 16 | TypeScript |
| [sneaker](https://github.com/mertey19/sneaker) | Mersin Lastikçi kurumsal site; formlar WhatsApp’a gider, backend yok | TypeScript |
| [k-biwebsite](https://github.com/mertey19/k-biwebsite) | Kubilay Kendirci tek sayfa portföy/CV | TypeScript |
| [dodo-website](https://github.com/mertey19/dodo-website) | Akdeniz Kasabı çok sayfalı tanıtım sitesi | TypeScript |
| [mertey19](https://github.com/mertey19/mertey19) | Bu profil README deposu | — |
