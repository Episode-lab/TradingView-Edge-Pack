# TradingView Edge Pack: Pine Script v6 gösterge paketi

![Pine Script v6](https://img.shields.io/badge/Pine_Script-v6-E8761F) ![Platform](https://img.shields.io/badge/platform-TradingView-2d2d2d) ![Scripts](https://img.shields.io/badge/scripts-8-E8761F) ![License](https://img.shields.io/badge/license-MPL--2.0-2d2d2d) ![Not financial advice](https://img.shields.io/badge/not-financial_advice-8a8a8a)

**TradingView Edge Pack, TradingView için kripto grafiklerine yönelik, ücretsiz bir Pine Script v6 gösterge paketi ve grafik analizi araç setidir.** [Episode Lab](https://github.com/Episode-lab) tarafından hazırlanmış 8 gösterge içerir. Her script, grafik için bir bağlam aracıdır. Hiçbiri eksiksiz bir işlem sistemi değildir. Kapsanan konular: dönüş, emir akışı ve footprint, order block'lar, destek ve direnç bölgeleri, arz ve talep bölgeleri, likidite ve tasfiye seviyeleri, çoklu zaman dilimi baskısı, makro panolar ile stop-loss ve take-profit içeren işlem planları.

*Anahtar kelimeler: TradingView göstergeleri, Pine Script v6, Pine Script gösterge paketi, TradingView Edge Pack, ChartMaster Toolkit, grafik analizi araç seti, teknik analiz, hareketli ortalamalar, destek ve direnç, arz ve talep bölgeleri, emir akışı, likidite, kripto işlemleri.*

**Sorumluluk reddi.** Bu scriptler kişisel kullanım ve araştırma için sunulmaktadır. Yatırım tavsiyesi değildir. Kâr garantisi vermezler. Gösterdikleri tüm istatistikler ve sonuçlar geçmiş veriler üzerinden hesaplanır. Geçmiş sonuçlar gelecekteki sonuçları garanti etmez ve piyasa koşulları değişebilir. TradingView, grafik motoru üzerindeki yükü nedeniyle bazı scriptlere de itiraz edebilir. Kullanım riski size aittir.

[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **Türkçe** · [Español](README.es.md)

## Göstergelerin analiz ettikleri

| Analiz | Bu pakette ne anlama gelir | Scriptler |
|---|---|---|
| Hareketli ortalamalar ve yumuşatma | SMA, EMA, RMA (Wilder), ALMA ve doğrusal regresyon; momentum, hacim ve baskı değerlerini yumuşatır. | E1R, E2A, E3P, E4B, E5L, E6N, E8S |
| Momentum ve osilatörler | Tetik çizgisi (yukarı ve aşağı kesişim) ile birlikte gerilmiş bir momentum durumu; ayrıca baskı panosunun içinde RSI ve MFI. | E1R, E3P |
| Volatilite ve istatistik | Standart sapma, ATR, hacim ve aralığın olasılık tarzı değerleri, basıklık (kurtosis) ve bir rejim belleği değeri (kalıcı veya ortalamaya dönen). | E2A, E3P, E4B, E5L, E6N |
| Hacim analizi | Aralığa göre olağandışı hacim. Genişleme olaylarını soğurma olaylarından ayırır. | E2A, E4B |
| Destek ve direnç, arz ve talep bölgeleri | Onaylanmış salınım noktalarından oluşturulan bölgeler. Her bölge; fiyat tepkisi, hacim bağlamı, temas sayısı ve yaşa göre bir puan alır. Bölgelerin kırılmaları ve yeniden testleri. | E8S, E6N |
| Order block'lar ve piyasa yapısı | Yapısal bölgeler ve order block'lar tek bir bağlam panelinde. | E6N |
| Emir akışı | Spot ve süresiz (perpetual) piyasalar arasındaki denge: dominance (baskınlık), climax (zirve), absorption (soğurma) ve ignition (ateşleme). Yerel footprint isteğe bağlıdır ve ücretli bir TradingView planı gerektirir. | E4B, E6N |
| Likidite | Onaylanmış pivot noktaları çevresinde tasfiye yoğunluğu bölgeleri; durumlar: magnet (mıknatıs), testing (test), absorption (soğurma), loaded (yüklü). | E5L, E6N |
| Çoklu zaman dilimi baskısı ve korelasyon | Her zaman dilimi için bir baskı puanı, BTC ve ETH korelasyonu ve duyarlılık tarzı bir puan. | E3P, E6N |
| Makro rejim | Faiz oranı, enflasyon, reel getiri, borç, GSYH ve M2 birleştirilerek 0-100 arası tek bir risk puanı oluşturulur. | E7M |
| İşlem planı ve uyarılar | Giriş, stop-loss ve take-profit çizgileri olan BUY ve SELL kurulumları. Bir kurulumun tüm yaşam süresi için uyarılar. İstatistikler yalnızca geçmiş simülasyondan gelir. | E8S |

## Scriptler

| ID | Ad | Tür | Ne yapar |
|---|---|---|---|
| [E1R](docs/E1R.md) | Episode 1: Reversal | Bindirme (overlay) | Kapanmış bir mumda olası dönüş anlarını işaretler. Gerilmiş bir momentum durumunu, tetik çizgisi geçişini ve yönlü baskı filtresini birleştirir. |
| [E2A](docs/E2A.md) | Episode 2: Statistical Density | Ayrı panel | Olağandışı hacim ve aralık davranışını bulur. Genişleme türü olayları soğurma türü olaylardan ayırır. |
| [E3P](docs/E3P.md) | Episode 3: Pressure | Bindirmeli pano | BTC/ETH korelasyon bağlamıyla çoklu zaman dilimi baskı panosu. |
| [E4B](docs/E4B.md) | Episode 4: Balance | Bindirmeli pano | Spot ve süresiz piyasalar arasında emir akışı dengesi: dominance (baskınlık), climax (zirve), absorption (soğurma) ve ignition (ateşleme) durumları. Yerel footprint varsayılan olarak kapalıdır. Footprint'in tam kullanımı ücretli bir TradingView planı gerektirir. |
| [E5L](docs/E5L.md) | Episode 5: Liquidity Density | Bindirme (overlay) | Onaylanmış pivot noktaları çevresindeki tasfiye yoğunluğu bölgelerini haritalar ve durumlarını izler: magnet (mıknatıs), testing (test), absorption (soğurma), loaded (yüklü). Yerel footprint varsayılan olarak kapalıdır. Footprint'in tam kullanımı ücretli bir TradingView planı gerektirir. |
| [E6N](docs/E6N.md) | Episode 6: Narrative | Bindirmeli pano | Borsalar arası akışı, yapısal bölgeleri, likidite davranışını ve çoklu zaman dilimi baskısını birleştiren tek bir bağlam paneli. Yalnızca ücretli bir TradingView planıyla çalışır. |
| [E7M](docs/E7M.md) | Episode 7: Macro | Bindirmeli pano | Makro rejim paneli: faiz oranı, enflasyon, reel getiri, borç, GSYH ve M2; 0-100 arası tek bir risk puanıyla. |
| [E8S](docs/E8S.md) | Episode 8: Setup | Bindirme (overlay) | Onaylanmış arz ve talep bölgelerinden BUY ve SELL kurulumlarını işaretler. Bir işlem planı çizer ve bir kurulumun tüm yaşam süresi için uyarı gönderir. |

Her scriptin, mantığını, girdilerini, uyarılarını ve sınırlarını içeren bir sayfası [`docs/`](docs/) içinde bulunur.

## Bir script nasıl kurulur

1. TradingView'i açın ve bir grafik açın.
2. Grafiğin altındaki **Pine Editor**'ı açın.
3. `scripts/` içindeki script dosyasını açın ve tüm metnini kopyalayın.
4. Metni Pine Editor'da yeni bir scripte yapıştırın.
5. **Add to chart** düğmesine tıklayın.

İlk testten önce metni düzenlemeyin. Standart bir mum grafiği kullanın. Diğer grafik türleri geçmiş fiyatları bozabilir.

## Plan gereksinimleri

- E4B ve E5L: yerel footprint varsayılan olarak kapalıdır. Footprint'in tam kullanımı ücretli bir TradingView planı gerektirir.
- E6N: yalnızca ücretli bir TradingView planıyla çalışır.
- Diğer scriptler ücretsiz planda çalışır. Ücretsiz planlar, tek bir grafikteki gösterge sayısını sınırlar.

## Ekran görüntüleri

### Episode 1: Reversal

![Episode 1: Reversal](images/episode-1.png)

### Episode 2: Statistical Density

![Episode 2: Statistical Density](images/episode-2.png)

### Episode 3: Pressure

![Episode 3: Pressure](images/episode-3.png)

### Episode 4: Balance

![Episode 4: Balance](images/episode-4.png)

### Episode 5: Liquidity Density

![Episode 5: Liquidity Density](images/episode-5.png)

### Episode 6: Narrative

![Episode 6: Narrative](images/episode-6.png)

### Episode 7: Macro

![Episode 7: Macro](images/episode-7.png)

### Episode 8: Setup

![Episode 8: Setup](images/episode-8.png)


## Gizlilik ve güvenlik

Scriptler TradingView içinde çalışır. Bizim hiçbir sunucumuza veri göndermezler. Bazı scriptlerin oluşturduğu uyarı mesajları yalnızca sizin kendi TradingView uyarı ayarlarınızda belirttiğiniz yere gider. Bizim olsun ya da olmasın, herhangi bir scripti kullanmadan önce kodu okuyun.

## Lisans ve atıf

Mozilla Public License 2.0. Bkz. [LICENSE](LICENSE).
E7M kendi başlığını taşır: yeniden kullanım veya fork'larda "Dev0880" ve "X-Trend" belirtilmeli ve alt bilgideki atıf korunmalıdır.
Scriptler genel kütüphaneleri içe aktarır: `liquid-trader/ErrorFunctions` ve `TradingView/Color`.

Yazar: TradingView'de Dev0880.

> **Çeviri hakkında.** Bu sayfa bir yapay zekâ modeli tarafından çevrilmiştir ve hata içerebilir. Bir hata fark ederseniz epiai.lab@gmail.com adresine yazın veya [GitHub'da bir kayıt açın](https://github.com/Episode-lab/TradingView-Edge-Pack/issues) ve hatanın yerini belirtin.
