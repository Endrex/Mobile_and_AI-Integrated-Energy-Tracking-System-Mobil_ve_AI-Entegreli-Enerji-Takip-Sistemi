┌──────────────────────────────────────────┐
│ 🔔 Anomaly Alerts          [2] ⚠️       │
│──────────────────────────────────────────│
│ 🔴 Living Room AC [Constant High]   ✓   │
│    Critical: Power usage as expected...  │
│    Power: 1200W | Expected: 563-938W     │
│    04:00:08                              │
│                                          │
│ 🟠 Living Room AC [Sudden Spike]    ✓   │
│    Manual anomaly triggered...           │
│    Power: 1200W | Expected: 563-938W     │
│    04:00:04                              │
└──────────────────────────────────────────┘
##EnergyWatch Project Notes
Objective
EnergyWatch is a real-time interface designed to monitor device power consumption and perform threshold-based anomaly detection.

Current Status
No external dataset is used.

Anomaly detection is based on the normal operating values of each device.

Conditions: ±25% deviation from baseline and persistence over a specific duration.

Air conditioner (AC) supports both heating and cooling modes.

All devices are selectable via a tab-based navigation.

Each device operates independently from others.

Specific settings for the AC are preserved; other devices feature selectable operating states.

A separate view and chart for Total Energy consumption have been added.

Supported Devices
Air Conditioner (AC)

Refrigerator

Washing Machine

Oven

Heater

Lighting

Anomaly Logic
A baseline power value is defined for each device.

A deviation is triggered if the measured power falls outside this baseline range.

An anomaly is generated if the deviation exceeds the 25% threshold and persists for several measurements.

The Manual Anomaly button generates a short-term but significant power spike.

Control Buttons
Simulate Anomaly: Generates power output between 3.0–4.0 kW for several measurements.

Peak Spending: Creates a one-time high-load surge.

Operating State Logic
Air Conditioner: Operates based on target temperature, outdoor temperature, mode, and fan speed.

Other Devices: (Fridge, Washer, Oven, etc.) Managed via specific states: Auto / Standby / Active / Intense.

Changing one device's state does not affect others.

"Active" and "Intense" states significantly increase the instantaneous Watt consumption.

New Views
Device View: Features the selected device's real-time power chart, gauges, and alerts.

Total Energy: Displays aggregate real-time consumption for all devices, a total energy chart, and estimated cost analysis.

Core Files
src/App.tsx — Main flow and simulation loop.

src/utils/devices.ts — Device profiles, power calculations, and anomaly logic.

src/types/index.ts — Type definitions.

src/components/DeviceSelector.tsx — Device tabs.

src/components/PowerGauge.tsx — Real-time power gauge.

src/components/RealtimeChart.tsx — Time-series chart.

src/components/AnomalyAlerts.tsx — Alert system.

src/components/AIAssistant.tsx — AI analysis section.

Running the Project
Build: npm run build

Dev Mode: May encounter issues in this environment due to Node versioning.

The application currently runs as a static site from the build output.

EvimCepte - Mobile Application Setup Guide
EvimCepte can now be run on iOS and Android using Capacitor!

Installed Packages
Capacitor 6.2.1: Cross-platform mobile framework.

iOS Support: Xcode project initialized.

Android Support: Gradle project initialized.

React + Vite: Web assets are automatically synced.

Requirements
For iOS
macOS device

Xcode 14+

CocoaPods: sudo gem install cocoapods

iOS Deployment Target: 13.0+

For Android
Android Studio

Android SDK 24+ (API 24)

Java Development Kit (JDK) 11+

Gradle 7.0+

Quick Start
1. Build and Sync
Bash
npm run build
# This command automatically:
# - Compiles web assets
# - Copies them to iOS and Android folders
# - Syncs native projects
2. iOS Development
Open in Xcode:
Bash
npm run cap:ios
# OR manually:
npx cap open ios
In Xcode: Set Team ID/Bundle ID and run (Cmd + R).

3. Android Development
Open in Android Studio:
Bash
npm run cap:android
# OR manually:
npx cap open android
In Android Studio: Connect emulator/device and click Run.

Production Builds
iOS: npm run mobile:build:ios

Android (APK): npm run mobile:build:android

Project Structure
Plaintext
ai-energy-monitoring-app/
├── src/               # React source code
├── dist/              # Compiled web assets
├── ios/               # Xcode project
├── android/           # Android Studio project
├── capacitor.config.ts # Capacitor configuration
└── package.json
# EnerjiWatch Project Notes

