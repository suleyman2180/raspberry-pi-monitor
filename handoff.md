# raspberry-pi-monitor — Teknik devir ve iş planı

27 Aralık 2026 · İncelemeye hazır · [İncelenen main sürümü](https://github.com/suleyman2180/raspberry-pi-monitor/commit/6732273116fe699883a3caefd06be2e5a5cd3518) · Çalışma dalı `handoff/repo-review-20261227-7750`

## Mevcut durum ve kanıtlar

`raspi_monitor.py` tek dosyada sistem ölçümleri, Docker bilgileri, web paneli ve Telegram komutlarını birleştiriyor. README ile kodun yerel dinleme varsayılanı `127.0.0.1:8080`. İzinli sohbet başlangıçta boş, `ALLOW_REBOOT_SHUTDOWN` kapalı. `requirements.txt` psutil 5.9+ istiyor.

## İlk adım

`python3 -m py_compile raspi_monitor.py` ile başla. Konfigürasyonu değiştirmeden sahte Telegram güncellemeleri ve taklit edilmiş sistem komutlarıyla test ortamı kur. Gerçek bot veya cihaz kapatma komutu kullanma.

## Öncelikli işler ve kabul ölçütleri

- [ ] **P1 — Varsayılanları koru** Boş sohbet kimliği, eşleşmeyen sohbet ve izinli sohbet kombinasyonlarını test et. Güç işlemleri kapalıyken hiçbir durumda sistem çağrısı yapılmamalı. Varsayılan dinleme adresi regresyon testine girmeli.

- [ ] **P2 — Kısmi veriyle çalış** `get_cpu_temperature`, `get_tailscale_ip` ve Docker yardımcılarına eksik araç, zaman aşımı ve boş çıktı ver. Panel kalan CPU, bellek ve disk verilerini göstermeli. Ölçülemeyen değer sıfır gibi sunulmamalı.

- [ ] **P3 — Pi üzerinde gecikme ölç** `_docker_inspect` ve `_docker_stats_all` için ilk istek ve önbellekli yenileme sürelerini kaydet. Aynı anda iki panel açıldığında çağrı sayısını ölç. Gerekirse pahalı ölçümleri panel yenilemesinden ayır.

## Doğrulama ve teslim

Temiz ortamda `python3 -m pip install -r requirements.txt` ve `python3 raspi_monitor.py` kullan. Düşük yetkili kullanıcıyla yerel arayüzü aç. Docker açık ve kapalı sonuçlarını, ölçüm yaşını ve hata davranışını kaydet. Dış erişim açma.

Bu devirde yalnızca belge değişti. Bulgular seçili dosyaların statik incelemesine dayanıyor. Çalışma zamanı testleri yapılmadı. İşleri kapatırken denenen sürümü, ortamı ve beklenen sonuçla gerçekleşen sonucu kaydet.
