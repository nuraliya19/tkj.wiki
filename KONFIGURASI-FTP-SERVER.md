FTP (File Transfer Protocol) adalah internet service yang dirancang untuk membuat sambungan ke server internet tertentu atau komputer, sehingga user dapat mengiri4mkan file ke komputer (download) atau mengirim file ke server (upload). FTP saat ini banyak digunakan untuk melakukan pertukaran data, karena lebih mudah dari pada menggunakan perangkat kabel atau fisik.

langkah-langkah:
1. Setting terlebih dahulu network pada adapter 1 dan 2 dengan **bridged adapter**

![](https://1.bp.blogspot.com/-TPvInwoLIXg/YBd9wBGw2-I/AAAAAAAAA8U/q22gj-CLD444nxoXfhOXlH_qnn3YIXzTwCLcBGAsYHQ/s936/Screenshot_1.png)

2. Login debian

![](https://1.bp.blogspot.com/-s3M20ooU3JM/YBdwy554FFI/AAAAAAAAA7U/hhOiIuPsPzMrTIF3FbjTQEphG8lILYYYwCLcBGAsYHQ/s669/Screenshot_2.png)

3. Masukan perintah **ip a** untuk melihat settingan ip address pada server

![](https://1.bp.blogspot.com/-BlweCylnjsM/YBdwzIg1O8I/AAAAAAAAA7Y/WNN9LSlGKKoht4isfAdHRJJLHRFQKjBGACLcBGAsYHQ/s948/Screenshot_3.png)

4. Masukan perintah **apt-get update** untuk mengunduh paket dari repository

![](https://1.bp.blogspot.com/-k9lG_2cV3So/YBd9xCaxLaI/AAAAAAAAA8k/b1hOe3ksKjYGw27vvszcP3m_p_YSMQ88ACLcBGAsYHQ/s822/Screenshot_13.png)

5. Masukan perintah **apt-get install proftpd** untuk menginstall proftpd

![](https://1.bp.blogspot.com/-nev5Pf_lyDM/YBd9xATGPKI/AAAAAAAAA8o/qGxkx4dYbJscpFnBoICmBm7CQaE9mzYCACLcBGAsYHQ/s1234/Screenshot_14.png)

6. Masukan perintah **proftpd -v**

![](https://1.bp.blogspot.com/-aOnYzoDAlAo/YBd9xd3PX7I/AAAAAAAAA8s/BQQz689qmwU8u_b-6VdWUQEfpMEaXP8gACLcBGAsYHQ/s331/Screenshot_15.png)

7. Masukan perintah **cd /etc/proftpd** untuk masuk ke direktory /etc/proftpd

![](https://1.bp.blogspot.com/-sjTmfhkokKo/YBd9xpkkh9I/AAAAAAAAA8w/d039CT0tKvkmLqspv6gDP1Sti0DhnhMSwCLcBGAsYHQ/s376/Screenshot_16.png)

8. Tambahkan user dengan perintah **adduser (nama user)**, lalu maukan password dan enter lalu pilih y

![](https://1.bp.blogspot.com/-HBcMhq6q4p0/YBd9x3qWsVI/AAAAAAAAA80/QPexNdhcPH4FFEweQkJnJF1J2bOjq6-FwCLcBGAsYHQ/s472/Screenshot_17.png)

9. Masukan perintah **mkdir ftpserver(nama user) untuk membuat file pada direktory

![](https://1.bp.blogspot.com/-FeJdwGbjBs0/YBd9yBVvJ6I/AAAAAAAAA84/WmJW5S1X2VQUIi9YR2lEBhPsoQ_t1Ek0QCLcBGAsYHQ/s408/Screenshot_18.png)

10. Masukan perintah **chmod 655 ftpserver(nama server)**

![](https://1.bp.blogspot.com/-u_YPDZvLgNA/YBd9yOVNH0I/AAAAAAAAA88/geCAVvMzNcgKOmIwnteJVDZroCwpSEpQgCLcBGAsYHQ/s446/Screenshot_19.png)

11. Masukan perintah **addgroup (name group)**

![](https://1.bp.blogspot.com/-q1gb9ftEk7Q/YBd9yWSFhiI/AAAAAAAAA9A/Ac_22RYaVvgCIkhI4DQGICeD6AoiLbZrACLcBGAsYHQ/s392/Screenshot_20.png)

12. Restart menggunakan perintah **systemctl restart proftpd**

![](https://1.bp.blogspot.com/-zrNmurJJLsw/YBd9y3K0kYI/AAAAAAAAA9E/1zjhF6MCkEwwYSEmj1fzFTCTcJ8ecw02wCLcBGAsYHQ/s473/Screenshot_21.png)

13. Masukan perintah **systemctl status proftpd** untuk melihat apakah sudah running, jika sudah kita akan lakukan pengujian 

![](https://1.bp.blogspot.com/-SYIjZNkyIGs/YBd9zNY9_DI/AAAAAAAAA9I/x3vrgnaxVUMinkI_hQiFgwYQS7w8NlYxwCLcBGAsYHQ/s758/Screenshot_23.png)

PENGUJIAN
14. Buka WinSCP yang sudah diinstall untuk melakukan pengujian, lalu login dengan memaukan ip, username dan password, dan jangan lupa ubah port menjadi 21

![](https://1.bp.blogspot.com/-dSy3Z9UHqog/YBd9zwUUQGI/AAAAAAAAA9Y/A9wXJ4OkGfAZtVcrJFfETLCuZv1WsRrqgCLcBGAsYHQ/s625/Screenshot_7.png)

15. Lalu kita akan coba transfer file

![](https://1.bp.blogspot.com/-tkBk6VA_lVM/YBd9zbfokjI/AAAAAAAAA9M/Au2G_bgTDyoc1x23yv3SMSlRgL3ev9o0ACLcBGAsYHQ/s1076/Screenshot_3.png)

![](https://1.bp.blogspot.com/-yFoCpg1NSIU/YBd9z9BRlEI/AAAAAAAAA9U/sxlsjB39vK4Fa1twafgGYoOcNYW1jrZEgCLcBGAsYHQ/s1073/Screenshot_5.png)

16. Masuk ke browser untuk mendownload filenya, kita atau alamat ip: // alamat ip , lalu kita akan mengurus untuk login dengan memasukkan nama pengguna dan sandi

![](https://1.bp.blogspot.com/-bdEfBrJR2EA/YBd90MkaCOI/AAAAAAAAA9c/7Tj1LAmezsYIpkmLnIz-bgkAw2IJiFqJgCLcBGAsYHQ/s912/Screenshot_8.png)

17. Lalu kita coba klik filenya maka otomatis ke download

![](https://1.bp.blogspot.com/-t0eSymkg-Oc/YBd90bWWPqI/AAAAAAAAA9g/cVlNFjRTpW8aT5UFmGtKA6KIeaZWh9BUACLcBGAsYHQ/s459/Screenshot_9.png)

![](https://1.bp.blogspot.com/-KIVTfisd-1Y/YBd9wEGCleI/AAAAAAAAA8Y/XAf_Kf9hs00ds_1ukBVcZ5DngyR5OSfJACLcBGAsYHQ/s242/Screenshot_10.png)





