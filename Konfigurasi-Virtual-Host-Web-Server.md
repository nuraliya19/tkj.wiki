Pada materi kali ini kita akan melanjutkan installasi apache yang sebelumnya saya dokumentasikan

Berikut adalah langkah-langkah konfigurasi virtual host pada debian :

1. Setting network pada adapter 1 dan 2 menjadi Bridged Adapter

![https://1.bp.blogspot.com/-yYd5-uDwi6Y/YAElIpU4lWI/AAAAAAAABk4/rQLajCM_igMmfSSRVJX5aF6Ob6L6O2rFgCLcBGAsYHQ/s964/Screenshot_29.png](https://1.bp.blogspot.com/-yYd5-uDwi6Y/YAElIpU4lWI/AAAAAAAABk4/rQLajCM_igMmfSSRVJX5aF6Ob6L6O2rFgCLcBGAsYHQ/s964/Screenshot_29.png)

2. login pada debian

![https://1.bp.blogspot.com/-54Ql0xgBV_U/YAErRnmUDpI/AAAAAAAABl4/djyaf3iU0xwf_XoE7Q8drp1bFE_oDEtIwCLcBGAsYHQ/s599/Screenshot_1.png](https://1.bp.blogspot.com/-54Ql0xgBV_U/YAErRnmUDpI/AAAAAAAABl4/djyaf3iU0xwf_XoE7Q8drp1bFE_oDEtIwCLcBGAsYHQ/s599/Screenshot_1.png)

                      Dan masukkan perintah ip a untuk melihat settingan IP Address pada server

![https://1.bp.blogspot.com/-fbbpAyU2ln8/YAE7OiJVIAI/AAAAAAAABok/cV_xjsq-pi0DRjYAey73UUHfiwqFvz0zACLcBGAsYHQ/s804/Screenshot_2.png](https://1.bp.blogspot.com/-fbbpAyU2ln8/YAE7OiJVIAI/AAAAAAAABok/cV_xjsq-pi0DRjYAey73UUHfiwqFvz0zACLcBGAsYHQ/s804/Screenshot_2.png)

3. Masukan perintah cd /var/wwwuntuk masuk ke direktori /var/www dan perintah ls -lah untuk melihat file pada direktori

![https://1.bp.blogspot.com/-J6sYDp73tHg/YAErVuMY3hI/AAAAAAAABm4/L55zZOfMtys8qcfZ32iUo28SqvqQGHoHACLcBGAsYHQ/s407/Screenshot_3.png](https://1.bp.blogspot.com/-J6sYDp73tHg/YAErVuMY3hI/AAAAAAAABm4/L55zZOfMtys8qcfZ32iUo28SqvqQGHoHACLcBGAsYHQ/s407/Screenshot_3.png)

4. Masukkan perintah mkdir -p (nama file) untuk membuat file pada direktori

![https://1.bp.blogspot.com/-DyVg1KyL8Q4/YAErWNhvkYI/AAAAAAAABnA/xfQbVaDeRNcLiRHBPc_3l8cKoAeAPFtIACLcBGAsYHQ/s322/Screenshot_4.png](https://1.bp.blogspot.com/-DyVg1KyL8Q4/YAErWNhvkYI/AAAAAAAABnA/xfQbVaDeRNcLiRHBPc_3l8cKoAeAPFtIACLcBGAsYHQ/s322/Screenshot_4.png)

5. Masukkan perintah cd /etc/apache2untuk masuk ke direktori /etc/apache2

![https://1.bp.blogspot.com/-U6MdfTInW7w/YAErV6ekDpI/AAAAAAAABm8/Kpj6VoxfYH8CwMCNN5KHf4Kp6oPgjUfCACLcBGAsYHQ/s314/Screenshot_5.png](https://1.bp.blogspot.com/-U6MdfTInW7w/YAErV6ekDpI/AAAAAAAABm8/Kpj6VoxfYH8CwMCNN5KHf4Kp6oPgjUfCACLcBGAsYHQ/s314/Screenshot_5.png)

6. Masukan perintah cd sites-available untuk masuk ke direktori sites-available dan perintah ls -lah untuk melihat file yang ada pada direktori

![https://1.bp.blogspot.com/-Ipmp0QiPaN0/YAErWos5PsI/AAAAAAAABnE/zW1bNjKMbTE73rpEci43QNQ-dro5ny5dQCLcBGAsYHQ/s481/Screenshot_6.png](https://1.bp.blogspot.com/-Ipmp0QiPaN0/YAErWos5PsI/AAAAAAAABnE/zW1bNjKMbTE73rpEci43QNQ-dro5ny5dQCLcBGAsYHQ/s481/Screenshot_6.png)

7. Masukkan perintah cp 000-default.conf (namafile).conf seperti contoh dibawah ini :

![https://1.bp.blogspot.com/-qicDroTpxBE/YAErW6-XlNI/AAAAAAAABnM/RmZq-FLu3LEkFmeL-2dZTG277vBWYvGRgCLcBGAsYHQ/s611/Screenshot_7.png](https://1.bp.blogspot.com/-qicDroTpxBE/YAErW6-XlNI/AAAAAAAABnM/RmZq-FLu3LEkFmeL-2dZTG277vBWYvGRgCLcBGAsYHQ/s611/Screenshot_7.png)

8. Masukkan perintah nano (nama file).conf untuk mengedit file yang ada pada direktori

![https://1.bp.blogspot.com/-I0O5LA3dHQQ/YAErW8EmudI/AAAAAAAABnI/AOJQWyaRZqwaX9Zli0IjRkNt77l5y6huwCLcBGAsYHQ/s672/Screenshot_8.png](https://1.bp.blogspot.com/-I0O5LA3dHQQ/YAErW8EmudI/AAAAAAAABnI/AOJQWyaRZqwaX9Zli0IjRkNt77l5y6huwCLcBGAsYHQ/s672/Screenshot_8.png)

9. Masukkan perintah cd /var/wwwuntuk masuk ke direktori /var/www

![https://1.bp.blogspot.com/-xiO3Nhzn9f8/YAErXTCP3EI/AAAAAAAABnQ/6RzWVAUa0PQBJymNrb2MzrndK__4aZrRgCLcBGAsYHQ/s446/Screenshot_9.png](https://1.bp.blogspot.com/-xiO3Nhzn9f8/YAErXTCP3EI/AAAAAAAABnQ/6RzWVAUa0PQBJymNrb2MzrndK__4aZrRgCLcBGAsYHQ/s446/Screenshot_9.png)

10. Ubah hak akses direktori /var/www menjadi 755 dengan menggunakan perintah chmod -R 755 /var/www

![https://1.bp.blogspot.com/-5rEpHGJLomA/YAErRj5S3nI/AAAAAAAABl8/h42WWzICI98zhiEXl8CjqF6UTXfPdOPhQCLcBGAsYHQ/s381/Screenshot_10.png](https://1.bp.blogspot.com/-5rEpHGJLomA/YAErRj5S3nI/AAAAAAAABl8/h42WWzICI98zhiEXl8CjqF6UTXfPdOPhQCLcBGAsYHQ/s381/Screenshot_10.png)

11.  Masukkan perintah cd (nama file)untuk masuk ke direktori

![https://1.bp.blogspot.com/-L7isDR-d8gQ/YAErRh1jqyI/AAAAAAAABmA/3uuIT-U9XH81UkDZU9b2M85bQ1fAjFByACLcBGAsYHQ/s248/Screenshot_11.png](https://1.bp.blogspot.com/-L7isDR-d8gQ/YAErRh1jqyI/AAAAAAAABmA/3uuIT-U9XH81UkDZU9b2M85bQ1fAjFByACLcBGAsYHQ/s248/Screenshot_11.png)

12. Masukkan perintah touch (nama file).txt untuk membuat file kosong

![https://1.bp.blogspot.com/-ap-90fwqbZU/YAErSb6N7ZI/AAAAAAAABmE/-qiNgR6ISVseiLB7U26S6uSg85f1DkcqgCLcBGAsYHQ/s328/Screenshot_12.png](https://1.bp.blogspot.com/-ap-90fwqbZU/YAErSb6N7ZI/AAAAAAAABmE/-qiNgR6ISVseiLB7U26S6uSg85f1DkcqgCLcBGAsYHQ/s328/Screenshot_12.png)

13. Masukkan perintah nano (namafile).txt untuk mengedit teks

![https://1.bp.blogspot.com/-mABUVBgyNwE/YAErSRu9G1I/AAAAAAAABmI/Ni1vglL187UgeluC4QsY22IRO6gLMd3MACLcBGAsYHQ/s500/Screenshot_13.png](https://1.bp.blogspot.com/-mABUVBgyNwE/YAErSRu9G1I/AAAAAAAABmI/Ni1vglL187UgeluC4QsY22IRO6gLMd3MACLcBGAsYHQ/s500/Screenshot_13.png)

14. Masukkan perintah cd .. untuk keluar dari file

![https://1.bp.blogspot.com/-p5uqN6V9b8c/YAErSn1gBpI/AAAAAAAABmM/C6AOqePeLIATV0QwEp2XjyDwK4lJki5fACLcBGAsYHQ/s276/Screenshot_14.png](https://1.bp.blogspot.com/-p5uqN6V9b8c/YAErSn1gBpI/AAAAAAAABmM/C6AOqePeLIATV0QwEp2XjyDwK4lJki5fACLcBGAsYHQ/s276/Screenshot_14.png)

15. Masukkan perintah cd (nama file) untuk masuk ke direktori

![https://1.bp.blogspot.com/-gBLJe4ofyp0/YAErS9j2lpI/AAAAAAAABmQ/3j2Bwe6NsKwWsymEO6fbTimy0PNkjkzjwCLcBGAsYHQ/s291/Screenshot_15.png](https://1.bp.blogspot.com/-gBLJe4ofyp0/YAErS9j2lpI/AAAAAAAABmQ/3j2Bwe6NsKwWsymEO6fbTimy0PNkjkzjwCLcBGAsYHQ/s291/Screenshot_15.png)

16. Masukkan perintah touch (nama file).txt untuk membuat file kosong

![https://1.bp.blogspot.com/-fYYDfor6_ig/YAErTJQquFI/AAAAAAAABmU/5NRqOONXirU3x1qvnQYyobJ7FzG6-JrjwCLcBGAsYHQ/s417/Screenshot_16.png](https://1.bp.blogspot.com/-fYYDfor6_ig/YAErTJQquFI/AAAAAAAABmU/5NRqOONXirU3x1qvnQYyobJ7FzG6-JrjwCLcBGAsYHQ/s417/Screenshot_16.png)

17. Masukkan perintah nano (nama file).txt untuk mengedit teks

![https://1.bp.blogspot.com/-Gs68q3iDqkY/YAErTu4V9RI/AAAAAAAABmY/P2auEzHp-wo8zSbJhxzLwjmWnSxPS0KAACLcBGAsYHQ/s510/Screenshot_17.png](https://1.bp.blogspot.com/-Gs68q3iDqkY/YAErTu4V9RI/AAAAAAAABmY/P2auEzHp-wo8zSbJhxzLwjmWnSxPS0KAACLcBGAsYHQ/s510/Screenshot_17.png)

18. Masukkan perintah cd /etc/apache2/ untuk masuk ke direktori /etc/apache2/ dan perintah ls untuk melihat file yang ada pada direktori

![https://1.bp.blogspot.com/-LbHrcp-SmbY/YAErT2fv3WI/AAAAAAAABmg/sLeUefnwGE0JV_JlXqiwsCqSpggytZ9VQCLcBGAsYHQ/s614/Screenshot_18.png](https://1.bp.blogspot.com/-LbHrcp-SmbY/YAErT2fv3WI/AAAAAAAABmg/sLeUefnwGE0JV_JlXqiwsCqSpggytZ9VQCLcBGAsYHQ/s614/Screenshot_18.png)

19. Masuk ke perintah nano ports.conf untuk menambahkan virtual host menjadi Listen 8001

![https://1.bp.blogspot.com/-ioR30LYcw_Y/YAErT9lKSVI/AAAAAAAABmc/4ZkXXdhj-l87h5IDSv1Ceb6kpEi4i9cwgCLcBGAsYHQ/s626/Screenshot_19.png](https://1.bp.blogspot.com/-ioR30LYcw_Y/YAErT9lKSVI/AAAAAAAABmc/4ZkXXdhj-l87h5IDSv1Ceb6kpEi4i9cwgCLcBGAsYHQ/s626/Screenshot_19.png)

20. Masuk  perintah cd sites-availableuntuk masuk ke direktori sites-available dan ls -lah untuk melihat file yang ada pada direktori

![https://1.bp.blogspot.com/-VpA3t71QcrE/YAErUZ-D3WI/AAAAAAAABmo/Y_GfuzpZhNIEPphaoV7eO8577tzOUumwgCLcBGAsYHQ/s480/Screenshot_20.png](https://1.bp.blogspot.com/-VpA3t71QcrE/YAErUZ-D3WI/AAAAAAAABmo/Y_GfuzpZhNIEPphaoV7eO8577tzOUumwgCLcBGAsYHQ/s480/Screenshot_20.png)

21. Masukkan perintah nano (nama file).conf untuk mengedit teks

![https://1.bp.blogspot.com/-VeBuN_yREhc/YAErU-3NXSI/AAAAAAAABms/eU-Gsc0qEREong6qJCIa1DCNxdY7j17WwCLcBGAsYHQ/s670/Screenshot_21.png](https://1.bp.blogspot.com/-VeBuN_yREhc/YAErU-3NXSI/AAAAAAAABms/eU-Gsc0qEREong6qJCIa1DCNxdY7j17WwCLcBGAsYHQ/s670/Screenshot_21.png)

22. Masukkan perintah a2ensite (nama file).conf untuk mengaktifkan virtual host

![https://1.bp.blogspot.com/-jLQ2kjM6bzg/YAErVJgS7tI/AAAAAAAABmw/icmIsMjdPFkLNSdZQunwi-x-rtXdRsbYgCLcBGAsYHQ/s511/Screenshot_22.png](https://1.bp.blogspot.com/-jLQ2kjM6bzg/YAErVJgS7tI/AAAAAAAABmw/icmIsMjdPFkLNSdZQunwi-x-rtXdRsbYgCLcBGAsYHQ/s511/Screenshot_22.png)

                                             Lalu aktifkan dengan perintah systemctl reload apache2

![https://1.bp.blogspot.com/-UzUY8-vLRiE/YAErVHH7SPI/AAAAAAAABm0/1bohxHKWYto6GMe1D8t_CtFT3QZNGQh3gCLcBGAsYHQ/s535/Screenshot_23.png](https://1.bp.blogspot.com/-UzUY8-vLRiE/YAErVHH7SPI/AAAAAAAABm0/1bohxHKWYto6GMe1D8t_CtFT3QZNGQh3gCLcBGAsYHQ/s535/Screenshot_23.png)

23. Kemudian bukalah browser dan masukkan ip, lalu masuk ke file yang sudah dibuat

![https://1.bp.blogspot.com/-F87EdUNBMDA/YAE6Ob1O7_I/AAAAAAAABn4/oqgoNhQADYsS1Lc6-Vm7CR1IJ5r4Lc4aQCLcBGAsYHQ/s459/Screenshot_61.png](https://1.bp.blogspot.com/-F87EdUNBMDA/YAE6Ob1O7_I/AAAAAAAABn4/oqgoNhQADYsS1Lc6-Vm7CR1IJ5r4Lc4aQCLcBGAsYHQ/s459/Screenshot_61.png)

                                                    Seperti ini tampilannya 

![https://1.bp.blogspot.com/-nd2hQcgauXU/YAE6OrwUFtI/AAAAAAAABn8/mI5doVbyb7kcB4OVjachm36fQmO8I-LlwCLcBGAsYHQ/s389/Screenshot_62.png](https://1.bp.blogspot.com/-nd2hQcgauXU/YAE6OrwUFtI/AAAAAAAABn8/mI5doVbyb7kcB4OVjachm36fQmO8I-LlwCLcBGAsYHQ/s389/Screenshot_62.png)

24. Tambahkan tab pada browser dan masukkan kembali ipnya, tambahkan host 8001, lalu masuk ke file yang sudah dibuat

![https://1.bp.blogspot.com/-8k5f-qcPyQk/YAE6PTUoiDI/AAAAAAAABoI/wXgURJHM3FgolnWnnIYUtIR5l838OSsbQCLcBGAsYHQ/s458/Screenshot_66.png](https://1.bp.blogspot.com/-8k5f-qcPyQk/YAE6PTUoiDI/AAAAAAAABoI/wXgURJHM3FgolnWnnIYUtIR5l838OSsbQCLcBGAsYHQ/s458/Screenshot_66.png)

                                                  Seperti ini tampilannya

![https://1.bp.blogspot.com/-5lMgcGJ5pWM/YAE6QKBmXWI/AAAAAAAABoM/w2G98HVTy3YtaNWqSPfczqUDkkCBTaK-wCLcBGAsYHQ/s458/Screenshot_67.png](https://1.bp.blogspot.com/-5lMgcGJ5pWM/YAE6QKBmXWI/AAAAAAAABoM/w2G98HVTy3YtaNWqSPfczqUDkkCBTaK-wCLcBGAsYHQ/s458/Screenshot_67.png)