
## EnergyWatch

**EnergyWatch** is a high-fidelity, real-time energy monitoring dashboard and anomaly detection system for smart households. Integrated with **Capacitor**, it provides a seamless cross-platform experience on Web, iOS, and Android.

---

## 🔔 Anomaly Status Overview
> **🔴 Living Room AC [Constant High]**  
> *Critical: Power usage exceeds safety thresholds.*  
> **Power:** 1200W | **Expected Range:** 563W - 938W  
> *Timestamp: 04:00:08*
>
> **🟠 Living Room AC [Sudden Spike]**  
> *Manual anomaly simulation triggered.*  
> **Power:** 1200W | **Expected Range:** 563W - 938W  
> *Timestamp: 04:00:04*

---

##  Key Features

###  Real-Time Monitoring
*   **Independent Device Tracking:** Monitor AC, Refrigerator, Washer, Oven, Heater, and Lighting independently.
*   **Dynamic Calculations:** Power consumption adapts based on device states (e.g., Heating vs. Cooling mode for AC).
*   **Aggregate Insights:** Total energy consumption view with estimated cost analysis.

###  Smart Anomaly Detection
*   **Threshold-Based:** Automatically detects deviations exceeding **±25%** of the baseline.
*   **Persistence Logic:** Anomalies are only triggered if the deviation persists over several measurement cycles to avoid false positives.
*   **Simulation Tools:** Built-in buttons to simulate "Anomalies" or "Peak Loads" for testing.

### Cross-Platform Support
*   **Web:** High-performance React + Vite stack.
*   **Mobile:** Powered by **Capacitor 6.2.1** for native iOS and Android builds.

---

## Project Structure (Core Files)

| File Path | Description |
| :--- | :--- |
| `src/App.tsx` | Main application logic and simulation loop. |
| `src/utils/devices.ts` | Device profiles, power math, and anomaly logic. |
| `src/components/PowerGauge.tsx` | Real-time gauge visualization. |
| `src/components/RealtimeChart.tsx` | Time-series power data visualization. |
| `src/components/AIAssistant.tsx` | AI-driven energy analysis and assistant area. |

---

##Installation & Setup

### Web
```bash
npm install
npm run build
```
### Mobile (iOS & Android)
1. **Build Assets:** `npm run build` (Compiles web assets).
2. **Sync:** `npx cap sync` (Copies assets to native platforms).
3. **iOS:** `npx cap open ios` (Requires Xcode).
4. **Android:** `npx cap open android` (Requires Android Studio).

---

# 🇹🇷 EnerjiWatch Proje Notları (Türkçe Açıklama)

## Amaç
EnerjiWatch, cihazların güç tüketimini gerçek zamanlı izleyen ve eşik tabanlı anomali tespiti yapan bir arayüzdür.

## Mevcut Durum ve Mantık
* **Anomali Tespiti:** Cihazın normal çalışma değerine göre, %25 üst/alt sapma ve belirli süre devam etme koşuluyla yapılır.
* **Cihaz Bağımsızlığı:** Tüm cihazlar (Klima, Buzdolabı, Çamaşır Makinesi vb.) birbirinden bağımsız çalışma durumuna sahiptir.
* **Klima Modları:** Sıcaklık hedefi yükseldiğinde ısıtma modu devreye girer; mod ve fan hızına göre dinamik çalışır.
* **Toplam Enerji:** Tüm cihazların toplam tüketimi, grafikler ve tahmini maliyet analizi ayrı bir görünümde sunulur.

## Mobil Kurulum (EvimCepte)
Uygulama **Capacitor 6.2.1** altyapısı kullanılarak iOS ve Android platformları için mobil uyumlu hale getirilmiştir.
* **iOS:** Xcode 14+ ve macOS gerektirir; deployment target 13.0 olarak belirlenmiştir.
* **Android:** Android Studio, SDK 24+ ve JDK 11+ gereksinimleri bulunmaktadır.
* **Güncelleme:** `npm run build` komutu web varlıklarını derler ve otomatik olarak mobil klasörlere senkronize eder.

## Önemli Notlar
* **Geliştirme:** Dev mod, ortamdaki Node sürümü nedeniyle sorun çıkarabildiğinden uygulama statik sunucu üzerinden çalıştırılmaktadır.
* **Grafikler:** Rastgele dalgalanmalar minimize edilmiş ve anlık güç göstergeleri optimize edilmiştir.
* **Güvenlik:** `src/components/AIAssistant.tsx` dosyası yapay zeka analiz alanını yönetir; hassas anahtarların yönetimine dikkat edilmelidir.