## Amaç
EnerjiWatch, cihazların güç tüketimini gerçek zamanlı izleyen ve eşik tabanlı anomali tespiti yapan bir arayüzdür.

## Mevcut Durum
- Veri seti kullanılmıyor.
- Anomali tespiti, cihazın normal çalışma değerine göre yapılıyor.
- %25 üst/alt sapma ve belirli süre devam etme koşulu var.
- Klimada ısıtma ve soğutma modu çalışıyor.
- Tüm cihazlar sekme gibi seçilebilir durumda.
- Cihazlar artık birbirinden bağımsız çalışma durumuna sahip.
- Klima için ayrı ayarlar korunuyor; diğer cihazlarda çalışma durumu seçilebiliyor.
- Toplam enerji için ayrı bir görünüm ve grafik eklendi.

## Desteklenen Cihazlar
- Klima
- Buzdolabı
- Çamaşır Makinesi
- Fırın
- Isıtıcı
- Aydınlatma

## Anomali Mantığı
- Cihaz için bir baz güç değeri tanımlanır.
- Ölçülen güç bu baz değerin dışına çıkarsa sapma oluşur.
- Sapma %25 sınırını aşarsa ve birkaç ölçüm sürerse anomali üretilir.
- Manuel anomali butonu kısa süreli ama belirgin bir güç patlaması üretir.

## Butonlar
- **Anomali Simüle Et**: Birkaç ölçüm boyunca 3.0–4.0 kW aralığında güç üretir.
- **Pik Harcama Yap**: Tek seferlik yüksek yük oluşturur.

## Çalışma Durumu Mantığı
- Klima: sıcaklık, dış sıcaklık, mod ve fan hızına göre çalışır.
- Buzdolabı, çamaşır makinesi, fırın, ısıtıcı, aydınlatma: Otomatik / Bekleme / Aktif / Yoğun durumları ayrı ayrı yönetilir.
- Bir cihazın çalışma durumu değiştiğinde diğer cihazlar etkilenmez.
- Aktif ve yoğun durumlarda cihazın anlık watt tüketimi yükselir.

## Yeni Görünümler
- **Cihaz Görünümü**: Seçili cihazın anlık güç grafiği, sayaçları ve uyarıları.
- **Toplam Enerji**: Tüm cihazların toplam anlık tüketimi, toplam enerji grafiği ve tahmini maliyet.

## Önemli Dosyalar
- [src/App.tsx](src/App.tsx) — Ana akış ve simülasyon döngüsü
- [src/utils/devices.ts](src/utils/devices.ts) — Cihaz profilleri, güç hesapları, anomali mantığı
- [src/types/index.ts](src/types/index.ts) — Tip tanımları
- [src/components/DeviceSelector.tsx](src/components/DeviceSelector.tsx) — Cihaz sekmeleri
- [src/components/PowerGauge.tsx](src/components/PowerGauge.tsx) — Anlık güç göstergesi
- [src/components/RealtimeChart.tsx](src/components/RealtimeChart.tsx) — Zaman serisi grafik
- [src/components/AnomalyAlerts.tsx](src/components/AnomalyAlerts.tsx) — Uyarılar
- [src/components/AIAssistant.tsx](src/components/AIAssistant.tsx) — AI analiz alanı

## Çalıştırma
- Build: `npm run build`
- Dev mod, bu ortamda Node sürümü nedeniyle sorun çıkarabiliyor.
- Uygulama şu anda derlenmiş haliyle statik sunucudan çalıştırılıyor.

## Notlar
- Rastgele dalgalanmalar azaltıldı.
- Isıtma modu, sıcaklık hedefi yükseldiğinde devreye giriyor.
- Grafiklerdeki dalgalanma minimumda tutuldu.
- Cihaz eklemek için önce profile değerleri tanımlanmalı, sonra UI tarafında sekme olarak görünmeli.

┌──────────────────────────────────────────┐
│ 🔔 Anomaly Alerts          [2] ⚠️       │
│──────────────────────────────────────────│
│ 🔴 Living Room AC [Constant High]   ✓   │
│    Critical: Power usage as expected...  │
│    Power: 1200W | Expected: 563-938W     │
│    04:00:08                              │
│                                          │
│ 🟠 Living Room AC [Sudden Spike]    ✓   │
│    Manual anomaly triggered...           │
│    Power: 1200W | Expected: 563-938W     │
│    04:00:04                              │
└──────────────────────────────────────────┘