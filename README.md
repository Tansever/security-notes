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





