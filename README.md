# Bilişim Kulübü Sunucusu

**Ad Soyad:** Ali Osman Düzen
**Port:** 8036

## Adımlar

### Adım 0 – Kurulum
Windows üzerinde WSL ile Ubuntu kurdum ve Git kullanıcı ayarlarımı yaptım. SSH anahtarı oluşturup GitHub'a ekledim ve `bsat-kulup-sunucu` deposunu bilgisayarımdaki `kulup-sunucu` klasörüne klonladım.

### Adım 1 – Makineyi tanıma
`free -h`, `df -h /`, `nproc` ve `ip -br a` komutlarıyla makinenin donanım ve ağ bilgilerine baktım. Sistemde 7.6 GiB RAM, 12 CPU çekirdeği, kök dizinde 1007 GB disk alanı (955 GB boş) ve `eth0` arayüzünde `172.28.227.33` IP adresi olduğunu gördüm.

### Adım 2 – Kulüp klasörü
`kulup` adında bir grup oluşturup `ali` kullanıcısını bu gruba ekledim, ardından `/srv/kulup` klasörünü açıp sahibini `ali:kulup` olarak değiştirdim. Klasöre `775` (`drwxrwxr-x`) izni verdim; bu izinle sahibi ve `kulup` grubundakiler okuma, yazma ve klasöre girme yapabilirken diğer kullanıcılar sadece okuyup klasöre girebiliyor.

### Adım 3 – Nginx
Nginx web sunucusunu kurup `/etc/nginx/sites-available/default` dosyasında dinleme portunu `8036`, kök klasörü de `/srv/kulup` olacak şekilde düzenledim. Yapılandırmayı `nginx -t` ile test edip servisi yeniden başlattım ve Ubuntu her açıldığında kendiliğinden başlaması için `systemctl enable nginx` ile etkinleştirdim.

### Adım 4 – Duyuru betiği
`duyurular.txt` dosyasındaki satırları okuyup `/srv/kulup/index.html` sayfasını üreten `duyuru.sh` betiğini hazırladım; eksik bırakılan kısımları satır sayısı için `SAYI=$(cat "$KAYNAK" | wc -l)` ve tarih için `ZAMAN=$(date)` yazarak tamamladım. Betiğe `chmod +x` ile çalıştırma izni verdikten sonra `crontab`'a `*/5 * * * *` zamanlamasıyla ekleyerek her 5 dakikada bir otomatik güncellenmesini sağladım.

### Adım 5 – Ağ kontrolü
`ss -tln | grep 8036` komutuyla Nginx'in hem IPv4 hem IPv6 üzerinden `8036` portunu dinlediğini, `curl -I http://localhost:8036` ile de sunucunun döndürdüğü HTTP başlıklarını kontrol ettim. Çıktıda gördüğüm `HTTP/1.1 200 OK` yanıtı, isteğin sorunsuz ulaştığını ve sunucunun sayfayı başarıyla döndürdüğünü gösteriyor.

### Adım 6 – Günlükler
`journalctl -u nginx` çıktısında WSL kapanınca servisin durduğunu, Ubuntu tekrar açılınca otomatik başladığını gördüm; `/var/log/nginx/access.log` dosyasında ise sayfaya gelen istekleri inceledim. Örneğin `::1 - - [14/Dec/2026:22:21:18 +0300] "GET / HTTP/1.1" 200 307` satırı, yerel makineden (`::1`) ana sayfaya atılan `GET` isteğinin `200` koduyla başarılı olduğunu ve 307 bayt yanıt döndüğünü anlatıyor.

### Adım 7 – Yedek
`/srv/kulup` klasörünü `tar -czf` komutuyla sıkıştırarak `~/yedek/kulup-2026-12-16.tar.gz` dosyasına yedekledim. Ardından `tar -tzf` ile arşivi açmadan içeriğini listeleyip `srv/kulup/index.html` dosyasının yedeğe girdiğini kontrol ettim.

## Yapay Zekâ Kullanımı
Ödevi Claude ile adım adım ilerleyerek yaptım; komutları ve çıktıların ne anlama geldiğini birlikte konuştuk. Özellikle WSL ve SSH kurulumunda, komutların ne işe yaradığını anlamakta, `nano`'dan çıkamayınca ayar dosyasını `sed` ile düzenlerken, `cron` eklerken ve `duyuru.sh` içindeki iki eksik satırı yazarken faydalandım. README'yi yazarken de ifadeleri toparlamak için destek aldım ama bütün komutları kendim deneyip çıktılarını kontrol ettim.
