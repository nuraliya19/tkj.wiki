DNS (Domain Name System) atau DNS server merupakan sebuah sistem yang berfungsi menterjemahkan alamat ip ke domain atau sebaliknya, dari nama domain ke lamat IP DNS Server bertujuan agar alamat ip mudah diingat dengan nama saja ketimbang no ip oleh para pengguna internet

Langkah-langkah:

1. Setting network pada adapter 1 dan 2 dengan **Bridged Adapter dan Internal Network**

![](https://1.bp.blogspot.com/-6WwP7UyVGss/YBeiGtYP9mI/AAAAAAAABB4/fgDL_GuYOVs_3mCXYkrlA-419cjJfGybQCLcBGAsYHQ/s1365/Screenshot_1.png)

2. Login debian 

![](https://1.bp.blogspot.com/-AIXrSP-cVIg/YBeiJi0-tHI/AAAAAAAABCc/VZU5Qw6w1j0ighPXajts4x4WrLj_126oACLcBGAsYHQ/s595/Screenshot_2.png)

3. Masukan perintah **apt-get update** untuk mengunduh paket dari repository

![](https://1.bp.blogspot.com/-2m3WudSFgXU/YBeiJ3u0UhI/AAAAAAAABCg/XaLwFqh-J4Ieuau8aaPFq_ruz4aYB4mgACLcBGAsYHQ/s900/Screenshot_3.png)

4. Masukan perintah **apt-get install bind9** untuk menginstall dns 

![](https://1.bp.blogspot.com/-cr5KR2wSDpU/YBeiKDE2ypI/AAAAAAAABCk/Fst-jAa52kA_HltMi_DS8WslRNUaTJWSwCLcBGAsYHQ/s587/Screenshot_4.png)

5. Masukan perintah **ifconfig** untuk melihat settingan ip address pada server

![](https://1.bp.blogspot.com/-miC7MQ47Jak/YBeiKXzurGI/AAAAAAAABCo/KusjtHRVnA8lswr2OcWI2yaJkdW6UEQ3ACLcBGAsYHQ/s569/Screenshot_5.png)

6. Masukkan enp0s8 dengan perintah **ifconfig enp0s8(masukkan ip)/24**,dan masukan perintah **ifconfig -a** dan akan muncul ip di enp0s8

![](https://1.bp.blogspot.com/-UyTYk_xevHc/YBeiKhrpH1I/AAAAAAAABCs/i3YUI9rK2S8nB-FItovaQxWClGI3zzS-ACLcBGAsYHQ/s648/Screenshot_6.png)

7. Masukan perintah **cd /etc/bind** dan perintah **ls** untuk masukan ke directory /etc/bind

![](https://1.bp.blogspot.com/-210Nmn7jcxo/YBeiK-ABSPI/AAAAAAAABCw/1hXMKULMQ0oPRBldiDHIgiaqlczGpTsCACLcBGAsYHQ/s1289/Screenshot_7.png)

8. Masukan perintah **nano /etc/hostname** untuk membuat host

![](https://1.bp.blogspot.com/-E4_emegnQ4w/YBeiLAXA1GI/AAAAAAAABC0/UkO2D17pO68fr5C2wMICktVPiy6wo1Z5wCLcBGAsYHQ/s921/Screenshot_8.png)

9. Masukan perintah **nano /etc/hosts** untuk menambahkan host dan ip

![](https://1.bp.blogspot.com/-J_zVBQvkNP8/YBeiLn87o1I/AAAAAAAABC4/-d8H3I0X5VAdMLQjbvTnopxURle3W2X-QCLcBGAsYHQ/s850/Screenshot_9.png)

10. Masukan perintah **nano /etc/network/interfaces** untuk menambahkan ip pada enp0s8

![](https://1.bp.blogspot.com/-d71prjlFq7E/YBeiGUNByII/AAAAAAAABBw/l2Hhl6Ek2TQxCbF1h3XSnJWXuKKKvWUkwCLcBGAsYHQ/s859/Screenshot_10.png)

11. Masukan perintah **nano /etc/named.conf.default-zones** untuk menambahkan domain name dan ip

![](https://1.bp.blogspot.com/-ke08rOXNmDs/YBeiGmWOzFI/AAAAAAAABB0/BAyKvL12d3kfzO8-5FupUhgu3hVQ3Rh_QCLcBGAsYHQ/s900/Screenshot_11.png)

12. Masukan perintah **cp db.127 db.192** dan perintah **cp db.local db.(domain name)

![](https://1.bp.blogspot.com/-NXjRVrbszF8/YBeiHEbJ8hI/AAAAAAAABCA/oCcCztsPX-8i-2gMIYrD2Ki5qIbmXNZugCLcBGAsYHQ/s358/Screenshot_12.png)

13. Masukan perintah **nano db.192**

![](https://1.bp.blogspot.com/-v1OslUczyCE/YBeiHDyLyJI/AAAAAAAABB8/JmDlP8VxRT8zsCOW-ukVLjfutCIccoEJQCLcBGAsYHQ/s825/Screenshot_13.png)

14. Masukan perintah **nano db.(domain name)**

![](https://1.bp.blogspot.com/-XG2JWK0cB8I/YBeiHXKKh4I/AAAAAAAABCE/YUehmgJJaAwsua-4BHm8zsv4oN8utQ4IgCLcBGAsYHQ/s812/Screenshot_14.png)

15. Masukan perintah **nano /etc/resolv.conf** untuk mengubah ip yang sesuai

![](https://1.bp.blogspot.com/-MJ1MtUHWRfU/YBeiIIvvBmI/AAAAAAAABCI/qAvIkqaes5sXKgWCyLLPDakrZnEHZ3GoACLcBGAsYHQ/s805/Screenshot_15.png)

16. Restart dengan masukan perintah **/etc/init.d/networking restart**

![](https://1.bp.blogspot.com/-ZI9n-loFj1s/YBeiIg7bGOI/AAAAAAAABCM/GW7a7qhgHIUBhEnGYLYmIXVioaRx3yffgCLcBGAsYHQ/s486/Screenshot_16.png)

17. Lalu kita tes apakah sudah LISTEN atau belum dengan perintah **netstat -tulpen**

![](https://1.bp.blogspot.com/-swDEH8SBGDc/YBeiI6Jj2DI/AAAAAAAABCQ/ARzdz1H7ZdY6UN5uRvUTfRBtrkAdL8DiwCLcBGAsYHQ/s848/Screenshot_17.png)

PENGUJIAN
18. Masukan perintah **nslookup(domain name)**, jika sudah muncul name,server, dan addressnya berarti pengujian sudah berhasil

![](https://1.bp.blogspot.com/-2qW8cgmBzWs/YBeiJA-_thI/AAAAAAAABCU/PYNd0hxz0lokEbLA8zCvEdeyntvhkDKbgCLcBGAsYHQ/s281/Screenshot_18.png)

19. Dan perintah **nslookup (ip)**, jika sudah muncul name, server dan addressnya berarti pengujian sudah berhasil

![](https://1.bp.blogspot.com/-Kk-1oZeKGgw/YBeiJVxxe_I/AAAAAAAABCY/OCFpgrt9YmEpSrD_a5Aj3-HNfhYHt1WCgCLcBGAsYHQ/s363/Screenshot_19.png)