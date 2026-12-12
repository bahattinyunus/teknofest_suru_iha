<!-- TEKNOFEST-REPOSITORY-NAME:START -->
> **Canonical repository:** `teknofest-suru-iha-suru-zekasi`
<!-- TEKNOFEST-REPOSITORY-NAME:END -->

<p align="center">
  <a href="https://www.teknofest.org/">
    <img src="https://img.shields.io/badge/TEKNOFEST_PROJECT-ARAT_DYNAMICS-0B3D91?style=for-the-badge" alt="TEKNOFEST Project by Arat Dynamics" />
  </a>
</p>

<div align="center">

<img src="visionary_swarm_banner.png" alt="TEKNOFEST Sürü İHA Komuta Merkezi" width="100%">

# 🚁 TEKNOFEST SÜRÜ ZEKASI KOMUTA MERKEZİ
### Sürü İHA (Swarm UAV) • "Gökyüzünde Takım Oyunu"

[![Lisans](https://img.shields.io/badge/LISANS-MIT-00E5FF?style=for-the-badge&logo=open-source-initiative&logoColor=white)](LICENSE)
[![Sürüm](https://img.shields.io/badge/SURUM-v1.7.0-00E5FF?style=for-the-badge&logo=git&logoColor=white)](CHANGELOG.md)
[![Testler](https://img.shields.io/badge/TESTLER-51%20GECTI-00E5FF?style=for-the-badge&logo=pytest&logoColor=white)](.github/workflows/ci.yml)
[![Durum](https://img.shields.io/badge/SISTEM-OPERASYONEL-00E5FF?style=for-the-badge&logo=ros&logoColor=white)](https://github.com/bahattinyunus/teknofest-suru-iha-suru-zekasi)
[![Çerçeve](https://img.shields.io/badge/CEKIRDEK-ROS2_HUMBLE-00E5FF?style=for-the-badge&logo=ros&logoColor=white)](https://docs.ros.org/en/humble/)
[![Simülasyon](https://img.shields.io/badge/SIM-GAZEBO-00E5FF?style=for-the-badge&logo=gazebo&logoColor=white)](https://gazebosim.org/)
[![Konteyner](https://img.shields.io/badge/KONTEYNER-DOCKER-00E5FF?style=for-the-badge&logo=docker&logoColor=white)](Dockerfile)

</div>

---

## 🌍 Küresel Sürü Zekası Ekosistemi
**"Dünyadaki Benzer Yarışmalar, Araştırma Laboratuvarları ve Açık Kaynak Projeler"**

Bu proje, küresel sürü robotatiği topluluğunun bir parçasıdır. Aşağıda, dünya çapındaki önemli kaynaklar kategorize edilerek listelenmiştir:

### 🏆 Prestijli Yarışmalar (Global Competitions)
| Yarışma / Organizasyon | Ülke / Bölge | GitHub Repo / Kaynak Kod |
| :--- | :--- | :--- |
| **MBZIRC Maritime Grand Challenge** | BAE | 🔗 [osrf/mbzirc](https://github.com/osrf/mbzirc) |
| **DARPA OFFSET (Swarm Experiment)** | ABD | 🔗 [niwcpac/mole](https://github.com/niwcpac/mole) |
| **IARC (International Aerial Robotics)** | Küresel | 🔗 [ICRS/IARC](https://github.com/ICRS/IARC) |
| **IMAV (Int. Micro Air Vehicle)** | Küresel | 🔗 [imav2022_nanocopter](https://github.com/tristandijkstra/imav2022) |
| **Swarm-UAV Competition** | Küresel | 🔗 [okantorun/Swarm-UAV](https://github.com/okantorun/Swarm-UAV) |
| **Swarm-Rescue (Search & Rescue)** | Küresel | 🔗 [ArkhamKnightGPC/drone-swarm-psc](https://github.com/ArkhamKnightGPC/drone-swarm-psc) |
| **CopterHack (Swarm-in-Blocks)** | Küresel | 🔗 [swarm-in-blocks](https://github.com/intelligent-soft-robotics/swarm-in-blocks) |

### 🔬 Akademik Araştırma Laboratuvarları (Research Labs)
| Laboratuvar / Proje | Kurum | Odak Alanı / Repo |
| :--- | :--- | :--- |
| **GRASP Lab** | UPenn | 🔗 [Multi-Robot Systems](https://github.com/grasp-irl) |
| **HeRoLab** | University of Georgia | 🔗 [heroswarmv2](https://github.com/herolab-uga/heroswarmv2) |
| **Swarm Lab** | UC Berkeley | 🔗 [Open Source Swarms](https://theswarmlab.com/) |
| **Marine Robotics Group** | MIT | 🔗 [The Thoroughbreds](https://github.com/MarineRoboticsGroup/SwarmRobot) |

### 💻 Açık Kaynak Sürü Yazılımları (Open Source Software)
| Proje İsmi | Tip | GitHub Link |
| :--- | :--- | :--- |
| **Awesome Swarm Drones** | Kürasyon | 🔗 [awesome-swarm-drones](https://github.com/awesomelistsio/awesome-swarm-drones) |
| **SwarmJS** | Simülatör | 🔗 [m-abdulhak/SwarmJS](https://github.com/m-abdulhak/SwarmJS) |
| **pyswarming** | Araç Seti | 🔗 [mrsonandrade/pyswarming](https://github.com/mrsonandrade/pyswarming) |
| **RoboMaster TT Swarm** | SDK / Driver | 🔗 [tianbot/rmtt_ros](https://github.com/tianbot/rmtt_ros) |
| **Crazyflie Firmware** | Firmware | 🔗 [bitcraze/crazyflie-firmware](https://github.com/bitcraze/crazyflie-firmware) |

### 📊 Teknik Karşılaştırma ve Rakip Analizi (Technical Benchmarking)
Sürü sistemleri, kullanım amacı ve teknoloji yığınına göre üç ana segmente ayrılmaktadır:

| Özellik | **Düşük Maliyetli / Eğitim** (Tello/RoboMaster) | **Yüksek Hassasiyetli / Ar-Ge** (Crazyflie/Crazyswarm) | **Endüstriyel / Karmaşık Görev** (PX4/MAVSDK) |
| :--- | :--- | :--- | :--- |
| **Donanım Platformu** | DJI Tello Talent (ESP32) | Bitcraze Crazyflie (STM32) | Pixhawk / Custom UAV |
| **Lokalizasyon** | ToF Sinyal / Wi-Fi | Motion Capture / Lighthouse | GPS / RTK / Vision-based |
| **Kontrol Mimarisi** | Merkezi (Station Mode) | Merkezi/Dağıtık (ROS) | Dağıtık (MAVLink/DDS) |
| **Simülasyon** | Gazebo / DroneBlocks | Crazyswarm Simulator | Gazebo / AirSim / SITL |
| **Öne Çıkan Gücü** | Kolay Kurulum / Blok Kodlama | İç Mekan Hassasiyeti (mm bazlı) | Ölçeklenebilirlik / Dış Mekan |

### 💡 Yeni Nesil Sürü Algoritmaları (SOTA Algorithms)
Rakiplerin ve global projelerin kullandığı en güncel Sürü Zekası yaklaşımları:

1.  **Bio-inspired Flocking**: Reynolds' Boids (Ayrılma, Hizalanma, Birleşme) algoritmalarının gelişmiş versiyonları.
2.  **Decentralized Coordination (MANET)**: Merkezi bir lider olmadan, İHA'lar arası doğrudan veri alışverişi (Mesh Net).
3.  **Autonomous Reallocation**: Bir İHA devre dışı kaldığında, sürünün otomatik olarak formasyonunu ve görevini güncellemesi.
4.  **Neural Swarm Networks**: Karmaşık çevresel engellerden kaçınmak için derin pekiştirmeli öğrenme (DRL) tabanlı navigasyon.
5.  **Stigmergy-based Search**: Böceklerin feromon bırakma davranışından esinlenen alan tarama algoritmaları.

### 🎯 Global Standartlar ve Performans Metrikleri (KPIs)
Projemiz, **DARPA OFFSET** ve **MBZIRC** gibi üst düzey yarışmaların belirlediği global başarı kriterleri ile uyumlu olarak geliştirilmektedir:

| Metrik Grubu | KPI Tanımı | Hedef / Standart |
| :--- | :--- | :--- |
| **Operasyonel Verim** | **Exploration Ratio (Alan Tarama)** | %95+ kapsama kapasitesi |
| **Sürü Dayanıklılığı** | **Robustness (Sağlamlık)** | %25 araç kaybında dahi görev devamlılığı |
| **Hız ve Yanıt** | **Convergence Time** | Görev hedefine kilitlenme süresinin optimizasyonu |
| **İletişim** | **Bandwidth Efficiency** | Minimum veri yükü ile maksimum koordinasyon |
| **Otonomi** | **Decision Latency** | Dinamik engellere karşı <500ms tepki süresi |

### 🌍 Global Hizalanma (International Alignment)
- **Framework Uyumluluğu**: ROS 2 ve MAVLink standartlarında tam uyumluluk.
- **Modülerlik**: DARPA'nın "Agile Sprints" metodolojisine benzer hızlı prototipleme mimarisi.
- **Denial-Resilience**: GNSS-denied (GPS'siz) ortamlarda otonom navigasyon hedefleri.

### 📐 Matematiksel Temeller (Mathematical Foundations)
Sürü koordinasyonu, grafik teorisi ve dinamik sistemlerin birleşimine dayanır:

1.  **Laplacian Konsensüs**: İHA'lar arası durum (konum/hız) anlaşması:
    $$\dot{x}_i = - \sum_{j \in N_i} a_{ij} (x_i - x_j)$$
    *Burada $L = D - A$ (Laplacian Matrisi), sistemin yakınsama hızını ve kararlılığını belirler.*

2.  **Yapay Potansiyel Alanları (APF)**:
    - **Cezbedici Güç ($U_{att}$)**: Hedefe yönelim.
    - **İtici Güç ($U_{rep}$)**: Engel ve İHA arası çarpışma önleme.
    $$F_{total} = -\nabla U_{att} - \nabla U_{rep}$$

### 🛡️ Siber-Fiziksel Güvenlik (Cyber-Physical Security)
Elektronik Harp (EW) koşullarında sürünün operasyonel sürekliliği için uygulanan stratejiler:

- **GNSS Spoofing & Teleportation Tespiti**: Kinematik kısıt kontrolü (anlık hız > 25 m/s veya irtifa limit dışı durumları).
- **Byzantine Fault Isolation**: Sürü içindeki sahtelenmiş ("malicious") düğümlerin, konsensüs dışı hareketlerinden otomatik tespiti ve sürüden dışlanması.
- **Autonomous Fail-Safe**: Haberleşme karartması durumunda otomatik **Return-to-Launch (RTL)** geçişi.

### 📡 Haberleşme Mimarisi: MAVLink 2 vs DDS
Sistemimiz, hibrit bir haberleşme katmanı kullanmaktadır:

| Özellik | **MAVLink 2** | **ROS 2 (DDS)** |
| :--- | :--- | :--- |
| **Kullanım** | Telemetri & Düşük Seviye Komut | Dağıtık İşlem & Sensör Paylaşımı |
| **Güvenlik** | Message Signing (HMAC-SHA256) | TLS/DTLS Encryption |
| **Verimlilik** | Yüksek (Minimal Overhead) | Esnek (High Throughput) |
| **Kritiklik** | Real-time Kontrol Döngüsü | Üst Seviye Görev Planlama |

### 📈 Sürdürülebilirlik & İş Modeli (Business Model)
Projemiz sadece teknik bir başarı değil, aynı zamanda ticarileşme potansiyeli yüksek bir girişimdir:

#### **SWOT Analizi**
| **Güçlü Yönler (S)** | **Zayıf Yönler (W)** |
| :--- | :--- |
| Hibrit haberleşme katmanı (MAVLink+DDS) | Yüksek donanım maliyetleri |
| Gelişmiş siber-güvenlik protokolleri & IDS | GPS bağımlılığı (şimdilik) |
| **Fırsatlar (O)** | **Tehditler (T)** |
| Teknofest Girişim Programı desteği | Hızlı teknolojik eskime |
| Genişleyen otonom tarım ve lojistik pazarı | Değişen UAV regülasyonları |

#### **Değer Önerisi (Value Proposition)**
- **Decentralized Reliability**: Tek bir İHA kaybında dahi operasyonu durdurmayan otonom yapı.
- **Security-First**: Sinyal karıştırma ve sahteciliğe karşı entegre savunma.
- **Scalable Framework**: 10'dan 100'e kadar İHA'yı destekleyen esnek mimari.

---

## 🌐 Görev Tanımı
**"Uçuşta Birlik, Sayılarda Zeka"**

Bu depo, **Teknofest Sürü İHA Yarışması** için tasarlanmış **Elit Sürü Zekası Sistemi**ni barındırır. Otonom drone koordinasyonu, formasyon uçuşu ve görev icrası için gelişmiş merkeziyetsiz algoritmalar uygular.

### 🧠 Nöral Sürü Ağı
Sistemimiz, biyolojik sürü davranışlarını taklit eden yapay sinir ağları ile güçlendirilmiştir. Her bir İHA, çevresini algılar ve sürünün geri kalanıyla gerçek zamanlı veri paylaşır.

![Nöral Ağ Görselleştirmesi](swarm_neural_network_viz.png)

---

Her bir sürü elemanı, yüksek manevra kabiliyetine sahip, sensör füzyonu ile donatılmış özel bir İHA prototipidir.

| Bileşen | Model / Teknik Özellik | Rol / Görev |
| :--- | :--- | :--- |
| **Uçuş Kontrolcü** | Orange Cube+ (OrangeBox) | Real-time stabilizasyon & MAVLink |
| **Tamamlayıcı Bilgisayar** | NVIDIA Jetson Orin Nano | Sürü zekası, SLAM & Obje Tespiti |
| **Haberleşme Modülü** | Herelink Blue / RFD900x | Uzun menzilli Mesh veri linki |
| **Konumlandırma** | Here3+ RTK GPS / Optical Flow | Santimetrik hassasiyette konumlandırma |
| **Güç Sistemi** | 4S/6S LiPo + T-Motor Ecosystem | Endüstriyel verimlilik & güç yönetimi |
| **Sensör Füzyonu** | RPLIDAR A3 + Depth Camera | Dinamik engel kaçınma & 3D Haritalama |

![Drone Teknik Şeması](drone_blueprint_schematic.png)

---

## 🏗️ Sistem Mimarisi: KOVAN (THE HIVE)

Sistem, düğüm arızalarına ve dinamik çevresel değişikliklere karşı dayanıklı, **Merkeziyetsiz Lider-Takipçi** mimarisi üzerinde çalışır.

```mermaid
graph TD
    A[Görev Kontrol] -->|Talimatlar| B(Sürü Lideri)
    B -->|Koordinasyon| C(Takipçi 1)
    B -->|Koordinasyon| D(Takipçi 2)
    B -->|Koordinasyon| E(Takipçi 3)
    C <-->|Mesh Ağı| D
    D <-->|Mesh Ağı| E
    E <-->|Mesh Ağı| C
    
    style A fill:#1a1a1a,stroke:#00E5FF,stroke-width:2px,color:#fff
    style B fill:#003366,stroke:#00E5FF,stroke-width:2px,color:#fff
    style C fill:#001a33,stroke:#00E5FF,stroke-width:1px,color:#ccc
    style D fill:#001a33,stroke:#00E5FF,stroke-width:1px,color:#ccc
    style E fill:#001a33,stroke:#00E5FF,stroke-width:1px,color:#ccc
```

### 🔹 Çekirdek Modüller
| Modül | Dosya / Dizin | Protokol / Görev | Durum |
| :--- | :--- | :--- | :--- |
| **Algoritmik Motor** | `swarm_core/algorithms.py` | Boids, Formasyon, APF, SAR, IDS, Lider Seçimi, MATA & Yörünge | 🟢 **AKTİF** |
| **Sensör Füzyonu & EKF** | `swarm_core/sensor_fusion.py` | 9-Durumlu Genişletilmiş Kalman Filtresi, GNSS-Denied Ölü Seyir & UWB Füzyon | 🟢 **AKTİF** |
| **RVO Çarpışma Önleme** | `swarm_core/rvo_avoidance.py` | 3D Reciprocal Velocity Obstacle (RVO) Titreşimsiz Karşılıklı Kaçınma | 🟢 **AKTİF** |
| **Ad-Hoc Mesh Ağı** | `swarm_core/mesh_network.py` | RF Yayılımı (RSSI), Çok Atlamalı Yönlendirme & EW Karıştırma | 🟢 **AKTİF** |
| **Hassas Müdahale** | `swarm_core/precision_engagement.py` | Hedef Yaklaşımı, Dikey İniş, Yük Bırakma & Tekrar Katılım | 🟢 **AKTİF** |
| **Görsel Algılama (CV)** | `swarm_core/vision_pipeline.py` | Pinhole Kamera Projeksiyonu, QR & Hedef Jeolokasyonu | 🟢 **AKTİF** |
| **Komuta Düğümü** | `swarm_core/node_commander.py` | Heterojen Sürü (Scout, Relay, Interceptor) Otonom Kontrol | 🟢 **AKTİF** |
| **Sürü Yönetim CLI** | `swarm_core/cli.py` | Filo Durumu, Görev Değişimi, Hakem Skor Simülasyonu & Benchmark | 🟢 **AKTİF** |
| **Web Yer İstasyonu (GCS)** | `swarm_core/web_gcs.py` | HTML5 Taktik Radar, EKF Durumu, Canlı Hakem Skoru & Hedef İhalesi | 🟢 **AKTİF** |
| **Hakem Köprüsü & Skor** | `swarm_core/referee_bridge.py` | TEKNOFEST Hakem UDP Köprüsü & Otomatik Görev Puanlama Motoru | 🟢 **AKTİF** |
| **Canlı Telemetri** | `swarm_core/dashboard.py` | Terminal Tabanlı Kütle Merkezi & Dağılım İzleme | 🟢 **AKTİF** |
| **Görev Analizi** | `swarm_core/analyze_mission.py` | Post-Process KPI, Markdown & JSON Raporlama | 🟢 **AKTİF** |
| **Hızlı SITL Simülatörü** | `swarm_simulation/mock_sitl_bridge.py` | Hafif 6-DoF Kinematik & LiDAR Işın Simülasyonu | 🟢 **AKTİF** |
| **3D Yarışma Arenası** | `swarm_simulation/worlds/` | Gazebo Teknofest Engel & Kule Parkuru Dünyası | 🟢 **AKTİF** |
| **Sürekli Entegrasyon** | `.github/workflows/` | Pytest (51/51 Test) & ROS 2 Humble CI | 🟢 **AKTİF** |

---

### 🗺️ Geliştirme Yol Haritası (Roadmap)

```mermaid
flowchart LR
    subgraph S1["Faz 1: Hazırlık & Ar-Ge"]
        A["Mimari & Matematiksel Modelleme"] --> B["Sürü Çekirdek Algoritmaları"]
    end
    subgraph S2["Faz 2: Teknofest 2025"]
        C["Gazebo & SITL Entegrasyonu"] --> D["Saha Testleri & Görev İcrası"]
    end
    subgraph S3["Faz 3: Swarm-to-Swarm (2026)"]
        E["Heterojen Sürü İşbirliği"] --> F["Dinamik Ad-Hoc Mesh Ağı"]
    end
    subgraph S4["Faz 4: Tam Otonomi (2027)"]
        G["Kendi Kendini İyileştiren Sürü & Uç Zeka"]
    end
    B --> C
    D --> E
    F --> G
```

---

## 🛠️ Teknolojik Cephanelik

**Komuta Merkezi**, hassasiyet ve güvenilirliği sağlamak için son teknoloji bir yığın kullanır.

- **İşletim Sistemi**: Ubuntu 22.04 LTS (Jammy Jellyfish) / Windows 11 WSL2
- **Ara Katman**: ROS 2 Humble Hawksbill
- **Simülasyon**: Gazebo Garden / Classic
- **Uçuş Kontrol**: PX4 Autopilot / ArduPilot
- **Konteynerizasyon**: Docker & Docker Compose
- **Test ve Kalite**: Pytest (19 Birim Testi), Flake8 Linting

---

## 🚀 Kurulum Protokolleri

### ⚡ Hızlı Başlangıç (Docker)
Sürü Simülasyonunu konteynerize edilmiş bir ortamda başlatın:

```bash
# Depoyu klonlayın
git clone https://github.com/bahattinyunus/teknofest-suru-iha-suru-zekasi.git

# Komuta Merkezine girin
cd teknofest-suru-iha-suru-zekasi

# Sürüyü konuşlandırın
docker-compose up --build
```

### 🔧 Manuel Kurulum (Yerel ROS 2)
Gerekli Python ve ROS bağımlılıklarını yükleyin:
```bash
# Python bağımlılıklarını kurun
pip install -r requirements.txt

# ROS 2 çalışma alanını derleyin
colcon build --symlink-install

# Ortamı kaynak gösterin
source install/setup.bash

# Sürü Komuta filosunu başlatın
ros2 launch swarm_core swarm.launch.py num_drones:=5 formation_type:=V_SHAPE mission_mode:=BOIDS
```

### 🛰️ Görev Modları (Mission Modes)
Sürü, 5 farklı operasyonel mod arasında dinamik olarak geçiş yapabilir:

1. **`BOIDS`**: Reynolds Flocking (Ayrılma, Hizalanma, Birleşme ve Hedef Çekimi).
2. **`FORMATION`**: Lider-Takipçi formasyon uçuşu. Desteklenen geometriler:
   - `V_SHAPE` (V Formasyonu)
   - `LINE` (Yan Yana Hat Formasyonu)
   - `COLUMN` (Arka Arkaya Kolon Formasyonu)
   - `CIRCLE` (Çevre Koruma Çemberi)
   - `GRID` (2D Matris Formasyonu)
3. **`SEARCH`**: Arama-Kurtarma için Arşimet Spirali (`SPIRAL`) veya Lawnmower (`LAWNMOWER`) taraması.
4. **`APF`**: LiDAR ve mesafe sensörü destekli Yapay Potansiyel Alanı ile engel sakınımı.
5. **`RTL`**: İletişim kopmasında veya düşük bataryada otonom üsse dönüş (Fail-Safe).

*Çalışma anında görev modu değiştirme:*
```bash
ros2 param set /drone_1/swarm_commander_1 mission_mode FORMATION
ros2 param set /drone_1/swarm_commander_1 formation_type V_SHAPE
```

### 🌐 Web Tabanlı Taktik Yer Kontrol İstasyonu (Web GCS)
Sürüyü herhangi bir harici bağımlılık gerektirmeden modern HTML5/Canvas taktik radar üzerinden 2D/3D harita ile izlemek ve interaktif komutlar göndermek için:
```bash
# Web GCS sunucusunu başlatın (Port 8080)
ros2 run swarm_core web_gcs
# Veya saf Python ile: python3 -m swarm_core.web_gcs
```
Tarayıcınızdan açın: `http://localhost:8080`  
*Özellikler:* Canlı radar göstergesi, 5 İHA filo telemetri kartları, dinamik formasyon seçimi, acil RTL butonu ve hedef tespit paneli.

### 📡 TEKNOFEST Hakem Sunucusu Köprüsü (Referee Bridge)
Yarışma hakem sunucusuna resmi telemetri ve hedef tespit paketlerini (`TELEMETRI`, `HEDEF_TESPIT`) iletmek için:
```bash
ros2 run swarm_core referee --ros-args -p team_id:=1453 -p server_ip:=127.0.0.1 -p server_port:=5005
```

### ⚡ Hızlı Çoklu İHA Simülasyonu (Fast Mock SITL)
Ağır Gazebo grafik arayüzüne ihtiyaç duymadan hafif ve hızlı test yapmak için dahili 6-DoF kinematik simülatör:
```bash
ros2 run swarm_simulation mock_sitl --ros-args -p num_drones:=5
```

### 🖥️ Canlı Telemetri Paneli (Command Dashboard)
Terminal üzerinden sürü kütle merkezini, yayılım yarıçapını ve bağlantı sağlığını izlemek için:
```bash
ros2 run swarm_core dashboard
```

### 📊 Görev Sonrası Analiz & Raporlama (Post-Mission Analysis)
Görev sırasında kaydedilen JSON telemetri verisini analiz edip profesyonel Markdown veya JSON raporu üretin:
```bash
python3 src/swarm_core/swarm_core/analyze_mission.py mission_log_drone_1_*.json \
    --report gorev_raporu.md \
    --export-summary ozet.json
```

### 💻 Sürü Yönetim CLI, Hakem Puanlama & Hız Testi (Swarm CLI)
Sürüyü komut satırından yönetmek, formasyonları değiştirmek ve gerçek zamanlı işlem hızını test etmek için:
```bash
# Filo ve lider durumunu görüntüleyin
ros2 run swarm_core cli status

# Formasyon veya görev değiştirin
ros2 run swarm_core cli formation V_SHAPE
ros2 run swarm_core cli mission SEARCH

# TEKNOFEST hakem puanlama simülasyonunu çalıştırın
ros2 run swarm_core cli score-eval

# Algoritmik performans testi (Boids, RVO-3D, EKF, Görev Dağıtımı, Geofence)
ros2 run swarm_core cli benchmark
```

---

## 🧪 Birim Testleri & Kalite Güvencesi
Sürü algoritmaları, 9-durumlu EKF sensör füzyonu, RVO-3D çarpışma önleme, ad-hoc mesh ağı, hassas hedef müdahalesi, lider seçimi, MATA görev dağıtımı, pinhole kamera projeksiyonu, geofence, hakem skorlama ve fizik dinamikleri 51 kapsamlı birim testi ile doğrulanmaktadır:
```bash
pytest -v
```

---

## 👨‍✈️ Amiral & Mimar

<div align="center">

| **Bahattin Yunus Çetin** |
| :---: |
| **BT Mimarı | Trabzon, Türkiye** |
| 🎓 *Sürü Zekası Ağının Vizyoneri* |
| 🔗 [GitHub](https://github.com/bahattinyunus) • [LinkedIn](https://linkedin.com/in/bahattinyunus) |

</div>

---

## 🤝 Sürüye Katıl
Kovan her zaman genişliyor. **Kolektif Zeka**ya katkıda bulunmak istiyorsanız, lütfen protokollerimize bakın.

- **[CONTRIBUTING.md](CONTRIBUTING.md)**: Kod gönderme protokolü.
- **[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)**: Etkileşim kuralları.

---

<div align="center">

*"Bütün, parçaların toplamından daha büyüktür."*  
**© 2025 Teknofest Sürü İHA Takımı. Tüm Sistemler Çevrimiçi.**

</div>
<p align="center">
  <img src="https://img.shields.io/badge/Powered%20By-TEKNOFEST-red?style=for-the-badge&logo=rocket&logoColor=white" alt="TEKNOFEST Support">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TEKNOFEST-2026-0B3D91?style=for-the-badge&logoColor=white" alt="TEKNOFEST 2026" />
  <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-111827?style=for-the-badge" alt="Arat Dynamics Engineering" />
</p>

<h3 align="center">TEKNOFEST Projesi</h3>

<p align="center">
  <strong>İnovasyon · Mühendislik · Geleceğin Teknolojileri</strong><br/>
  <sub>Designed &amp; engineered by <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a></sub><br/>
  <sub>Bahattin Yunus ÇETİN</sub>
</p>

<p align="center">
  <a href="https://www.teknofest.org/">TEKNOFEST</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ARAT-DYNAMICS">Arat Dynamics</a>
</p>
