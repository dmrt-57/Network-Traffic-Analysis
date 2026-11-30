# Network Traffic Analysis – Teknik Rapor

## 1. Proje Hakkında

Bu proje kapsamında Wireshark ve TShark kullanılarak ağ trafiği analizleri gerçekleştirildi. Çalışma Ubuntu Server 24.04 LTS üzerinde, Proxmox sanallaştırma ortamında yürütüldü.

## 2. Wireshark ve TShark

Wireshark ile PCAP formatında kaydedilmiş ağ trafiği incelendi. TShark kullanılarak Ubuntu Server üzerindeki ens18 ağ arayüzünden paket yakalama işlemleri gerçekleştirildi.

## 3. TCP/IP Paket Analizi

TCP bağlantısının kurulma aşamaları incelendi:

- SYN: İstemcinin bağlantı isteği.
- SYN-ACK: Sunucunun bağlantı isteğine yanıtı.
- ACK: İstemcinin bağlantıyı onaylaması.

Bu üç aşama TCP Three-Way Handshake olarak adlandırılır.

## 4. DNS Analizi

TShark ile 53 numaralı port üzerinden DNS trafiği yakalandı. google.com için A ve AAAA sorguları gözlemlendi.

DNS yanıtlarında IPv4 ve IPv6 adres kayıtları incelendi.

## 5. HTTP ve HTTPS Analizi

HTTPS bağlantısı sırasında TLS el sıkışması gözlemlendi. Client Hello ve Server Hello paketleri incelendi. Ardından şifreli Application Data trafiği görüldü.

curl komutu ile HTTPS isteği gönderildi ve HTTP 200 yanıtı alındı.

## 6. Ping Testi

1.1.1.1 adresine 20 paket gönderildi.

- Gönderilen: 20
- Alınan: 20
- Paket kaybı: %0
- Minimum gecikme: 13.012 ms
- Ortalama gecikme: 13.380 ms
- Maksimum gecikme: 13.886 ms

Test sırasında paket kaybı gözlemlenmedi.

## 7. Traceroute Testi

1.1.1.1 adresine traceroute testi gerçekleştirildi. Paketlerin geçtiği yönlendiriciler ve gecikme süreleri incelendi.

Hedef adrese 10. atlamada ulaşıldı. Sekizinci atlamada yanıt alınmamasına rağmen sonraki atlamalarda yanıt alındı ve hedefe erişim sağlandı.

## 8. Ağ Sorunlarının Değerlendirilmesi

Ping testinde paket kaybı görülmedi ve ortalama gecikme yaklaşık 13.38 ms ölçüldü. Traceroute testi hedefe erişimin başarılı olduğunu gösterdi.

Bu test sonuçları, ölçüm yapılan sırada bağlantının kararlı olduğunu gösteren temel göstergelerdir. Daha kapsamlı ağ sorunları için ek testler gerekebilir.

## 9. Sonuç

Proje kapsamında Wireshark kurulumu, TCP/IP paket analizi, DNS sorgularının incelenmesi, HTTP/HTTPS trafiği, Ping ve Traceroute testleri gerçekleştirildi. Ağ paketlerinin yakalanması ve temel analiz yöntemleri uygulamalı olarak öğrenildi.
