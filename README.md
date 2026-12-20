# BSAT Kulüp Sunucusu

Ad: Harun Yahya Akbulut
Port: 8378

## Adımlar
- Adım 1: free, df, nproc ve ip ile makinenin bellek, disk, çekirdek ve ağ bilgisine baktım.
- Adım 2: kulup grubunu ve /srv/kulup klasörünü oluşturup izinleri 775 yaptım.
- Adım 3: Nginx'i kurdum, portu 8378 ve kökü /srv/kulup yaptım, açılışta başlayacak şekilde ayarladım.
- Adım 4: duyurular.txt'den sayfa üreten duyuru.sh betiğini yazıp cron ile 5 dakikada bir çalıştırdım.
- Adım 5: ss ve curl ile portun dinlendiğini ve 200 OK döndüğünü doğruladım.
- Adım 6: journalctl ve erişim günlüğünün son satırlarını kaydedip okudum.
- Adım 7: /srv/kulup klasörünü tarihli bir tar.gz arşivine yedekledim.

## Yapay zekâ kullanımı
Komutları adım adım yapay zekâ ile birlikte çalıştım, çıktıları kendim okudum. CachyOS'ta apt yerine pacman ve nginx.conf farkları için de yardım aldım.
