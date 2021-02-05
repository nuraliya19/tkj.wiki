SFTP (Secure File Transfer Protocol), sama seperti FTP yaitu sebagai metode yang digunakan untuk mentranfer file melalui sebuah jaringan. Hanya saja SFTP ini mentranfer file melalui SSH dan tentunya menggunakan port dari ssh yaitu 22. Sesuai dengan namanya yaitu SFTP maka protokol ini dirancang untuk melalukan manajemen file, transfer file dan fungsi akses lain yang lebih aman dari protocol sebelumnya yaitu FTP.  SFTP ini adalah kombinasi dari FTP dan SCP, sehingga terdapat kombinasi fleksibilitas FTP dan keamanan SCP. 

tujuan SFTP adalah untuk mengamankan proses transfer dan copy file dengan menggunakan fitur yang ada pada ssh, baik secara enkripsi, kompetensi dan public key.

langkah-langkah

1. Login debian

![](https://1.bp.blogspot.com/-_Nqlhs5H7Q8/YB0SC2JCe0I/AAAAAAAABDo/lQBmb69ZtcMRiTAdDnsaDBlaAw8v0Gn8gCLcBGAsYHQ/s592/Screenshot_1.png)

2. Masukkan perintah **groupadd (namagroup)** untuk group sftp

![](https://1.bp.blogspot.com/-o6bM22snK14/YB0lnrQ-xzI/AAAAAAAABGE/LYg7Mx6roYk_VsIpqrX9X2jiEl0PyivXQCLcBGAsYHQ/s388/Screenshot_2.png)

3. Buat dua user baru dengan perintah **adduser(nama user)** untuk dimasukan kedalam group yang telah dibuat

![](https://1.bp.blogspot.com/-nHRMWZex1c0/YB0lobfgeEI/AAAAAAAABGM/8gZjYrIg7dEGN_3DMNNE14KpRMDllZPGgCLcBGAsYHQ/s460/Screenshot_3.png)

![](https://1.bp.blogspot.com/-9ixPU9fQwj8/YB0loYahggI/AAAAAAAABGQ/qX6a9a9vvVIMA6yEDfMwxR4EFIPBtqgGQCLcBGAsYHQ/s444/Screenshot_4.png)

4. Masukkan user kedalam group yang telah dibuat dengan perintah **usermod -a-G (nama group) (nama user)**

![](https://1.bp.blogspot.com/-6GJXaxEhl0w/YB0lop0OxVI/AAAAAAAABGU/hapspRVUY4cmDlzcr3lAXFVQNKKCZSe-ACLcBGAsYHQ/s447/Screenshot_5.png)

5. Lalu cek apakah user sudah masuk ke dalam grup atau belum dengan perintah **cat /etc/group**

![](https://1.bp.blogspot.com/-CumyPgkDwcs/YB0lo4XK_qI/AAAAAAAABGY/XuyMurDeQBQfRtM9cFqz60a0D0sBB-D6QCLcBGAsYHQ/s310/Screenshot_6.png)

![](https://1.bp.blogspot.com/-SHW6A3snQks/YB0lpMrv0NI/AAAAAAAABGc/6A9LsyanH_Yq3uxuC-yd4i3KtIBqMbmpQCLcBGAsYHQ/s231/Screenshot_7.png)

6. Buat file directory untuk root file grup sftp, buat directory pada user directory yang kalian buat tadi dengan perintah **mkdir -p /home/nct/upload**

![](https://1.bp.blogspot.com/-ZuuANe9LP84/YB0lpHOuOLI/AAAAAAAABGg/3eaA7Cjy7JQvkAWGFVM2nkxW673HY1u3QCLcBGAsYHQ/s413/Screenshot_8.png)

7. Masuk ke directory yang tadi telah dibuat file dengan perintah **cd /home/(nama user)** dan masukan perintah **ls -lah** untuk melihat apakah file berhasil dibuat

![](https://1.bp.blogspot.com/-fYJUi0Skfjo/YB0lpdbRjVI/AAAAAAAABGk/Zn3EOGt7Owg4tpmobF2e31kqh0xCGOXnACLcBGAsYHQ/s473/Screenshot_9.png)

8. Ubah kepemilikan dari directory yang tadi telah dibuat dengan perintah **chown (nama user).(nama group) (nama file)**

![](https://1.bp.blogspot.com/-k-yLSC2wTog/YB0llX--UvI/AAAAAAAABFY/3chE48WKuj0XJGST9LmiLQxkW8GSau-twCLcBGAsYHQ/s503/Screenshot_10.png)

9. Berikan permission pada directory tersebut agar hanya anggota dari group itu saja yang dapat merubah dan mengoprasikan directory dengan memasukan 
perintah **chmod 755 (nama file)** dan masukan perintah **ls -lah** untuk melihat daftar directory

![](https://1.bp.blogspot.com/-F0TKHYpdBfI/YB0lmIXMFdI/AAAAAAAABFg/rS8GexbBJjEHwNE7o1GlhmR50hAvA2oAQCLcBGAsYHQ/s499/Screenshot_12.png)

10. Copy file sshd_config menjadi sshd_config.backup dengan perintah **cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup**

![](https://1.bp.blogspot.com/--DQC1fTzVrM/YB0lmrfPpOI/AAAAAAAABFo/NJwCfHuB20sqwW7_-2hmibi5wuUN9Ji1QCLcBGAsYHQ/s584/Screenshot_14.png)

11. Masukan perintah **nano /etc/ssh/sshd_config** lalu tambahkan konfigurasi seperti gambar yg diberi tanda merah

![](https://1.bp.blogspot.com/-sIpDuDYxh1E/YB0loIUs7EI/AAAAAAAABGI/-RYfXA-2fGQdq1pZ_E8NVscISvJJesfbwCLcBGAsYHQ/s689/Screenshot_22.png)

12. Restart sshd dengan perintah **systemctl restart sshd**  

![](https://1.bp.blogspot.com/-P_wkZsZVdLk/YB0lm0GMPjI/AAAAAAAABFw/uDVJaMSfsLAknjLXJR9hOfFRESKzEWCSQCLcBGAsYHQ/s373/Screenshot_16.png)

PENGUJIAN MENGGUNAKAN WINSCP

1. Pilih file protocol SFTP lalu masukkan ip server kalian login menggunakan user yang telah dibuat dan yang telah dimasukkan kedalam group

![](https://1.bp.blogspot.com/-MuOAyueAh94/YB0lnKjDghI/AAAAAAAABF0/bng8oMUewqsKeHpqQGPq826AKMqWOl8-QCLcBGAsYHQ/s620/Screenshot_17.png)

2. Masukan ke diractory yang telah di buat tadi dan cobalah upload file disana

![](https://1.bp.blogspot.com/-bpDKgcOwdDM/YB0lnDZpg7I/AAAAAAAABF4/Bkzq_tLlVDAfbG9T_-WOigqKZjTvYbjTgCLcBGAsYHQ/s1075/Screenshot_18.png)

3. Sekarang uji coba menggunakan user yang tidak tergabung dalam group tersebut untuk melakukan tranfer file.

![](https://1.bp.blogspot.com/-MYXQx4NmV8M/YB0lnrm9HDI/AAAAAAAABF8/Raw_Ik5hHi8RFo4caIQefD_pGhJpClmTACLcBGAsYHQ/s1073/Screenshot_19.png)

bisa dilihat gambar dibawah pemission denaid itu artinya user yang tidak terdaftar dalam grup tersebut tidak dapat mentranfer file 

![](https://1.bp.blogspot.com/-mrcAeoFqEec/YB0ln6b0nzI/AAAAAAAABGA/5QXREQjatu4Nvc-lM0NnwWuwB6w40f3VgCLcBGAsYHQ/s462/Screenshot_20.png)

jadi untuk user yang tidak tergabung dalam group tidak dapat mentranfer file kedalam directory, itulah fungsi mengubah kepemilikan group pada konfigurasi untuk membatasi user yang bisa mengakses direktori directory tersebut.