cat > README.md << 'EOF'
# Bilişim Kulübü Sunucusu

**Ad:** Elif Sena Benli  
**Port:** 8046

## Adım 1: Makineyi tanıma
`free -h`, `df -h /`, `nproc` ve `ip -br a` komutlarının çıktısını `kanitlar/1-makine.txt` dosyasına kaydettim. Makinemde <BELLEK_GB> GB bellek, kök diskte %<DISK_DOLULUK> doluluk ve <CEKIRDEK_SAYISI> işlemci çekirdeği var; IP adresim 192.168.105.77.

## Adım 2: Kulüp klasörü
`groupadd` ile `kulup` grubunu açtım, `usermod -aG` ile kendimi gruba ekledim, `mkdir` ve `chown` ile `/srv/kulup` klasörünü oluşturup sahibini ben, grubunu `kulup` yaptım. `chmod 775` ile ben ve grup okuyup yazabiliyoruz, diğerleri yalnızca okuyup girebiliyor. `sudo` parolası zaman aşımına uğrayınca komutları tek tek çalıştırmam gerekti.

## Adım 3: Web sunucusu
Nginx'i `apt` ile kurdum. `/etc/nginx/sites-available/default` dosyasında iki `listen` satırını 80 yerine 8046 yaptım ve `root` satırını `/srv/kulup` olarak değiştirdim, dosyanın kopyasını `kanitlar/3-nginx-ayar.txt` olarak aldım. `systemctl restart nginx` servisi hemen yeniden başlatır, `systemctl enable nginx` ise bilgisayar açılınca kendiliğinden başlamasını sağlar.

## Adım 4: Duyuru betiği ve cron
`duyuru.sh`, `duyurular.txt` içindeki satırları sayıp tarih ve saatle birlikte `/srv/kulup/index.html` sayfasına yazıyor. `crontab -e` içine `*/5 * * * * /home/elifsena/kulup-sunucu/duyuru.sh` satırını ekledim, böylece betik her 5 dakikada bir çalışıyor. Cron betiği benim klasörümde başlatmadığı için `./duyuru.sh` yerine tam yolu yazdım. Kontrol ederken `crontab -l` yerine yanlışlıkla `crontab -1` yazıp hata aldım.

## Adım 5: Ağdan kontrol
`ss -tln | grep 8046` ile 8046 portunun dinlendiğini gördüm. `curl -I http://localhost:8046` çıktısında `HTTP/1.1 200 OK` yazdı, yani sunucu isteği başarıyla yanıtladı. Tarayıcıdan da kulübün sayfası açıldı.

## Adım 6: Günlükler
`journalctl -u nginx -n 5` ile Nginx'in yeniden başlatılma kayıtlarını, `sudo tail -n 5 /var/log/nginx/access.log` ile son istekleri inceledim. Erişim günlüğündeki bir satırda isteği yapanın IP adresini, zamanı, istenen sayfayı ve yanıt kodunu görebiliyorum. Tarayıcının otomatik istediği `favicon.ico` için `404` satırı da vardı.

## Adım 7: Yedek
`~/yedek` klasörünü açtım ve `tar -czf` ile `/srv/kulup` klasörünü `kulup-2026-12-19.tar.gz` adıyla sıkıştırdım. `tar -tzf` ile arşivin içini açmadan listeledim.

## Yapay zekâ kullanımı
Ödevi Claude ile sohbet ederek adım adım yaptım. Komutların ne işe yaradığını açıklattım, aldığım hataların nedenini (parola zaman aşımı, yazım hataları) birlikte buldum ve README taslağını kontrol ettirdim. Komutları kendi terminalimde çalıştırdım, çıktıları kendim okudum.
EOF

