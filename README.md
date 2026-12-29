![Mert Erdoğan Yıldırım · Ankara, Türkiye](./assets/anka.svg)

<p align="center">
  <a href="https://www.merterdoganyildirim.com.tr"><img src="./assets/portfolio.svg" width="29%" alt="Portföy" /></a>&nbsp; <a href="https://github.com/mertey19"><img src="./assets/github.svg" width="29%" alt="GitHub" /></a>&nbsp; <a href="mailto:merterdoganyildirim@gmail.com"><img src="./assets/mail.svg" width="29%" alt="E-posta" /></a>
</p>

Hacettepe Üniversitesi’nde **Bilgisayar Mühendisliği** okuyorum. Drone fotoğraflarından 3B arazi modelleri çıkarıyorum. ROS 2’de bir drone ve bir rover’ın birlikte çalıştığı görevler tasarlıyorum.

## Seçtiğim projeler

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/mertey19/groundstation"><img width="100%" src="./assets/groundstation.svg" alt="Groundstation – Unity  ·  C#" /></a>
      <p><a href="https://github.com/mertey19/groundstation"><strong>Groundstation</strong></a> · İHA ve rover telemetrisini aynı haritada izliyor, kayıtları tekrar oynatıp uçuş rotalarını karşılaştırıyorum.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/mertey19/gazebo"><img width="100%" src="./assets/gazebo.svg" alt="Gazebo – ROS 2  ·  Python" /></a>
      <p><a href="https://github.com/mertey19/gazebo"><strong>Gazebo</strong></a> · Simülasyonda drone sahayı tarıyor. Rover, haritada belirlenen hedefe gidip QR kodunu kamerasıyla doğruluyor.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/mertey19/digitaltwin"><img width="100%" src="./assets/digitaltwin.svg" alt="Digital Twin – Three.js  ·  OpenCV" /></a>
      <p><a href="https://github.com/mertey19/digitaltwin"><strong>Digital Twin</strong></a> · Drone fotoğraflarından oluşturduğum arazi modelini ve canlı telemetriyi tarayıcıda bir araya getiriyorum.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/mertey19/skillmatch-ai"><img width="100%" src="./assets/skillmatch-ai.svg" alt="SkillMatch AI – Python  ·  TypeScript" /></a>
      <p><a href="https://github.com/mertey19/skillmatch-ai"><strong>SkillMatch AI</strong></a> · Bir özgeçmişin ilanla nerede örtüştüğünü, hangi becerilerin eksik kaldığını ve puanın nasıl oluştuğunu gösteriyor.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/mertey19/circuitlens"><img width="100%" src="./assets/circuitlens.svg" alt="CircuitLens – Dart  ·  SymPy" /></a>
      <p><a href="https://github.com/mertey19/circuitlens"><strong>CircuitLens</strong></a> · Fotoğraftaki devreyi sembolik olarak çözüyor. Hesap adımlarını ve karşılık gelen MATLAB kodunu gösteriyor.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/mertey19/cpforge"><img width="100%" src="./assets/cpforge.svg" alt="CPForge – C++17  ·  LoRA" /></a>
      <p><a href="https://github.com/mertey19/cpforge"><strong>CPForge</strong></a> · Yerel bir dil modeline C++17 çözümleri ürettiriyor, sonuçları Docker içinde derleyip test ediyorum.</p>
    </td>
  </tr>
</table>

<details>
<summary><strong>Yer istasyonunun içinde ne var?</strong></summary>

Unity 2022.3.62f3 ve Mapbox ile uydu, sokak ve 3B harita görünümleri arasında geçiş yapabiliyorum. Haritada rota çizip aracın konumunu izliyorum. `upload_route` için `applied` yanıtı gelmeden `start_mission` komutunu göndermiyorum.

- **Telemetri** · JSON mesajları için UDP 19090, 19091 ve 19092. Renkli nokta bulutu için TCP 19093 ve `simurgh-live-map/1`.
- **Hareket** · `hold`, `set_speed`, `set_altitude`, `rtl` ve `emergency_stop`. Rover için iki boyutlu ızgarada sınırlı engelden kaçınma.
- **İnceleme** · RealSense ve RTAB-Map için ROS 2 köprüleri, ORB-SLAM3 ile yörünge karşılaştırması ve JSONL kayıtlarını tekrar oynatma.

Şu ana kadarki testlerimi yerel ortamda ve loopback bağlantısıyla yaptım. Jetson, RealSense ve uçuş kontrolcüsünü birlikte gerçek uçuşta henüz doğrulamadım.

</details>

## Kullandığım araçlar

- **Yazılım** &nbsp; C# · Python · TypeScript · Java · C++ · Kotlin · Dart
- **Robotik ve grafik** &nbsp; Unity · ROS 2 · Gazebo · Mapbox · OpenCV · Three.js
- **Veri ve iletişim** &nbsp; PostgreSQL · SQLite · UDP · TCP · WebSocket

<details>
<summary><strong>Proje dizini</strong> · Robotik, yapay zekâ, mobil, masaüstü ve web</summary>

#### Robotik ve simülasyon

