# Ubuntu Sanal Makineler Arası Ağ Bağlantısı, 8080 Port ve UFW Güvenlik Duvarı Testi

Bu çalışma; Oracle VirtualBox üzerinde çalışan iki Ubuntu sanal makine (`vm-sunucu` ve `vm-istemci`) arasında ağ bağlantısının doğrulanması, `8080/tcp` portunda test servisi çalıştırılması ve **UFW (Uncomplicated Firewall)** güvenlik duvarı kurallarının (`DENY` ve `ALLOW`) uçtan uca test edilmesi sürecini kapsar.

## 1. Ortam Bilgileri

| Bileşen | Makine Adı | Kullanıcı | IPv4 Adresi | Arayüz |
| :--- | :--- | :--- | :--- | :--- |
| **Sunucu** | `vm-sunucu` | `adminn` | `10.182.139.135` | `enp0s3` |
| **İstemci** | `vm-istemci` | `adminnn` | `10.182.139.218` | `enp0s3` |

- **Sanallaştırma Ortamı:** Oracle VirtualBox
- **Test Edilen Servis:** `python3 -m http.server 8080` (`8080/tcp`)
- **Kullanılan Araçlar:** `ip a`, `ping`, `nc`, `ufw`

## 2. Test Adımları ve Gözlemler

### Adım 1: IP Adreslerinin Kontrolü ve `ping` Testi
Her iki sanal makinede `ip a` komutu ile IPv4 adresleri doğrulandı (`vm-sunucu`: `10.182.139.135`, `vm-istemci`: `10.182.139.218`). Ardından `vm-istemci` üzerinden bağlantı testi yapıldı:

```bash
ping -c 3 10.182.139.135
```
![İstemci Ağ ve UFW Test Çıktıları](ss/istemci-testler.png)
![Sunucu UFW Durumu](ss/sunucu-ufw.png)
