# Trigonometri Paneli

11. sınıf Maarif Modeli müfredatına (3. Tema: Nicelikler ve Değişimler) uygun, tek dosyalık (`index.html`) matematik uygulaması.

## Özellikler — üç araç tek sayfada

1. **Pi ↔ Derece Çevirici**
   - İkinci alan kaç π olduğunu gösterir: `1` → $1\pi = 180^\circ$, `0,5` → $\frac12\pi = 90^\circ$
   - Derece girince π katı kesir/ondalık olarak yazılır; $\frac\pi3$, $3\pi/2$ gibi ifadeler de kabul edilir
   - Sık kullanılan açılar ve tıklanabilir dönüşüm tablosu

2. **Açı ↔ Esas Ölçü Çevirici**
   - Yönlü açı için $[0^\circ, 360^\circ)$ / $[0, 2\pi)$ aralığındaki esas ölçü
   - Adım adım çözüm: $\alpha = \text{esas} + k\cdot 2\pi$
   - Birim çemberde $P(\cos\alpha, \sin\alpha)$ noktası, bölge bilgisi ve $\sin,\cos,\tan,\cot$ değerleri

3. **Asal Sayı Kontrol Programı**
   - Asallık denetimi, çarpanlarına ayrılış, bölen sayısı, en yakın asallar
   - Büyük sayılarda Miller–Rabin testi ve Pollard'ın Rho çarpanlara ayırma algoritması

## Kullanım

Derleme/kurulum gerekmez. `index.html` dosyasını tarayıcıda açmanız yeterli:

```bash
xdg-open index.html
```

Formüller KaTeX (LaTeX) ile çizilir; bu yüzden ilk açılışta internet bağlantısı gerekir (CDN'den yüklenir, yoksa formüller düz metin olarak görünür). Tüm hesaplamalar tarayıcınızda yapılır, hiçbir veri gönderilmez.

## Lisans

Belirtilmemiş; kişisel/öğrenim amaçlı kullanım içindir.
