# Network Traffic Analysis

Wireshark ve TShark kullanılarak gerçekleştirilen ağ trafiği analizleri ve TCP/IP incelemeleri.

## Projenin Amacı

Bu çalışmanın amacı ağ trafiğini analiz etmek, temel ağ protokollerini incelemek ve bağlantı sorunlarını tespit etmeye yönelik uygulamalar yapmaktır.

## Kullanılan Araçlar

- Wireshark
- TShark
- Ubuntu Server 24.04 LTS
- Proxmox VE
- Ping
- Traceroute

## Yapılan Çalışmalar

### 1. Wireshark Kurulumu
Wireshark kurulumu gerçekleştirildi ve kaydedilen ağ trafiği PCAP dosyası üzerinden incelendi.

### 2. TCP/IP Paket Analizi
TCP paketleri incelendi. TCP üçlü el sıkışma (Three-Way Handshake) aşamaları olan SYN, SYN-ACK ve ACK paketleri gözlemlendi.

### 3. DNS Sorgularının İncelenmesi
TShark ile DNS trafiği yakalandı. Google alan adı için A ve AAAA sorguları ve DNS yanıtları incelendi.

### 4. HTTP ve HTTPS Trafiği
HTTPS bağlantısı üzerinden TLS el sıkışması incelendi. Client Hello, Server Hello ve şifreli Application Data paketleri gözlemlendi. HTTPS isteğine HTTP 200 yanıtı alındı.

### 5. Ping ve Traceroute Testleri
1.1.1.1 adresine ping ve traceroute testleri gerçekleştirildi.

Ping sonuçları:
- Gönderilen paket: 20
- Alınan paket: 20
- Paket kaybı: %0
- Ortalama gecikme: 13.380 ms

Traceroute testi hedef IP adresine başarıyla ulaştı.

### 6. Ağ Sorunlarının Tespiti
Ping sonuçları, paket kaybı ve gecikme değerleri incelendi. Traceroute ile ağ üzerindeki yönlendirme adımları gözlemlendi. Sekizinci atlamada yanıt alınmaması, hedefe ulaşılmasını engellemedi.

## Ekran Görüntüleri

### 1. DNS Analizi
![DNS Analizi](screenshots/01-dns-analysis.png)

### 2. TCP ve HTTPS Analizi
![TCP ve HTTPS Analizi](screenshots/02-tcp-https-analysis.png)

### 3. ICMP ve Ping Analizi
![ICMP ve Ping Analizi](screenshots/03-icmp-ping-analysis.png)

### 4. Traceroute Analizi
![Traceroute Analizi](screenshots/04-traceroute-analysis.png)

### 5. TCP Three-Way Handshake
![TCP Three-Way Handshake](screenshots/05-tcp-handshake.png)

## Teknik Rapor

Detaylı çalışma raporu için [teknik raporu](documentation/network-analysis-report.md) inceleyebilirsiniz.

## Geliştirici

İsa Demirtaş

GitHub: [dmrt-57](https://github.com/dmrt-57)
