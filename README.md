# Karpuz Kesme Oyunu

<a href="README.md"><img src="docs/lang-tr-on.svg" alt="Türkçe" height="28"></a> <a href="README.en.md"><img src="docs/lang-en-off.svg" alt="English" height="28"></a>

Yukarıdan düşen karpuzları 30 saniye içinde tıklayarak kestiğiniz bir masaüstü oyunu. C++ ve Qt
ile yazıldı.

<img src="KarpuzApp.gif" width="600" alt="Düşen karpuzların tıklanarak kesildiği oyun kaydı">

[Tanıtım videosu](https://www.youtube.com/watch?v=IJ7QwbOhyuI) · [Medium yazısı](https://medium.com/@nazli_unay/qt-ve-c-ile-karpuz-kesme-oyunu-geli%C5%9Ftirdim-4907308bf75a)

## Nasıl oynanır?

- Karpuzlar yarım saniyede bir belirir ve aşağı düşer.
- Tıklanan karpuz kesilir ve bir puan kazandırır, ekrandan çıkan karpuz kaçırılmış sayılır.
- Süre bitince skor kaydedilir. En yüksek skor bir sonraki oyunda gösterilir.

## Nasıl çalışır?

Oyunu dört `QTimer` yürütür: karpuz oluşturma, düşürme, geri sayım ve oyunu bitirme. Tıklamaları
bir olay filtresi (event filter) yakalar. Karpuzların başlangıç yerleri `konumlar.txt`
dosyasından okunur, hatalı satırlar atlanır. Skorlar `skorlar.txt` dosyasına yazılır.

## Çalıştırma

C++17 destekli bir derleyici ve [Qt](https://www.qt.io/download) 5 gerekir.
`KarpuzKesmeOyunu.pro` dosyasını Qt Creator ile açıp çalıştırın. Görseller ve konumlar programın
içine gömülüdür, ayrıca kopyalamak gerekmez.

## Kullanılanlar

C++17, Qt Widgets

Görsel Programlama dersi için geliştirildi.

[LinkedIn](https://www.linkedin.com/in/serife-nazli-unay/) · [Medium](https://medium.com/@nazli_unay)
