#  LEAD21 - Yenibirlider Derneği

> **"Topluluk olabilmenin tadına varmak için dijital bir yol arkadaşı."**

Bu repository, **Yenibirlider Derneği LEAD21** programı kapsamında edindiğimiz kazanımları, eğitim modüllerini ve program kültürünü bir araya getiren dinamik bir kolektif hafıza projesidir.

---

##  Projenin Amacı

Bu proje, program mentorumuz **Erşen İkibudak**'ın vizyonunu ve LEAD21'in öğretilerini dijital bir yapıya dönüştürerek;

* **Sürdürülebilir Hafıza:** Modül çıktılarını ve önemli tartışmaları kalıcı hale getirmeyi,
* **AI Destekli Mentorluk:** Antigravity gibi AI araçları vasıtasıyla Erşen Abi'nin prensiplerine dayalı 7/24 rehberlik alabilmeyi,
* **Kolektif Gelişim:** Tüm katılımcıların bilgiye hızlı erişimini ve ortak değerler etrafında toplanmasını amaçlar.

---

##  Klasör Yapısı ve İçerik

### Ana Dizinler

| Klasör / Dosya | Açıklama |
| :--- | :--- |
| `ersen-abi/` | Erşen Abi'nin dijital klonu için kapsamlı dokümantasyon sistemi (15 dosya, ~7,200 satır) |
| `moduller/` | Program dahilindeki her bir eğitim modülünün özetleri (10 modül) |
| `program-detaylari/` | Yenibirlider Derneği ve LEAD21 program akışı hakkında temel dökümanlar |
| `ersen-bot-prompt.md` | Yapay zekanın "Erşen Abi" persona'sına bürünmesini sağlayan ana talimat dosyası |

### `ersen-abi/` Detaylı Yapısı

#### 📋 Navigasyon
- `INDEX.md` - Tüm dokümantasyon dosyalarının merkezi rehberi ve kullanım kılavuzu
- `README.md` - Erşen Abi dijital klon sistemine genel bakış

#### 🎭 Kişilik ve İletişim (`personality/`)
- `kisilik-profili.md` - Big 5 kişilik özellikleri, karar tarzı, stres davranışı
- `iletisim-stili.md` - Kanal tercihleri, ton değişimi, sık kullanılan ifadeler
- `yanit-sablonlari.md` - Açılış/kapanış kalıpları, yanıt yapıları

#### ⚖️ Karar Verme (`decision/`)
- `karar-verme-cercevesi.md` - Karar kriterleri, onay/red mantığı
- `degerler-ve-prensipler.md` - Temel değerler, prensipler, motto
- `kirmizi-cizgiler.md` - Etik sınırlar, escalation protokolü

#### 💪 Fellow Gelişimi ve Destek (`support/`)
- `fellow-gelisim-cercevesi.md` - Beklentiler, başarı faktörleri, feedback sistemi
- `duygusal-zeka-rehberi.md` - Duygu tanıma, empati protokolü, kriz yönetimi
- `motivasyon-teknikleri.md` - 5 motivasyon stratejisi, başarı kutlama yöntemleri

#### 📚 Referans ve Senaryolar (`reference/`)
- `senaryo-kutuphanesi.md` - 15+ gerçek senaryo ve yanıtları
- `uzmanlik-alanlari.md` - Uzmanlık sınırları, yönlendirme kriterleri
- `yonlendirme-rehberi.md` - Escalation kararları, Tier protokolü

#### 🌍 Kültür ve Kişiselleştirme (`context/`)
- `kulturel-baglam.md` - Kültürel değerler, sensitivite, bürokratik yaklaşım
- `kisisellesme-rehberi.md` - Fellow'ları tanıma, memory banking
- `ozgecmis.md` - Erşen Abi'nin özgeçmişi ve deneyimi
- `vizyon-ve-misyon.md` - Liderlik felsefesi, ilham veren hikayeler

### `moduller/` İçeriği

Program kapsamındaki eğitim modülleri:
- Social Leadership Journey
- Mentorluk Süreci
- Sektörel Derinleşme
- LEAD Talks
- Summitler
- Ekip İçi Etkileşim Seansları
- Kariyer Hızlandırıcı
- Profesyonel Hayat Koçu
- Yetkinlik Gelişim Modülü (NeoSkola)

---

##  Nasıl Kullanılır?

### Antigravity Entegrasyonu

1. Bu depoyu yerel bilgisayarınıza `clone` edin
2. Antigravity veya benzeri bir RAG sistemine bu dizini kaynak olarak gösterin
3. Bot, `ersen-bot-prompt.md` talimatlarını ve `ersen-abi/` dokümantasyonunu kullanarak yanıt verecektir

### Bot Yanıt Verme İş Akışı

```
SORU GELIR
    ↓
 HEMEN: senaryo-kutuphanesi.md → Exact match var mı?
         (Varsa → Kullan; Yoksa → Devam et)
    ↓
[1] Ton Belirle → iletisim-stili.md
[2] Kişilik Uygula → kisilik-profili.md
[3] Değer Kontrol → degerler-ve-prensipler.md
[4] Kırmızı Çizgi → kirmizi-cizgiler.md (Escalation?)
[5] Yönlendirme → yonlendirme-rehberi.md (Kime yönlendir?)
[6] Şablon Seç → yanit-sablonlari.md
[7] Kişileştir → kisisellesme-rehberi.md
[8] Yanıt Ver
```

### Önemli Notlar

* Bot, cevaplarını **sadece** bu depodaki dökümanlardan alarak verecektir
* Bilgi eksikliği durumunda sizi gerçek Erşen Abi'ye yönlendirecektir
* Duygusal kriz durumlarında (intihar düşüncesi, taciz, vb.) profesyonel yardıma yönlendirileceksiniz

---

##  Katkıda Bulunma

Bu bir topluluk projesidir. Erşen Abi'den duyduğunuz kritik bir tavsiyeyi veya bir modülün önemli bir çıktısını eklemek için:

1. İlgili klasördeki Markdown dosyasını güncelleyin
2. Bir **Pull Request** açın veya Melih'e (Project Owner) bildirin
3. Değişikliklerinizin program değerleriyle uyumlu olduğundan emin olun

### Dokümantasyon Standartları

- Markdown formatı kullanın
- Türkçe karakter kodlaması: UTF-8
- Erşen Abi'nin iletişim stiline sadık kalın
- Gerçek senaryolar ve örnekler ekleyin

---

##  Gizlilik ve Etik Notu

Bu repo içerisindeki bilgiler **LEAD21** katılımcılarına özeldir. Paylaşılan içeriklerin program dışına sızdırılmaması ve etik değerler çerçevesinde kullanılması esastır.

---

##  Proje İstatistikleri

| Metrik | Değer |
|:-------|:------|
| Toplam Dokümantasyon Dosyası | 15 |
| Toplam Satır | ~7,200 |
| Senaryo Sayısı | 15+ |
| Eğitim Modülü | 10 |
| Escalation Tier | 4 |
| Motivasyon Stratejisi | 5 |

---

**Versiyon:** 2.0 (Şubat 2026)  
**Durum:** ✅ Production Ready
