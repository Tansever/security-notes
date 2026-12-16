# security-notes
whoami 	Sistemde kim olduğunuzu söyler
echo 	Sağlanan bazı özel metin çıktı
ls 	Güncel klasörde ne olduğunu listeleyin
cd 	değiştirme dizini – bir klasöre geçin
cat 	Bir dosyanın içeriğini gösterin 
pwd 	Yazı tipi çalışma dizini - "neredeyim?"                                                
cd .. bir üst dizine çıkmak için kullanılır
which :Komutun dosyasının nerede olduğunu gösterir    which ls
clear / Ctrl+L Ekranı temizler clear
touch Boş dosya oluşturur touch notlar.txt   touch cemre.txt
echo "ben halimi çok ama çok seviyorum" > cemre.txt böylede açtııgm dosyanın içine birşeyler yazıyorum içini okumak içinde cat cemre.txt yazıyorum
Boyutları okunur gösterir (K, M, G) ls -lah
rm : komutu dosya diler   rm not.txt  
id : Kullanıcı ve grup numaralarını gösterir
chown:  Sahibi değiştirir (root yetkisi gerekir)
su: Başka kullanıcıya geçer, onun şifresini ister
sudo: Komutu root yetkisiyle çalıştırır, kendi şifreni ister
sudo -l :sudo ile neleri çalıştırabileceğini listeler

/etc: Sistem ayarları. /etc/passwd kullanıcı listesi, /etc/shadow şifre hash'leri (sadece root okur) Ayar ve kullanıcı bilgisi için ilk bakılan yer
/home: Kullanıcıların home dizinleri (/home/bandit0 gibi) Kullanıcı dosyaları, SSH anahtarları (~/.ssh)
/root: root kullanıcısının home dizini Genelde sadece root erişir
/tmp: Geçici dosyalar. Herkes yazabilir, düzenli temizlenir Bandit'te çalışma klasörünü burada açarsın: mktemp -d
/var/log: Sistem ve servis logları Kim ne zaman girmiş, iz sürme, adli bilişim
/var/www: Web sitesi dosyaları (Apache, Nginx) Web güvenliğinde sık karşına çıkar
/opt: Sonradan kurulan ek yazılımlar Bandit sunucusundaki gef, pwndbg burada
/bin, /usr/bin: Komutların kendisi (ls, cat…) which ile bir komutun hangisi olduğunu görürsün
/dev: Aygıtlar. /dev/null yazılanı yok eden "çöp kutusu" Hata mesajlarını buraya atarsın: 2>/dev/null
/proc:Çalışan süreçler hakkında canlı bilgi Süreçlerin komut satırları, ortam değişkenleri
wc -l: Satır sayar wc -l dosya.txt       wc -l notlar.txt


 mkdir: klasör oluşturmak içindir , mkdir aşk yazdım ve find -name aşk yazdım hemen geliyor
 cd aşk diyerek aşk klasörümün içine giriyorum

Dosyanın içindeki her şeyi silip üzerine yazmak için (>):
Dosyanın sonuna eklemek için (>>): 


cat: klasörün içine girdim passwords.txt adında dosya var içine girip şifreyi bulmam lazım şöyle bir kod kullandım cat passwords.txt entere bastım ve şifre geldi

find 	Dosyaları kendi adlarıyla arayın. Örneğin, find -name passwords.txt           find -name cemre.txt

bandit çözerken şunu yaşadım dosyanın adı bu --spaces in this filename-- ben direk cat --spaces in this filename-- böyle denedim gelir cevap diye ama olmadı çünkü boşlujlar var --spaces in this filename-- çizgileride --help diye anlıyor ve hata veriyor dogruus ise şöyle            cat "./--spaces in this filename--"    böyle      Dosya adı - ile başlıyorsa başına ./ koy.

. = bulunduğun klasör
./dosya = "bulunduğum klasördeki dosya"


