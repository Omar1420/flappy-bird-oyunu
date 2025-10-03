# 🐉 Flappy Dragon (HTML Canvas Oyunu)

Vanilla JavaScript ve HTML5 Canvas kullanılarak sıfırdan oluşturulmuş, klasik Flappy Bird konseptinin bir klonudur. Hızlı, hafif ve tamamen tarayıcı tabanlı bir oyun deneyimi sunar.

## ✨ Özellikler

- **Responsive Tasarım:** Oyun alanı, tarayıcı penceresinin boyutuna göre otomatik olarak ayarlanır.
- **Basit Kontrol:** Boşluk tuşu veya fare tıklaması/dokunma ile ejderhayı uçurma.
- **Gelişmiş Çarpışma Algılama:** Borular ve zemin/tavan ile hassas çarpışma kontrolü.
- **Ses ve Görseller:** Oyun deneyimini zenginleştiren arka plan müziği ve özel görseller (Not: Görsel ve ses dosyaları bu depoda bulunmalıdır).

## 🚀 Nasıl Oynanır?

1.  **Ejderhayı Kaldırma:** Klavyeden **Boşluk Tuşuna** basın veya fare ile ekrana **tıklayın** (Mobilde dokunun).
2.  **Amaç:** Borulara çarpmadan veya zemine düşmeden ilerlemek ve en yüksek skoru elde etmek.
3.  **Yeniden Başlatma:** Oyun bittiğinde tekrar Boşluk tuşuna veya ekrana tıklayarak oyunu anında yeniden başlatabilirsiniz.

## 🛠️ Kurulum ve Çalıştırma

Bu proje sadece HTML, JavaScript ve görsellerden oluştuğu için herhangi bir derleme aracı gerektirmez.

1.  Bu depoyu bilgisayarınıza indirin (`git clone ...`).
2.  Tüm görsel ve ses dosyalarının (`rt.jpg`, `dragon.png`, `br.png`, `background.mp3`) `index.html` dosyası ile aynı klasörde olduğundan emin olun.
3.  `index.html` dosyasını tarayıcınızda açın. Hepsi bu!

## 🧑‍💻 Kodlama Detayları

Oyunun temel mekanikleri aşağıdaki gibidir:

- **Ejderha Fiziği:** Yer çekimi (`gravity`) ve sıçrama kuvveti (`lift`) değişkenleri ile gerçekçi düşüş/yükseliş simüle edilir.
- **Boruların Oluşturulması:** Borular, belirli kare aralıklarında (`frame % 175`) rastgele yüksekliklerde oluşturulur ve sola doğru kaydırılır.
- **Çarpışma:** **Bounding Box** (Sınır Kutusu) yöntemi kullanılarak ejderha ve borular arasındaki kesişme anı kontrol edilir.