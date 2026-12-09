# UFW ve 8080 Portu Test Sonuç Tablosu

| Test No | Test Adımı | Kaynak / Makine | Hedef | Komut / İşlem | Beklenen Sonuç | Gerçekleşen Sonuç | Durum |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| **1** | Temel Ağ Bağlantısı | `vm-istemci` (`10.182.139.218`) | `vm-sunucu` (`10.182.139.135`) | `ping -c 3 10.182.139.135` | Paket kayıpsız yanıt | 3 paket gönderildi, 3 alındı, `%0` paket kaybı | Başarılı |
| **2** | Başlangıç Port Kontrolü | `vm-istemci` (`10.182.139.218`) | `10.182.139.135:8080` | `nc -zv 10.182.139.135 8080` | Bağlantı başarılı | `Connection to 10.182.139.135 8080 port [tcp/http-alt] succeeded!` | Başarılı |
| **3** | Port Engelleme (`DENY`) | `vm-sunucu` (`10.182.139.135`) | `8080/tcp` | `sudo ufw enable` ve `sudo ufw deny 8080/tcp` | Erişimin kesilmesi | İstemcide `Connection timed out` alındı | Başarılı |
| **4** | Port Açma (`ALLOW`) | `vm-sunucu` (`10.182.139.135`) | `8080/tcp` | `sudo ufw allow 8080/tcp` ve `nc` testi | Erişimin geri açılması | İstemcide `succeeded!` çıktısı alındı | Başarılı |