Server HTTP Apache atau Server Web / WWW Apache adalah web server yang dapat dijalankan di banyak sistem operasi yang berguna untuk melayani dan memfungsikan situs web. Protokol yang digunakan untuk melayani fasilitas web / www ini menggunakan HTTP.

langkah-langkah:

1. Login debian 

![https://1.bp.blogspot.com/-N6sw0Lt4YhM/X_RRgSl8iJI/AAAAAAAABYA/vrczTZugLMUlVIoqw-AJ4tKkUpQ4AbloQCLcBGAsYHQ/s591/Screenshot_1.png](https://1.bp.blogspot.com/-N6sw0Lt4YhM/X_RRgSl8iJI/AAAAAAAABYA/vrczTZugLMUlVIoqw-AJ4tKkUpQ4AbloQCLcBGAsYHQ/s591/Screenshot_1.png)

                                                     Dan cek ip menggunakan perintah **ip a**

![https://1.bp.blogspot.com/-hGro5syQadg/X_RRhtU9ZfI/AAAAAAAABYY/ySzBcEvUMXoNue8oWM3EyZuBWK1F88GqgCLcBGAsYHQ/s802/Screenshot_2.png](https://1.bp.blogspot.com/-hGro5syQadg/X_RRhtU9ZfI/AAAAAAAABYY/ySzBcEvUMXoNue8oWM3EyZuBWK1F88GqgCLcBGAsYHQ/s802/Screenshot_2.png)

2. Pastikan apakah jaringan telah tersambung mengunakan perintah **ping google.com**

![https://1.bp.blogspot.com/-t9tq03dH5tE/X_RRh6bB5iI/AAAAAAAABYc/ork2gLHZq2496nsauckeJJu41OeYk2ligCLcBGAsYHQ/s529/Screenshot_3.png](https://1.bp.blogspot.com/-t9tq03dH5tE/X_RRh6bB5iI/AAAAAAAABYc/ork2gLHZq2496nsauckeJJu41OeYk2ligCLcBGAsYHQ/s529/Screenshot_3.png)

3. Kemudian install packet apache web server menggunakan perintah **apt install apache2 -y** dan tunggu proses installasi selesai

![https://1.bp.blogspot.com/-S8_QCO8O9BI/X_RSBkdJx5I/AAAAAAAABZQ/3U4OMO8JguMMrIflLS-XfxqYDMegt2nvgCLcBGAsYHQ/s799/Screenshot_4.png](https://1.bp.blogspot.com/-S8_QCO8O9BI/X_RSBkdJx5I/AAAAAAAABZQ/3U4OMO8JguMMrIflLS-XfxqYDMegt2nvgCLcBGAsYHQ/s799/Screenshot_4.png)




4. Setelah installasi selesai masukkan perintah **systemctl status apache2** untuk mengecek status untuk melakukan koneksi

![https://1.bp.blogspot.com/-HYLYb0s1twE/X_RRiM5L86I/AAAAAAAABYk/KWELirpiofgGs3OS_JeewtsyoSP6TJ-DQCLcBGAsYHQ/s801/Screenshot_5.png](https://1.bp.blogspot.com/-HYLYb0s1twE/X_RRiM5L86I/AAAAAAAABYk/KWELirpiofgGs3OS_JeewtsyoSP6TJ-DQCLcBGAsYHQ/s801/Screenshot_5.png)

5. Bukalah browser lalu ketik alamat IP Server untuk memverifikasi bahwa semuanya berfungsi dengan benar. lihat hasilnya jika seperti gambar maka kita akan dibawa ke halaman awal default apache

![https://1.bp.blogspot.com/-VJ4GWYeNDYo/X_RRihJgf0I/AAAAAAAABYo/v1KoWTtoG0Mdm9c7HGhcyp01rpcY_aVRQCLcBGAsYHQ/s1362/Screenshot_6.png](https://1.bp.blogspot.com/-VJ4GWYeNDYo/X_RRihJgf0I/AAAAAAAABYo/v1KoWTtoG0Mdm9c7HGhcyp01rpcY_aVRQCLcBGAsYHQ/s1362/Screenshot_6.png)

6. Masuk kedalam folder apache degan perintah **cd /etc/apache2**, masukkan perintah **ls -lah** untuk menampilkan seluruh file yang berada pada folder tersebut

![https://1.bp.blogspot.com/-P2HQVglQCgA/X_RRik7h5SI/AAAAAAAABYs/1Ds_CCKTOgIEj9dzKqvo_Iz-tZu6l2_BgCLcBGAsYHQ/s466/Screenshot_7.png](https://1.bp.blogspot.com/-P2HQVglQCgA/X_RRik7h5SI/AAAAAAAABYs/1Ds_CCKTOgIEj9dzKqvo_Iz-tZu6l2_BgCLcBGAsYHQ/s466/Screenshot_7.png)

7. Masuk juga kedalam folder yang lain dengan perintah **cd sites-available** dan gunakan perintah **ls -lah** untuk menampilkan seluruh file 

![https://1.bp.blogspot.com/-FH_dL_UpT1M/X_RRioDsUXI/AAAAAAAABYw/I5B__XkUuWErD1lzUSXAKofoS5B-ww7xwCLcBGAsYHQ/s468/Screenshot_8.png](https://1.bp.blogspot.com/-FH_dL_UpT1M/X_RRioDsUXI/AAAAAAAABYw/I5B__XkUuWErD1lzUSXAKofoS5B-ww7xwCLcBGAsYHQ/s468/Screenshot_8.png)

8. Masukkan perintah **less 000-default.conf** untuk menampilkan konten file atau output dari suatu perintah dalam halaman 000-default.conf

![https://1.bp.blogspot.com/-wIWgdZrjyKY/X_RRjLs3VvI/AAAAAAAABY0/5vHPxr6uQW4HTP_KeD3r2sh9aRLRz-d0QCLcBGAsYHQ/s674/Screenshot_9.png](https://1.bp.blogspot.com/-wIWgdZrjyKY/X_RRjLs3VvI/AAAAAAAABY0/5vHPxr6uQW4HTP_KeD3r2sh9aRLRz-d0QCLcBGAsYHQ/s674/Screenshot_9.png)

9. Masukkan perintah **less default-ssl.conf** untuk menampilkan konten file atau output dari suatu perintah dalam halaman default-ssl.conf

![https://1.bp.blogspot.com/-l1LooaX51lU/X_RRgfQmdKI/AAAAAAAABYI/3JDSbDtNEpoEV9-7RdRuJieZlb7v9iPFgCLcBGAsYHQ/s525/Screenshot_11.png](https://1.bp.blogspot.com/-l1LooaX51lU/X_RRgfQmdKI/AAAAAAAABYI/3JDSbDtNEpoEV9-7RdRuJieZlb7v9iPFgCLcBGAsYHQ/s525/Screenshot_11.png)

Seperti ini tampilannya

![https://1.bp.blogspot.com/-FnhvvaG20kk/X_RRgW4jYBI/AAAAAAAABYE/09QA3_PpP2M-zQ-znJJ6zJoOdcgbT9x5wCLcBGAsYHQ/s702/Screenshot_10.png](https://1.bp.blogspot.com/-FnhvvaG20kk/X_RRgW4jYBI/AAAAAAAABYE/09QA3_PpP2M-zQ-znJJ6zJoOdcgbT9x5wCLcBGAsYHQ/s702/Screenshot_10.png)

10. Kita keluar dari folder sites-available dengan perintah **cd ..** dan masukkan perintah **ls -lah** untuk menampilkan seluruh file

![https://1.bp.blogspot.com/-Oxk9iBQ6HtQ/X_RRhDDkkuI/AAAAAAAABYM/K2r9JAS64x8-XAVZem8nqya_HN1kh82VQCLcBGAsYHQ/s471/Screenshot_12.png](https://1.bp.blogspot.com/-Oxk9iBQ6HtQ/X_RRhDDkkuI/AAAAAAAABYM/K2r9JAS64x8-XAVZem8nqya_HN1kh82VQCLcBGAsYHQ/s471/Screenshot_12.png)

11. Masuklah kedalam folder sites-enbaled dengan menggunakan perintah **cd sites-enabled** dan gunakan perintah **ls -lah** untuk menampilkan seluruh file yang terdapat dalam folder tersebut

![https://1.bp.blogspot.com/-KLHqnzhCMLc/X_RRhcrA5JI/AAAAAAAABYQ/cpykapQJKvwA5zohRKhJR3c3IV8JHDaigCLcBGAsYHQ/s791/Screenshot_13.png](https://1.bp.blogspot.com/-KLHqnzhCMLc/X_RRhcrA5JI/AAAAAAAABYQ/cpykapQJKvwA5zohRKhJR3c3IV8JHDaigCLcBGAsYHQ/s791/Screenshot_13.png)

12. Lihat isi file 000-default.conf dengan menggunakan perintah **cat 000-default.conf**


![https://1.bp.blogspot.com/-2xFbn5eOA28/X_RRhbSxGEI/AAAAAAAABYU/H-I4_3r5RXcxlYhOhR7mML8EW-hrqsj0ACLcBGAsYHQ/s659/Screenshot_14.png](https://1.bp.blogspot.com/-2xFbn5eOA28/X_RRhbSxGEI/AAAAAAAABYU/H-I4_3r5RXcxlYhOhR7mML8EW-hrqsj0ACLcBGAsYHQ/s659/Screenshot_14.png)