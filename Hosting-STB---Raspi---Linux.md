``Untuk mendevelopment sebuah hosting di Linux pada dasarnya kita memerlukan 3 item utama yang biasanya dikenal dengan *LNMP ( Linux Nginx MySql Php )* atau *LAMP ( Linux Apache MySql Php )*

dasarnya itu adalah componen Webserver dan database dan sistem managemnet basis data

- Webserver : menerima permintaan dari browser untuk diolah di sitem yang dibangun
- Mysql : untuk menyimpan, mengelola, dan mengambil data dengan menggunakan **Structured Query Language (SQL)**
- PHP : bahasa pemrograman server-side yang digunakan untuk membuat website

semua memiliki versi tertentu yang dapat disesuaikan dengan project yang dibangun

Eksperiment kali ini saya ingin membuat sebuah website dengan hosting saya taruh di STB HG680P.  dan websitenya dapat diakses oleh semua orang secara public. tanpa kita harus memiliki IP Publik

Alat dan Bahan

- STB 
  - STB HG680P ([klik disini](https://s.shopee.co.id/5fZauLmIgz))
  - MXQ PRO 4K ([klik disini](https://shopee.co.id/Android-TV-Box-4K-5G-Smart-TV-Box-MXQ-Pro-Media-Player-8gb-128gb-Ram-New-Chipset-OS-Smart-full-hd-TV-box-i.1111492239.22286540121?sp_atk=805b4520-2946-4c4a-9d11-9555141baf39&xptdk=805b4520-2946-4c4a-9d11-9555141baf39))
- SD CARD ([klik disini](https://shopee.co.id/SanDisk-SD-Card-Ultra-2TB-1TB-512GB-256GB-128GB-Kartu-Memory-Card-Hp-Micro-SD-Card-Memori-card-i.746457219.29027852663?sp_atk=0028bff8-5221-4970-adfd-fa045fe16141&xptdk=0028bff8-5221-4970-adfd-fa045fe16141))
- CARD READER ([klik disini](https://github.com/balena-io/etcher/releases/download/v1.19.25/balenaEtcher-1.19.25.Setup.exe))
- Rufus / Balena Etcher ([klik disini](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html))
- putty ([klik disini](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html))

## Jika Menggunakan STB

silahkan pastikan STB Anda sudah di root dan bisa menjalankan os linux / openwrt

apabila tidak anda dapat beli disini ( klik disini )

- Download Linux Untuk STB / board yang anda pakai bisa perhatikan tabel berikut ini. saya sudah mencoba beberapa versi linux namun saya lebih cenderung cocok menggunakan ubuntu 22.04 . paket-paket di aapanel berjalan dengan sempurna

sumber : https://github.com/ophub/amlogic-s9xxx-armbian/releases/tag/Armbian_jammy_save_2025.01

## List Linux

| Arsitektur | Board/Hardware | Link  |
| ------------- | ------------- | ------------- |
| a311d  | Khadas-VIM3  | [Download Firmware](https://github.com/ophub/amlogic-s9xxx-armbian/releases/download/Armbian_jammy_save_2024.11/Armbian_24.11.0_amlogic_a311d_jammy_6.1.114_server_2024.11.01.img.gz)  |
| s922x  | Beelink-GT-King, Beelink-GT-King-Pro, Ugoos-AM6-Plus, ODROID-N2  | [Download Firmware](https://github.com/ophub/amlogic-s9xxx-armbian/releases/download/Armbian_jammy_save_2024.11/Armbian_24.11.0_amlogic_s922x-ct2000_jammy_6.1.114_server_2024.11.01.img.gz)  |
| s905x3  | X96-Max+, HK1-Box, H96-Max-X3, Ugoos-X3, TX3, X96-Air, A95XF3-Air  | [Download Firmware](https://github.com/ophub/amlogic-s9xxx-armbian/releases/download/Armbian_jammy_save_2024.11/Armbian_24.11.0_amlogic_s905x3-x88-pro-x3_jammy_6.1.114_server_2024.11.01.img.gz)  |
| s905x2  | X96Max-4G, X96Max-2G, MECOOL-KM3-4G  | [Download Firmware](https://github.com/ophub/amlogic-s9xxx-armbian/releases/download/Armbian_jammy_save_2024.11/Armbian_24.11.0_amlogic_s905x2_jammy_6.1.114_server_2024.11.01.img.gz)  |
| s912  | H96-Pro-Plus, Tanix-TX92, VORKE-Z6-Plus, Mecool-M8S-PRO-L, Octopus-Planet  | [Download Firmware](https://github.com/ophub/amlogic-s9xxx-armbian/releases/download/Armbian_jammy_save_2024.11/Armbian_24.11.0_amlogic_s912-m8s-pro_jammy_6.1.114_server_2024.11.01.img.gz)  |
| s905d | MECOOL-KI-Pro, Phicomm-N1 | [Download Firmware](https://github.com/ophub/amlogic-s9xxx-armbian/releases/download/Armbian_jammy_save_2024.11/Armbian_24.11.0_amlogic_s905d_jammy_6.1.114_server_2024.11.01.img.gz)  |
| s905x | HG680P, B860H | [Download Firmware](https://github.com/ophub/amlogic-s9xxx-armbian/releases/download/Armbian_jammy_save_2025.01/Armbian_25.02.0_amlogic_s905x-b860h_jammy_6.1.124_server_2025.01.18.img.gz) |
| s905w | X96-Mini, TX3-Mini | [Download Firmware](https://github.com/ophub/amlogic-s9xxx-armbian/releases/download/Armbian_jammy_save_2024.11/Armbian_24.11.0_amlogic_s905w_jammy_6.1.114_server_2024.11.01.img.gz) |
| s905 | Beelink-Mini-MX-2G, MXQ-PRO+4K | [Download Firmware](https://github.com/ophub/amlogic-s9xxx-armbian/releases/download/Armbian_jammy_save_2025.01/Armbian_25.02.0_amlogic_s905_jammy_6.6.74_server_2025.01.31.img.gz) |
| s905l3a | E900V22C/D | [Download Firmware](https://github.com/ophub/amlogic-s9xxx-armbian/releases/download/Armbian_jammy_save_2024.11/Armbian_24.11.0_amlogic_s905l3a_jammy_6.1.114_server_2024.11.01.img.gz) |

acces melalui ssh

ip adrress linux

usename : root

password: 1234


- lakukan update pada repository linux untuk memastikan apakah internet mengalir ke server kita
  ```
  sudo apt update
  ```

## install aapanel

sumber : https://www.aapanel.com/new/download.html

autoskrip installasi aapanel

```
URL=https://www.aapanel.com/script/install_7.0_en.sh && if [ -f /usr/bin/curl ];then curl -ksSO "$URL" ;else wget --no-check-certificate -O install_7.0_en.sh "$URL";fi;bash install_7.0_en.sh aapanel
```


# Langkah-Langkah yang dilakukan ketika aapanel terinstall

## sintaks untuk mengconfigurasi aapanel
   ```
   bt
   ```

   - mengganti username
   - mengganti password
   - mengganti port
   - mengganti security entrance
   - mematikan panel SSL

saya mengambil tema dari
```
https://themewagon.com/theme-category/landing-website/
```

# langkah-langkah meng-onlinekan web

- membeli domain
- konekkan ke cloudflare
- tunnel dengan zerotrust