## Docker

Bayangkan ketika kita ingin memelihara 2 jenis ikan, yang satu adalah ikan air tawar, dan yang satu adalah ikan air asin, sementara kita hanya punya satu akuarium. Salah satu solusi yang terpikirkan adalah dengan memasang penyekat kedap air pada akuairum sehingga yang satu dapat diisi dengan air tawar dan yang satunya lagi dapat diisi dengan air asin. Kurang lebih seperti itulah docker bekerja.

![ilustrasi docker](https://www.docker.com/wp-content/uploads/2021/11/docker-containerized-appliction-blue-border_2.png)

Pada ilustrasi diatas, Docker membuat sebuah kontainer untuk masing-masing aplikasi dengan *environment* yang berbeda-beda, yang masing-masing kontainer memiliki *environment* yang mendukung aplikasi di dalamnya.

Sebelum kita mendalami penggunaan Docker pada Laravel, alangkah baiknya untuk melakukan instalasi Docker terlebih dahulu.

### Pada Ubuntu

[cek di sini](https://docs.docker.com/engine/install/ubuntu/)

### Pada Windows

Lakukan instalasi WSL (Windows Subsystem for Linux) terlebih dahulu [di sini](https://docs.microsoft.com/en-us/windows/wsl/setup/environment), barulah kemudian instal docker [di sini](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-containers).

> Disclaimer: jika ukuran RAM kalian dibawah 8 GB (disarankan setidaknya memiliki RAM 12 GB atau lebih), disarankan untuk menginstall docker pada linux (bisa menggunakan virtual box atau dual boot)

### Docker pada Laravel

Salah satu ciri-ciri adanya aplikasi yang menggunakan Docker, maka terdapat file `docker-compose.yml`.

![docker-compose](https://user-images.githubusercontent.com/86661387/218696366-a15d3f5b-285f-493c-9296-b3aa99bd9cc2.png)

Buatlah sebuah file dengan nama `docker-compose.yml` dan isikan file tersebut dengan contoh di bawah.

```yml
services:
  # Database
  db:
    platform: linux/x86_64
    image: mysql:5.7
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    ports:
      - "3306:3306"
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: yourdb
      MYSQL_PASSWORD: password
    networks:
      - mysql-phpmyadmin

  # phpmyadmin
  phpmyadmin:
    depends_on:
      - db
    image: phpmyadmin
    restart: always
    ports:
      - "8090:80"
    environment:
      PMA_HOST: db
      MYSQL_ROOT_PASSWORD: password
    networks:
      - mysql-phpmyadmin

networks:
  mysql-phpmyadmin:

volumes:
  db_data:
```

Pada file diatas, nantinya Docker akan membuat sebuah kontainer dengan 2 layanan, yaitu *database* `mysql` dan `phpmyadmin` menggunakan *image* yang sudah ada pada [Docker Hub](https://hub.docker.com/). Jalankan command berikut untuk membuat kontainer yang diinginkan.

```bash
docker compose up -d
```

![docker compose up](https://user-images.githubusercontent.com/86661387/218700554-f6ba3487-9610-4b22-adf1-fba363d95dad.png)

> konsep image dan kontainer di sini mirip seperti konsep class dan object. class adalah sesuatu yang ada pada source code kita, dan object adalah hasil instansiasi dari class tersebut.

Buka `http://localhost:8090/` (phpmyadmin dapat diakses pada port 8090 sesuai dengan isi `docker-compose.yml`).

![phpmyadmin](https://user-images.githubusercontent.com/86661387/218703417-51d4ab21-533d-464c-af87-9f307394b155.png)

Kredensial dari `phpmyadmin` sudah ada pada `docker-compose.yml`, yaitu `root:password`.

![phpmyadmin setelah login](https://user-images.githubusercontent.com/86661387/218703900-790a5850-5b35-43c6-8377-b1832af00e95.png)

Kini *project* kita sudah memiliki sebuah *database* `mysql` yang dapat diakses melalui `phpmyadmin`. Sebelum melakukan migrasi, pastikan pada file `.env`, kredensial *database* sudah cocok dengan kredensial pada `phpmyadmin`.

![env](https://user-images.githubusercontent.com/86661387/218704661-3e6461e8-e794-4801-9325-e558e139eedf.png)

Kemudian lakukanlah migrasi seperti yang sudah diajarkan.

![image](https://user-images.githubusercontent.com/86661387/218705177-83f0c986-83df-49cc-b426-3276233c5b2a.png)

Jika migrasi sukses, maka *project* kita sudah terhubung pada *database* yang ada di dalam kontainer Docker.

> Catatan: penulis lupa melakukan *screenshot* saat pertama kali melakukan migrasi, sehingga menggunakan *rollback* untuk memperlihatkan proses migrasi.