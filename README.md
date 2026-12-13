## Proje Yazarı:Rüzgar Berat Durmaz
# Proje Adı:Akıllı Güvenlik Kapısı v0.1
## Proje Amacı:Kurumsal bir AR-GE merkezinin girişinde çalışacak bir Akıllı Güvenlik Kapısı oluşturmak.
## Projenin Hedefleri:
* v0.1 Güvenliği Sağlamak
* v0.2 Olsaı Yazılım Hatalarını Engellemek
# Projenin Kapsamı
BASLA
Oku(Rol)
EGER Rol=yonetici ise YAZ "Erişim izni veeildi.Hoş Geldiniz Sayın Yönetici."
EGER Rol=personel ve derece>=3 ise YAZ "Erişim izni verildi.Laboratuvar alanına geçebilirsiniz."
DEĞİLSE yaz "Erişim engellendi.Yetersiz güvenlik derecesi!"
DEĞİLSE yaz "Hatalı rol tanımlaması!Güvenlik protokolü devreye girdi."
## Kaynakça:Programlama Temelleri Ders Kitabı
