# Trigonometri Paneli

11. sınıf Maarif Modeli matematik müfredatına (3. Tema: Nicelikler ve Değişimler) uygun, tek dosyalık (`index.html`) web uygulaması.

Üç araç tek sayfada, sekme yapısıyla çalışır. Formüller LaTeX (KaTeX) ile çizilir, sayfa kaydırılmaz.

**Canlı demo:** https://farukylmz0550.github.io/trigonometri-paneli/

![Ekran görüntüsü](assets/ekran-goruntusu.png)

## Araçlar

### 1. Pi ↔ Derece Çevirici

İkinci alan radyanın ondalık değeri değil, **kaç π** olduğunu gösterir.

| Pi (π katı) | Derece |
| --- | --- |
| $1\pi$ | $180^\circ$ |
| $\frac{1}{2}\pi$ | $90^\circ$ |
| $\frac{1}{3}\pi$ | $60^\circ$ |
| $\frac{3}{2}\pi$ | $270^\circ$ |
| $2\pi$ | $360^\circ$ |

- Pi alanına `1` yazmak $1\pi$ demektir; `0,5`, `π/3`, `3π/2` gibi ifadeler de kabul edilir.
- Derece girince π katı kesir (veya ondalık) olarak yazılır: örn. $60^\circ = \frac{1}{3}\pi$.
- Temel eşitlik: $180^\circ = 1\pi$ — pi katsayısı = derece / 180.

### 2. Açı ↔ Esas Ölçü Çevirici

- Yönlü açı: saat yönünün tersi pozitif, saat yönü negatif.
- Esas ölçü $[0^\circ, 360^\circ)$ (radyanda $[0, 2\pi)$) aralığındaki eşdeğerdir:
  $$\alpha = \text{esas} + k\cdot 2\pi \qquad (k \in \mathbb{Z})$$
- Adım adım çözüm gösterilir; örn. $750^\circ = 2\cdot360^\circ + 30^\circ \Rightarrow 30^\circ = \frac{\pi}{6}$.
- Birim çemberde $P(\cos\alpha, \sin\alpha)$ noktası canlı çizilir; bölge bilgisi ile birlikte $\sin\alpha$, $\cos\alpha$, $\tan\alpha$, $\cot\alpha$ değerleri verilir (tanımsız oldukları yerlerde ayrıca belirtilir).

### 3. Asal Sayı Kontrol Programı

- Asal / bileşik ayrımı, çarpanlarına ayrılış (örn. $36 = 2^2 \times 3^2$), bölen sayısı ve en yakın asal sayılar.
- Çok büyük sayılar desteklenir: Miller–Rabin asallık testi ve Pollard'ın Rho çarpanlara ayırma algoritması (BigInt ile).
- $0$, $1$ ve negatif sayılar için özel açıklamalar.

## Kullanım

Kurulum gerekmez; `index.html` dosyasını tarayıcıda açmanız yeterli. İsterseniz yerel sunucuyla da çalıştırabilirsiniz:

```bash
python3 -m http.server 8000
# sonra tarayıcıda: http://localhost:8000
```

> Formüller KaTeX ile çizildiği için ilk açılışta internet bağlantısı gerekir (CDN'den yüklenir). İnternet yoksa formüller düz metin olarak görünür; hesaplamaların kalanı çevrimdışı çalışır. Tüm hesaplamalar tarayıcınızda yapılır, hiçbir veri gönderilmez.

## Müfredat uyumu

- 11. sınıf Maarif Modeli, **3. Tema: Nicelikler ve Değişimler** (MAT.11.3.1)
- Kavramlar: yönlü açı, derece–radyan dönüşümü ($180^\circ = 1\pi$), esas ölçü, birim çember ($x^2 + y^2 = 1$, $P(\cos\alpha, \sin\alpha)$), periyot $2\pi$, trigonometrik fonksiyonların işaretleri ve tanımsız oldukları noktalar
- Asal sayı aracı trigonometri dışıdır; önceki sınıflarda işlenen çarpanlar konusunun tekrarı amacıyla bulunur.

## Teknolojiler

- Tek dosya HTML + CSS + JavaScript (derleme/build adımı yok)
- KaTeX (LaTeX gösterimi, CDN)
- BigInt tabanlı asal sayı algoritmaları

## Proje yapısı

```
.
├── index.html          # uygulamanın tamamı
├── assets/
│   └── ekran-goruntusu.png
├── LICENSE             # CC0 1.0 Universal
├── README.md
└── .gitignore
```

## Lisans

[![CC0](https://img.shields.io/badge/License-CC0-blue.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

Bu proje [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) ile lisanslanmıştır: eser kamu malına (public domain) adanmıştır. Kopyalama, değiştirme ve dağıtma serbesttir; izin almaya gerek yoktur. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakın.
