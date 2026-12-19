# Bilişim Kulübü Sunucusu

**Ad:** Elif Sena Benli  
**Port:** 8046

## Adım 1: Makineyi tanıma
Ubuntu ortamında donanım ve ağ durumunu görmek için `free`, `df`, `nproc` ve `ip` komutlarını sırayla çalıştırıp çıktıyı `kanitlar/1-makine.txt` dosyasına kaydettim. Bu komutlarla bellek miktarını, kök (`/`) disk doluluğunu, çekirdek sayısını ve ağ arayüzlerinin IP adreslerini kontrol ettim. Makineye özel kesin GB, disk doluluk oranı, çekirdek sayısı ve IP değerlerini kendi `kanitlar/1-makine.txt` çıktınızdan kontrol edip teyit etmelisiniz (14. haftadaki kontrol sınavında kendi çıktılarınız sorulacak).

## Adım 2: Kulüp klasörü
`groupadd` ile `kulup` grubunu oluşturdum, `usermod` ile kendi kullanıcımı gruba ekledim ve `mkdir` + `chown` ile `/srv/kulup` klasörünün sahipliğini kendime ve `kulup` grubuna verdim. İzinleri `775` (`drwxrwxr-x`) yaptım; böylece ben ve kulüp grubundaki kullanıcılar okuyup yazabilir ve klasöre girebilir, diğer kullanıcılar ise yalnızca okuyup girebilir.

## Adım 3: Web sunucusu
Ubuntu'da `apt` ile Nginx'i kurduktan sonra `/etc/nginx/sites-available/default` dosyasında `listen 80 default_server;`, `listen [::]:80 default_server;` ve `root /var/www/html;` satırlarını sırasıyla `8046` ve `/srv/kulup` olacak şekilde güncelledim; yedeğini `kanitlar/3-nginx-ayar.txt` olarak aldım. `systemctl restart nginx` servisi yeni ayarlarla yeniden başlatır, `systemctl enable nginx` ise servisin sistem açılışında otomatik başlamasını sağlar.

## Adım 4: Duyuru betiği ve cron
`duyuru.sh` betiği `duyurular.txt` içindeki duyuru satırlarını sayıp tarih-saat bilgisiyle birleştirerek `/srv/kulup/index.html` dosyasını üretiyor. `crontab -e` içine `*/5 * * * * /home/<kullanici-adiniz>/kulup-sunucu/duyuru.sh` satırını ekleyerek betiğin her 5 dakikada bir çalışmasını sağladım. `cron` betiği kullanıcının çalışma dizininde başlatmadığı için `./duyuru.sh` çalışmaz; bu nedenle tam yol yazılır.

## Adım 5: Ağdan kontrol
`ss` ve `grep` ile `8046` portunun dinlemede olduğunu, `curl` ile `http://localhost:8046` üzerinden yanıt başlıklarını doğruladım. `HTTP/1.1 200 OK` (veya `200 OK`), sunucunun isteği başarıyla aldığı ve sayfanın sorunsuz döndüğü anlamına gelir.

## Adım 6: Günlükler
`journalctl` ile `nginx` servisinin son systemd kayıtlarını, `tail` ile de `/var/log/nginx/access.log` dosyasının son satırlarını inceledim. Erişim günlüğündeki her satır isteğin geldiği IP adresini, zaman damgasını, istenen yolu/HTTP metodunu ve dönen durum kodunu gösterir.

## Adım 7: Yedek
`~/yedek` klasörünü oluşturup `tar` ile `/srv/kulup` dizinini `kulup-YYYY-AA-GG.tar.gz` biçiminde sıkıştırılmış arşive aldım ve içeriğini açmadan listeledim.

## Yapay zekâ kullanımı
Komutların mantığını netleştirmek, takıldığım noktalarda hata nedenlerini kontrol etmek ve bu `README.md` taslağını düzenlemek için yapay zekâdan yararlandım. Çalıştırdığım komutların çıktılarını kendi terminalimde inceledim ve kontrol sınavına hazırlanmak için kanıt dosyalarımı bizzat okudum.

