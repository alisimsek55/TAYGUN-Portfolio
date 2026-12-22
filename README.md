# TAYGUN

**Sabit kanatlı İHA. Bitirme ve TEKNOFEST ekip projemiz.** · [English](README.en.md)

<!-- film -->
<a href="https://cdn.jsdelivr.net/gh/alisimsek55/TAYGUN-Portfolio@main/media/taygun-film-1080p.mp4"><img src="media/poster.jpg" width="100%" alt="TAYGUN filmini 1080p izle"></a>
<!-- /film -->

<sub>79 saniye, 1080p, sesli. CAD modelinin Blender render'ı, uçuş görüntüsü değil. 501 parça, tek uçak.</sub>

## Projedeki görevim

Uçuş simülasyonu ve yazılım entegrasyonu tarafında çalışıyorum.

- **PX4'te hata bulup bildirdim:** v1.18.0'da Mission'dan Offboard'a geçen sabit kanatlı uçak yanlış rotaya giriyordu. Nedenini üç SITL loguyla gösterdim ([rapor](https://github.com/PX4/PX4-Autopilot/issues/30130)); düzeltme [PX4 ana koduna alındı](https://github.com/PX4/PX4-Autopilot/pull/30271).
- **800'den fazla Python testi** uçuş yazılımına her push'ta GitHub Actions'ta çalışıyor.
- **PX4, Gazebo ve QGroundControl** entegrasyonu; kalkış, eve dönüş ve belirlenen noktaya iniş senaryolarının simülasyonda testi.
- **Görüntü işleme:** sanal kamera görüntüsünde Python ve OpenCV ile hedef algılama ve takip denemeleri.

<table>
  <tr>
    <td width="33%"><img src="media/flight-controller.webp" alt="Cube Orange+"></td>
    <td width="33%"><img src="media/airframe.webp" alt="Gövde halkaları"></td>
    <td width="33%"><img src="media/motor.webp" alt="Fırçasız motor"></td>
  </tr>
</table>

TAYGUN bir ekip projesi; uçak tasarımı ve özel algılama modeli ekipte ayrı çalışmalar olarak ilerliyor. Buradaki sonuçlar simülasyona aittir.

## Bu depodaki örnek

`telemetry_summary.py`, JSON Lines biçimindeki bir kayıttan süre, irtifa, yer hızı ve mod sürelerini çıkarır. TAYGUN'daki günlük inceleme ihtiyacını göstermek için portföye özel, bağımsız bir örnek olarak hazırlandı; ana projenin kaynak kodu buraya kopyalanmadı.

Örnek veri tamamen **sentetiktir**. Gerçek uçuş kaydı, gerçek konum veya TAYGUN performans ölçümü değildir. Araç dosya okur; donanım bağlantısı ve uçuş komutu içermez.

## Çalıştırma

Python 3.10 veya üzeri yeterlidir. Ek paket gerekmez.

```bash
python telemetry_summary.py examples/synthetic_telemetry.jsonl
python telemetry_summary.py examples/synthetic_telemetry.jsonl --out summary.json
python -m unittest discover -s tests -v
```

İlk komut ekrana JSON yazar. İkinci komut aynı sonucu dosyaya kaydeder.

Örnek kayıtta beklenen temel sonuçlar: **6 örnek**, **10 saniye kayıt süresi**, **25 metre en yüksek bağıl irtifa**. Tam çıktı [examples/expected_summary.json](examples/expected_summary.json) içindedir. Bu değerler yalnızca örnek veriye aittir.

## Veri ve hesaplama

Her satır bir JSON nesnesidir:

```json
{"t_s": 0, "altitude_m": 0, "groundspeed_m_s": 0, "mode": "GROUND"}
```

- `t_s`: saniye cinsinden kayıt zamanı; artan sırada olmalıdır.
- `altitude_m`: metre cinsinden bağıl irtifa.
- `groundspeed_m_s`: metre/saniye cinsinden, negatif olmayan yer hızı.
- `mode`: kayıtta kullanılan mod etiketi.

Süre, son zaman ile ilk zamanın farkıdır. Bir örneğin modu bir sonraki örneğe kadar geçerli kabul edilir; son örneğin ek süresi yoktur. Ortalama hız, örneklerin aritmetik ortalamasıdır. Uzun kayıt aralıkları için en büyük zaman aralığı da raporlanır. Araç eksik alanları, bozuk JSON'u, sonlu olmayan sayıları ve sırasız zamanları açıklayıcı hatalarla reddeder.

## Dosyalar

| Dosya | İçerik |
| --- | --- |
| `media/` | TAYGUN filmi ve kısa klipler |
| `telemetry_summary.py` | Dosya okuma, doğrulama ve özetleme |
| `tests/test_telemetry_summary.py` | Hesaplama, hatalı girdi ve komut satırı testleri |
| `examples/` | Sentetik kayıt ve beklenen çıktı |
| `.github/workflows/tests.yml` | Otomatik Python testleri |

Ana TAYGUN deposu özel tutuluyor. Bu portföyde ekip içi belgeler, erişim bilgileri, model ağırlıkları ve gerçek uçuş günlükleri bulunmuyor. Örnek aracın testleri, ana projenin veya gerçek uçağın doğrulanması anlamına gelmez.

[Ali Şimşek - GitHub](https://github.com/alisimsek55) · [LinkedIn](https://www.linkedin.com/in/ali-%C5%9Fim%C5%9Fek-701a88294/)