|: Soldaki komutun çıktısını sağdakine verir
>: Çıktıyı dosyaya yazar, dosyada ne varsa siler
>>: Çıktıyı dosyanın sonuna ekler
2>/dev/null: Hata mesajlarını gizler (çöpe atar)
&&: Soldaki başarılıysa sağdakini çalıştırır
;: Komutları sırayla çalıştırır
&: Komutu arka planda çalıştırır
*: Joker: "hepsi". ./* bulunduğun klasördeki her dosya


Paket listesini güncelle : sudo pacman -Sy                     
Sistemi güncelle : sudo pacman -Syu
Paket kur : sudo pacman -S nmap
Paket ara : pacman -Ss nmap
Paket kaldır : sudo pacman -R nmap

ls -a: gizli dosyalrı gösterir


base64 / base64 -d :Base64'e çevirir / Base64'ü çözer
tr :Harf kaydırma (ROT13 gibi) şifrelerini çözmek için de kullanılır
xxd / xxd -r : Dosyayı hex görünümüne çevirir / hex'ten dosyaya geri çevirir
tar :Arşiv açar (-xf) veya oluşturur (-cf)
gzip -d: .gz dosyasını açar
bzip2 -d : .bz2 dosyasını açar
mktemp -d : /tmp içinde tahmin edilemez adlı bir çalışma klasörü açar

ls -l: dosyaları detaylı listeler (izin, sahip, boyut, tarih).
ls -a: gizli dosyalar (adı . ile başlayanlar) dahil hepsini listeler.

İlk karakteri boş ver. Kalan 9 harf 3'erli üç gruba ayrılıyor:

rwx → dosyanın sahibi
r-x → grup
r-- → diğer herkes

Harflerin anlamı:

r = okuyabilir
w = yazabilir
x = çalıştırabilir
- = o izin yok

Soru: rw-r--r-- görürsen dosyanın sahibi ne yapabilir, diğer herkes ne yapabilir?
: Sahibi okuyup yazabilir, diğer herkes sadece okuyabilir.


CHMOD----------------------------------------------------------------------------------------------------------

• Güvenlikteki karşılığı: Yetki yükseltme (privilege escalation, kısaca privesc). Yanlış izinli dosyaları bulup normal kullanıcıdan root'a geçmek.

ls -l yazınca -rwxr-xr-- bu tarz şeyler çıkıyor.    
Grup       Örnek   Kim
1. grup    rwx     Dosyanın sahibi
2. grup    r-x     Grup
3. grup    r--     Diğer herkes

Harflerin anlamı:
• r = okuyabilir (read)
• w = yazabilir (write)
• x = çalıştırabilir (execute)
• - = o izin yok
Örnek: rw-r--r-- → sahibi okur ve yazar, grup ve diğer herkes sadece okur.
Kural: her grubu kendi içinde topla, sonra üç rakamı yan yana yaz. Grupları birbiriyle toplama.
Örnek 1: rwxr-xr--
rwx = 4+2+1 = 7
r-x = 4+0+1 = 5
r-- = 4+0+0 = 4
→ 754

chmod <700> <deneme.txt>

Harfle chmod (izin ver / kaldır)
• + = izin ekle
• - = izin kaldır
chmod +x deneme.txt   # çalıştırma izni ekle
chmod -r deneme.txt   # okuma izni kaldır
chmod +r deneme.txt   # okuma iznini geri ver


SUID-----------------------------------------------------------------------------------------------------------

SUID'li program, kim çalıştırırsa çalıştırsın dosyanın sahibinin yetkisiyle çalışır. Sahibi root ise program root gibi çalışır.

ls -l /usr/bin/passwd
.rwsr-xr-x root /usr/bin/passwd
x yerinde s var: s = çalıştırılabilir + SUID.
Neden passwd'de var: Şifre dosyasına sadece root yazabilir. Şifreni değiştirebilmen için passwd bir anlığına root gibi çalışır.
Neden tehlikeli: Program içinden başka komut çalıştırabiliyorsa, o komut da root olarak çalışır. Saldırgan root olur (privesc).

• passwd, sudo, su gibi olanlar normal.
• find, vim, bash, python çıkarsa tehlikeli.
• Bu programların listesi: GTFOBins sitesi.

BASH SCRİPT----------------------------------------------------------------------------------------------------

Bash script nedir
Komutları bir dosyaya yazıp hepsini sırayla çalıştırmak.

Script yazma adımları

nano dosya.sh        # dosyayı aç, yaz
chmod +x dosya.sh    # çalıştırma izni ver
./dosya.sh           # çalıştır (./ ile ad arasında boşluk yok)
İlk satır her zaman: #!/bin/bash (sadece bir kere)
echo → ekrana yazı yazdırır
Yeni dosyada x izni yoktur. Unutursan hata: not an executable file

1. Değişken (kutu)

isim="Cemre"
echo "Merhaba $isim"
= yanında boşluk yok
$ + kutunun adı ($isim, $Cemre değil)
Aynı kutuya iki kere değer verirsen alttaki geçerli olur

2. if (eğer)

if [ "$isim" = "Cemre" ]; then
    echo "Hoş geldin"
else
    echo "Sen kimsin?"
fi
[ ] içinde boşluk olacak
fi = if bitti
Büyük/küçük harf fark eder: cemre ≠ Cemre

3. Döngü (for)

for meyve in elma armut muz
do
    echo "$meyve"
done
Aynı işi her şey için tekrar yapar

4. Klasör tarayan script

#!/bin/bash
for dosya in *
do
    if [ -d "$dosya" ]; then
        echo "Klasör: $dosya"
    else
        echo "Dosya: $dosya"
    fi
done
* = bu klasördeki her şey
-d = klasör mü? (d = directory)
Script dosyanın adına değil, gerçekte ne olduğuna bakar

GREP-----------------------------------------------------------------------------------------------------------

grep → dosyanın içinde kelime arar
grep "kelime" dosya        # dosyada ara
grep -i "kelime" dosya     # büyük/küçük harfe bakma
grep -r "kelime" .         # bu klasördeki her yerde ara
grep -rl "kelime" .        # sadece dosya adlarını göster
. = bu klasör
-r home'da çok uzun çıktı verir, -l ile kullan
Güvenlikte: grep -rli "password" . → şifre geçen dosyaları bulur

FİND-----------------------------------------------------------------------------------------------------------

ind = dosyanın kendisini bulur (grep içini arardı, karıştırma).
find . -name "*.sh"                       # adı .sh ile biten dosyaları bul
find / -perm -4000 -type f 2>/dev/null    # SUID'li dosyaları bul

Mantık:
find → ara
. veya / → nereden başla (. bu klasör, / en tepeden)
-name → ada göre
-perm → izne göre


find → dosyanın kendisini arar (grep içini arardı)
find . -name "merhaba.sh"      # ada göre bul
find . -name "*.sh"            # .sh ile biten her şey
find . -maxdepth 1 -type f     # sadece dosyalar (bu klasör)
find . -maxdepth 1 -type d     # sadece klasörler
find / -perm -4000 -type f 2>/dev/null   # SUID'li dosyaları bul
-maxdepth 1 → içlere girme, sadece bu klasör
-type f = dosya, -type d = klasör
2>/dev/null → hataları gizle

AWK------------------------------------------------------------------------------------------------------------

awk nedir? Bir satırı sütunlara böler, istediğin sütunu alırsın.
echo "cemre 25 istanbul" | awk '{print $1}'   # 1. sütun
ls -l | awk '{print $NF}'                      # son sütun ($NF)
Satırı boşluklara göre sütunlara böler
$1 $2 $3... = sütunlar, $NF = son sütun
Hep | (pipe) ile kullanılır

SED------------------------------------------------------------------------------------------------------------

sed nedir? Bir yazının içindeki kelimeyi başka kelimeyle değiştirir (bul-değiştir gibi).

sed → yazının içinde bul-değiştir

echo "merhaba cemre" | sed 's/cemre/halim/'   # ekranda değiştir
sed 's/Merhaba/Selam/' merhaba.sh             # dosyayı ekranda göster (dokunmaz)
sed -i 's/Merhaba/Selam/' merhaba.sh          # dosyanın içine yaz (kalıcı)
s/eski/yeni/ → eskiyi bul, yeni koy
-i yoksa → sadece ekranda gösterir, dosya değişmez
-i → kalıcı değiştirir, geri alınamaz. Önce -i'siz dene, doğruysa uygula

SSH-----------------------------------------------------------------------------------------------------------

SSH nedir? Başka bir bilgisayara (sunucuya) uzaktan bağlanıp komut çalıştırmanı sağlar. Sanki o bilgisayarın başındaymışsın gibi.
Kalıp:

ssh kullanıcı@adres

ssh kullanıcı@adres -p port
ssh bandit0@bandit.labs.overthewire.org -p 2220
kullanıcı → kim olarak bağlanıyorsun
adres → nereye (IP veya site adı)
-p port → hangi kapıdan

Örnek:

ssh cemre@192.168.1.50
cemre → bağlanacağın kullanıcı
@ → "şu adreste" demek
192.168.1.50 → bağlanacağın bilgisayarın adresi (IP)

PORT--------------------------------------------------------------------------------------------------------

Port = bilgisayarın hangi kapısı. Bir bilgisayarın tek adresi var ama çok kapısı:
22 → SSH
80 → web sitesi
-p yazmazsan otomatik 22 denenir.

SSH KEY--------------------------------------------------------------------------------------------------------

SSH key (anahtar).

Bir bilgisayara iki şekilde girersin:

Şifreyle → bildiğin yöntem, şifre sorar
Anahtarla → şifre yok, bir dosya gösterirsin, kapı açılır

Anahtarın iki parçası var, bunu anlaman önemli:

Özel anahtar (private key) → senin elindeki, kimseye verilmeyen. Dosya adı genelde id_rsa
Açık anahtar (public key) → sunucuya konan. Dosya adı genelde id_rsa.pub
Mantık: Kapı (sunucu) senin public anahtarını tanıyor. Sen elindeki private anahtarı gösterince, "evet bu o kişi" deyip açıyor.
Benzetme: Private key = evinin anahtarı (cebinde). Public key = kapının kilidi (kapıda). Doğru anahtar doğru kilide uyunca açılır.

Normalde böyle bağlanıyorsun:

ssh cemre@adres
Bunu yazınca sunucu sana şifre sorar. Şifreyi bilmen lazım.
Ama bazen şifre yerine anahtar dosyan olur. O zaman şifre sormasını istemezsin, "şifre yerine şu dosyaya bak" dersin:,
ssh -i id_rsa cemre@adres
Tek fark ortadaki -i id_rsa. Anlamı: "şifre sorma, bu dosyayı anahtar olarak kullan."
-i → "anahtar dosyası kullanacağım" demek
id_rsa → anahtar dosyasının adı
Yani:
ssh cemre@adres → şifre sorar
ssh -i id_rsa cemre@adres → şifre sormaz, dosyaya bakar

CRON-----------------------------------------------------------------------------------------------------------

cron → komutu belli zamanlarda otomatik çalıştırır
crontab -l     # görevleri listele
crontab -e     # görev ekle/düzenle
Cron satırı (baştaki 5 değer = zaman):

dakika  saat  gün  ay  hafta-günü   komut
  0      3     *    *      *        /yedek.sh
→ "Her gün saat 03:00'te /yedek.sh çalıştır"

* = "her" (her gün, her ay...)
CachyOS'ta crontab yok, yerine systemd timer var — ama sunucularda cron görürsün

file:///home/cemre/%C4%B0ndirilenler/Linux%20Komut%20Kopya%20Ka%C4%9F%C4%B1d%C4%B1.pdf
file:///home/cemre/%C4%B0ndirilenler/Linux%20Calisma%20Notu%20-%20Tam.pdf
file:///home/cemre/%C4%B0ndirilenler/Linux%20Cheatsheet.pdf


AKLIMA İLK GELEN KOMUTLAR 
grep 
find 
echo
touch
cat
ls
ls -a
ls -l
sudo
nano
/  
|   
chmod
SUID
ssh
