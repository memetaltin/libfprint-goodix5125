Donanım ve sistem: Huawei MateBook 16 (CREM-WXX9), Goodix 27c6:5125, Debian 13 (Trixie) / fprintd / libfprint.

Kritik adımlar:

İzole kütüphane yerleşimi ve fprintd.service override (LD_LIBRARY_PATH).

state-v2 dizini (/var/lib/fprint/goodix-5125-state-v2, root:root, 0700) oluşturma.

net.reactivated.fprint.device.enroll için PolicyKit kuralı (/etc/polkit-1/rules.d/50-fprintd-enroll.rules).

Kayıt sırasındaki zamanlama/temas notu (pre-contact IRQ0080 durumuna karşı ilk aşamada parmağı erken değdirmeme ve aşamalar arasında dokun-çek ritmi).

fprintd-verify doğrulamasından sonra sudo pam-auth-update ile Fingerprint authentication açma.