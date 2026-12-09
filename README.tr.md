<div align="center">

# Agentic TV

**Android TV için Yapay Zekâ Destekli Sesli Asistan, Akıllı Medya Merkezi ve Modern Neo-HUD Arayüzü**

[🇬🇧 English](README.md) · **🇹🇷 Türkçe**

[![Son Sürüm](https://img.shields.io/github/v/release/yavuz21/agentic-tv?style=for-the-badge&color=38bdf8&label=Son%20S%C3%BCr%C3%BCm)](https://github.com/yavuz21/agentic-tv/releases/latest)
[![Platform](https://img.shields.io/badge/Android%20TV-11%E2%80%9314%2B-0f172a?style=for-the-badge&logo=android)](https://github.com/yavuz21/agentic-tv/releases/latest)
[![Kahve Ismarla](https://img.shields.io/badge/Kahve%20Ismarla-Buy%20Me%20a%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/muratyavuzakarsu)

<br/>

![Agentic TV Ana Ekranı](screenshots/home.png)

</div>

---

> **Dağıtım Notu:** Bu depo yalnızca resmi Android TV **APK sürümleri** ve otomatik **OTA güncellemeleri** içindir. Kaynak kodları bu depoda paylaşılmamaktadır.

## İndirme ve Kurulum

1. [Son Sürüm (v4.0)](https://github.com/yavuz21/agentic-tv/releases/latest) sayfasından **`AgenticTVLauncher.apk`** dosyasını indirin.
2. Android TV / Google TV cihazınıza kurun (USB bellek, Send Files to TV veya ADB ile).
3. **Agentic TV**'yi açın ve istenen izinleri verin (Mikrofon, Ekran Üstü Gösterim, Kamera ve ekranda tıklama/reklam atlama için Erişilebilirlik).
4. **Otomatik OTA Güncelleme:** Uygulama içinden `Ayarlar → Ana Ekran Ayarları → Güncellemeler` menüsünden yeni sürümleri doğrudan TV'nizde indirip sertifika doğrulamasıyla kurabilirsiniz.

---

## Ekran Görüntüleri

### Birleşik Kontrol Merkezi ve Ana Ekran Ayarları
Uyarlanabilir 1080p duvar kağıtları üzerinde buzlu koyu **Agentic Slate Neo-HUD** paneller, otomatik vurgu rengi ve kumanda odak çubuğu.

| Kontrol Merkezi | Ana Ekran Ayarları |
| :---: | :---: |
| ![Kontrol Merkezi](screenshots/control-center.png) | ![Ana Ekran Ayarları](screenshots/home-settings.png) |

### Kategorize Edilmiş Yapay Zekâ Asistanı Ayarları
Canlı mikrofon göstergesi, durum rozetleri, QR kurulumu ve sadeleştirilmiş gruplu ayar düzeni.

![Yapay Zekâ Asistanı Ayarları](screenshots/ai-assistant.png)

---

## Öne Çıkan Özellikler

### Çoklu Yapay Zekâ Sağlayıcıları ve Eller Serbest Asistan (`"Hey Friday"`)
- **Bulut ve Yerel Modeller:** Google Gemini, OpenAI, Anthropic Claude, OpenRouter, Groq, DeepSeek ve yerel LLM sunucuları (Ollama, LM Studio, llama.cpp, vLLM) ile uyumlu.
- **Telefon QR veya Manuel Kurulum:** API anahtarları, yerel sunucu adresleri, MCP sunucuları, IP kameralar ve `.ics` takvimleri telefon tarayıcısından QR okutarak kolayca eklenir.
- **Gerçek Zamanlı Sesli Sohbet (Live):** Desteklenen sağlayıcılarda düşük gecikmeli doğrudan sesten sese konuşma.
- **Çevrimdışı Uyandırma ve Anlık Durdurma:** Cihaz içi Sherpa-ONNX `"Hey Friday"` motoru, yazılımsal yankı giderici (AEC), mikrofon tanılama ve konuşmayı/dinlemeyi anında kesen `"Stop"` / `"Dur"` komutu.
- **16 Animasyonlu Asistan Teması:** Varsayılan *J.A.R.V.I.S. / Friday HUD* görünümü ve konuşurken kelime kelime canlı alt yazı akışı.

### Akıllı TV ve Açık Uygulama Kontrolü
- **Canlı TV Kanal Kontrolü:** *"Bir kanal ileri git"*, *"Önceki kanala geç"*, *"33. kanalı aç"* veya *"TRT Haber'i aç"* komutlarıyla doğrudan kanal değiştirme.
- **YouTube Doğrudan Oynatma:** Şarkı veya video adı söylediğinizde arama listesinde beklemeden YouTube / SmartTube üzerinde doğrudan oynatır.
- **Ekranda AI Tıklama ve Reklam Atlama:** Açık uygulamalarda *"Reklamı geç"*, *"İntroyu atla"* veya ekrandaki belirli bir düğmeye tıklama komutlarını Erişilebilirlik ile çalıştırır.
- **Ekran Kapalıyken Sesle TV Uyandırma:** Ayarlardan açılıp kapatılabilir (varsayılan: **Kapalı**).

### Bento Kartları, Kamera, USB DVR, Medya ve Aile Takvimi
- **Canlı Bento Ana Ekran Kartları:** Canlı maç skorları, altın/döviz/kripto piyasaları, hava durumu ve yapay zekânın ürettiği etkileşimli HTML5 kartları.
- **Canlı Kamera Duvarı ve Düşük RAM USB DVR:** TV'ye bağlı USB kamerayı otomatik gösterir, 12 adede kadar ağ kamerası eklenir; isteğe bağlı `:8788` yerel ağ yayını, hareket/yüz ile uyandırma ve USB belleğe döngüsel DVR kayıt özelliği sunar.
- **Medya, Takvim ve Alarmlar:** Senkron şarkı sözlü *Şimdi Çalıyor* ve DLNA medya tarayıcısı, resmî/dinî bayramları gösteren Ay/Hafta/Gün görünümlü Aile Takvimi ve gün doğumu efektli yerel alarmlar.
- **MCP Sunucu Desteği:** Streamable HTTP destekli harici MCP araçlarını ve Home Assistant sunucularını doğrudan bağlayın.

---

## Projeyi Destekle

**Agentic TV**'yi beğeniyorsanız ve geliştirilmesine katkıda bulunmak isterseniz bana bir kahve ısmarlayabilirsiniz! ☕

<div align="center">

[![Kahve Ismarla](https://img.shields.io/badge/Kahve%20Ismarla-Agentic%20TV'yi%20Destekle-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/muratyavuzakarsu)

**https://buymeacoffee.com/muratyavuzakarsu**

</div>
