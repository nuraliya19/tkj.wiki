Haloo!! Kali ini saya akan memberi tutorial menginstall DHCP Server pada sistem operasi debian 9.5

apa itu DHCP Server? Dynamic Host Configuration Protocol (DHCP) merupakan service yang memungkinkan perangkat mendistribusikan/assign IP Address secara otomatis pada host dalam sebuah jaringan. Cara kerjanya, DHCP Server akan memberikan response terhadap request yang dikirimkan oleh DHCP Client.

Fungsi DHCP (Dynamic Host Configuration Protocol) adalah untuk mendistribusikan IP address secara otomatis kepada setiap komputer client yang ingin terhubung dengan jaringan komputer dan memberikan kemudahan bagi seorang network administrator dalam mengelola jaringan komputer.

Langkah-langkah :

1. Setting network menjadi "Bridged dan internal"
![](https://1.bp.blogspot.com/-cm18gAyOJBc/X-_xf7X7zZI/AAAAAAAAAwo/hz1SxqK1nYs_FInYyIY61bZ35ehqf9exwCLcBGAsYHQ/s707/Screenshot_1.png)

2. Perintah : nano /etc/apt/sources.list untuk memasukkan repository dan tambahkan tanda "#" 
![](https://1.bp.blogspot.com/-PyXnNffPxd4/X-_xoQcEkhI/AAAAAAAAAws/7BqfpiOy7AkX7pRodk2VoYxU8DVIgYXjgCLcBGAsYHQ/s798/Screenshot_2.png)

3. Perintah : apt-get update untuk mengunduh paket dari repositorynya
![](https://1.bp.blogspot.com/-RyMzYwJte74/X-_xvZueKwI/AAAAAAAAAww/JOHXotrMJco0tgyynOJlYBl1qg9u4HwUgCLcBGAsYHQ/s797/Screenshot_3.png)

4. Perintah : apt install isc-dhcp-server untuk menginstall DHCP server
![](https://1.bp.blogspot.com/-gRTKRTqCOyE/X-_x0khYnVI/AAAAAAAAAw4/_H8Zmf1drOULflJ-eXhjadG1rp7L7EGpgCLcBGAsYHQ/s776/Screenshot_4.png)

5. Lalu disable kan bridge adapternya, sehingga yang digunakan hanya "Internal network" saja
![](https://1.bp.blogspot.com/-hKhIuiJauVA/X-_x9sNh6QI/AAAAAAAAAxA/uuJL-X7Q-isDgm0YwPVsSD1qAQ8qzXieQCLcBGAsYHQ/s603/Screenshot_5.png)

6. Perintah : nano /etc/hosts untuk mengganti hostname lama dengan hostname yang baru.
Disini kita ganti hostnamenya dan ganti IP Address yang sesuai pada PC/Laptop 
![](https://1.bp.blogspot.com/-oD0NEGlRqXM/X-_yGCjvB6I/AAAAAAAAAxY/zGvng9aitrsBfjobQOdTM7xrTBmzfCpIwCLcBGAsYHQ/s578/Screenshot_6.png)

7. Perintah : nano /etc/resolv.conf untuk membuat dns server
Lalu, kita sesuaikan dengan IP Address
![](https://1.bp.blogspot.com/-Gk3NxcUlK7U/X-_yGWrpEfI/AAAAAAAAAxc/XYWAXFd2hwIV3sCaOShyDMYiSwJvki_qgCLcBGAsYHQ/s557/Screenshot_7.png)

8. Perintah : nano /etc/dhcp/dhcpd.conf untuk pemberian alamat IP Address yang akan dibagikan kepada client
Cari > "A slightly different configuration for an internal subnet" pada dhcpd.conf lalu ubah subnet, range, option domain-name-server, option routers dan option broadcast-address Hilangkan tanda “#” pada awal baris dari mulai subnet sampai tutup kurung

Disini saya menggunakan IP class c dengan prefix /24, berikut contohnya seperti gambar dibawah ini :
![](https://1.bp.blogspot.com/-9euEm97eIL4/X-_yGmrul5I/AAAAAAAAAxg/UJmfdG7HIWAVrGSygtG3AewmW1DLzdJwwCLcBGAsYHQ/s717/Screenshot_8.png)

9. Perintah : nano /etc/default/isc-dhcp-server untuk memasukkan nama interface yang dijadikan sebagai dhcp server
Cari > "interfacesv4" ubah menjadi "enp0s3" Hilangkan tanda “#” pada awal baris tersebut . Dan tambahkan tanda "#" pada "interfacesv6"

![](https://1.bp.blogspot.com/-0Bhze6ljcrU/X-_yG9tBTII/AAAAAAAAAxk/wIsNMDWyXOQtSfR0cPHINVZvRIubjA62gCLcBGAsYHQ/s647/Screenshot_9.png)

10. Perintah : nano /etc/network/interfaces
Kita ubah IP Address, gateway dan dns-name servers sesuai PC/Laptop 
![](https://1.bp.blogspot.com/-BtihPeGXOMg/X-_yFYTq8AI/AAAAAAAAAxU/FSnbQsWP2ts-g92st8J2WfEDchuyITFOACLcBGAsYHQ/s663/Screenshot_10.png)

11. Perintah : /etc/init.d/networking restart untuk merestart konfigurasi dhcp server
![](https://1.bp.blogspot.com/-FAOILsInNzs/X-_yFaOkWoI/AAAAAAAAAxM/PZXr4WRSGHwfkHbGa2QMVV93Ng5IkiXewCLcBGAsYHQ/s566/Screenshot_11.png)

12. Untuk Pengujian Network yang digunakan yaitu "Internal Network", lalu cek pengujian dengan cara setting network dan bisa dilihat hasilnya IP DHCP telah diterima client

![](https://1.bp.blogspot.com/-YPohLFUTYLA/X-_zrzYQdoI/AAAAAAAAAx8/BBi9Gp7fWu0dvnmMt00HZWsx0MbVX1SNwCLcBGAsYHQ/s456/WhatsApp%2BImage%2B2021-01-02%2Bat%2B11.11.37%2B%25281%2529.jpeg)

okee sekian yang dapat saya sampaikan kali ini, jika ada kekurangan mohon dimaafkan. Terimakasih dan sampai jumpa :)