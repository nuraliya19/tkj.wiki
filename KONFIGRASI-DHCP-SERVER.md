Pertama, setting terlerbih dahulu networknya menjadi "Bridged dan internal"
![](https://1.bp.blogspot.com/-cm18gAyOJBc/X-_xf7X7zZI/AAAAAAAAAwo/hz1SxqK1nYs_FInYyIY61bZ35ehqf9exwCLcBGAsYHQ/s707/Screenshot_1.png)

Perintah : nano /etc/apt/sources.list untuk memasukkan repository dan tambahkan tanda "#" yang sudah digaris merahi seperti gambar dibawah ini :
https://1.bp.blogspot.com/-PyXnNffPxd4/X-_xoQcEkhI/AAAAAAAAAws/7BqfpiOy7AkX7pRodk2VoYxU8DVIgYXjgCLcBGAsYHQ/s798/Screenshot_2.png
Perintah : apt-get update untuk mengunduh paket dari repositorynya


Perintah : apt install isc-dhcp-server untuk menginstall DHCP server


Lalu disable kan bridge adapternya, sehingga yang digunakan hanya "Internal network" saja


Perintah : nano /etc/hosts untuk menggantikan hostname lama dengan hostname yang baru.
Disini kita ganti hostnamenya dan ganti IP Address yang sesuai pada PC/Laptop kalian



Perintah : nano /etc/resolv.conf untuk membuat dns server
Lalu, kita sesuaikan lagi IP Addressnya



Perintah : nano /etc/dhcp/dhcpd.conf untuk pemberian alamat IP Address yang akan dibagikan kepada client
Cari > "A slightly different configuration for an internal subnet" pada dhcpd.conf lalu ubah subnet, range, option domain-name-server, option routers dan option broadcast-address Hilangkan tanda “#” pada awal baris dari mulai subnet sampai tutup kurung

Disini saya menggunakan IP class c dengan prefix /24, berikut contohnya seperti gambar dibawah ini :



Perintah : nano /etc/default/isc-dhcp-server untuk memasukkan nama interface yang dijadikan sebagai dhcp server
Cari > "interfacesv4" ubah menjadi "enp0s3" Hilangkan tanda “#” pada awal baris tersebut . Dan tambahkan tanda "#" pada "interfacesv6"


Perintah : nano /etc/network/interfaces
Kita ubah IP Address, gateway dan dns-name servers sesuai PC/Laptop kalian



Perintah : /etc/init.d/networking restart untuk merestart konfigurasi dhcp server


Untuk Pengujian Network yang digunakan yaitu "Internal Network", lalu cek pengujian dengan cara, pergi ke setting network dan bisa dilihat hasilnya IP DHCP telah diterima client

Sekian materi yang saya sampaikan