- [groundstation](https://github.com/mertey19/groundstation) · Unity ile İHA ve rover yer istasyonu
- [gazebo](https://github.com/mertey19/gazebo) · ROS 2 ile keşif, QR okuma ve rover görevi
- [digitaltwin](https://github.com/mertey19/digitaltwin) · Drone fotoğraflarından tarayıcıda 3B arazi modeli

#### Yapay zekâ ve görüntü işleme

- [skillmatch-ai](https://github.com/mertey19/skillmatch-ai) · Özgeçmiş ve iş ilanı karşılaştırması
- [circuitlens](https://github.com/mertey19/circuitlens) · Görüntüden devre analizi ve sembolik çözüm
- [cpforge](https://github.com/mertey19/cpforge) · Yerel modelle C++17 çözümü üretme ve değerlendirme
- [streamlit](https://github.com/mertey19/streamlit) · FinGuard AI ile finansal risk ve anomali inceleme
- [ai-job-market-intelligence-platform](https://github.com/mertey19/ai-job-market-intelligence-platform) · İş ilanlarından maaş ve kıdem tahmini
- [eyesart](https://github.com/mertey19/eyesart) · İris fotoğraflarını baskıya hazırlama
- [duplicatephotofinder](https://github.com/mertey19/duplicatephotofinder) · Aynı ve benzer fotoğrafları bulma

#### Sistemler ve mobil

- [pixeltrace](https://github.com/mertey19/pixeltrace) · RISC-V komutlarını pikselden geriye doğru izleyen hata ayıklayıcı
- [racelab](https://github.com/mertey19/racelab) · Go ve PostgreSQL ile eşzamanlı rezervasyon deneyi
- [finwallet-android](https://github.com/mertey19/finwallet-android) · Fiş okuma ve çevrimdışı harcama takibi
- [n-bet-ieczane](https://github.com/mertey19/n-bet-ieczane) · Konuma göre nöbetçi eczane arayan Flutter prototipi

#### Masaüstü ve yardımcı araçlar

- [student-planner](https://github.com/mertey19/student-planner) · Akademik teslim tarihlerini takip eden JavaFX uygulaması
- [warranty-and-receipt-tracker](https://github.com/mertey19/warranty-and-receipt-tracker) · Garanti belgeleri ve fişler için arşiv
- [bankcore-lite](https://github.com/mertey19/bankcore-lite) · Eğitim amaçlı banka simülasyonu
- [grade-calculator-javafx](https://github.com/mertey19/grade-calculator-javafx) · Ağırlıklı not ve dönem ortalaması hesabı
- [spotifyfx-player](https://github.com/mertey19/spotifyfx-player) · JavaFX ile yerel müzik oynatıcı
- [java-smart-file-organizer](https://github.com/mertey19/java-smart-file-organizer) · Önizleme ve geri alma destekli dosya düzenleyici
- [Smart-File-Organizer](https://github.com/mertey19/Smart-File-Organizer) · Python ile klasör izleme ve dosya sınıflandırma
- [pdfmanager](https://github.com/mertey19/pdfmanager) · PDF önizleme, birleştirme, bölme ve metin çıkarma
- [yt-playlist-manager-pro](https://github.com/mertey19/yt-playlist-manager-pro) · YouTube oynatma listelerinden PDF arşivi
- [study-coach-planner-to-universty-exam](https://github.com/mertey19/study-coach-planner-to-universty-exam) · TYT ve AYT için haftalık çalışma planı
- [txt-comparator](https://github.com/mertey19/txt-comparator) · Metin farklarını yan yana gösteren Electron uygulaması
- [MP3](https://github.com/mertey19/MP3) · Şarkı arama, önizleme ve yerel oynatma
- [devmanager](https://github.com/mertey19/devmanager) · Proje fikirleri, görevler ve GitHub takibi

#### Web ve portföy

- [mertey19.github.io](https://github.com/mertey19/mertey19.github.io) · Kişisel portföy
- [ymm](https://github.com/mertey19/ymm) · Karen YMM sitesi ve yönetim paneli
- [akvaryum](https://github.com/mertey19/akvaryum) · Akvaryum kataloğu ve WhatsApp sipariş akışı
- [quota](https://github.com/mertey19/quota) · QUATA için iki dilli ürün kataloğu
- [doctor-clinic](https://github.com/mertey19/doctor-clinic) · Klinik tanıtım sitesi
- [bayram-mesaj-](https://github.com/mertey19/bayram-mesaj-) · Bayram mesajı uygulaması
- [rock-paper-scissors-web](https://github.com/mertey19/rock-paper-scissors-web) · Taş, kâğıt, makas oyunu
- [tekstil](https://github.com/mertey19/tekstil) · Mikrofiber ürün kataloğu
- [c-mlek](https://github.com/mertey19/c-mlek) · Tarsus Çömlekçilik için ürün vitrini
- [nakliye](https://github.com/mertey19/nakliye) · Nakliye teklifi ve iletişim sayfası
- [generator](https://github.com/mertey19/generator) · Jeneratör satış, kiralama ve servis sitesi
- [alperen](https://github.com/mertey19/alperen) · Birebir matematik dersleri
- [ari](https://github.com/mertey19/ari) · Kurs kütüphanesi ve eğitim kaynakları
- [gen-kalem](https://github.com/mertey19/gen-kalem) · Eğitim kurumu sitesi ve blog
- [kolej](https://github.com/mertey19/kolej) · Özel okul tanıtım sitesi
- [ahsap](https://github.com/mertey19/ahsap) · Açık hava sınıfları ve ahşap mobilya
- [gurbuz-govrek-website](https://github.com/mertey19/gurbuz-govrek-website) · Eğitim ve YKS tercih danışmanlığı
- [law](https://github.com/mertey19/law) · Hukuk bürosu sitesi
- [sneaker](https://github.com/mertey19/sneaker) · Lastikçi için hizmet ve iletişim sayfası
- [k-biwebsite](https://github.com/mertey19/k-biwebsite) · Kişisel portföy ve özgeçmiş
- [dodo-website](https://github.com/mertey19/dodo-website) · Akdeniz Kasabı ürün vitrini
- [mertey19](https://github.com/mertey19/mertey19) · Bu profilin kaynak dosyaları

</details>

[GitHub’daki tüm depolarım ↗](https://github.com/mertey19?tab=repositories)
