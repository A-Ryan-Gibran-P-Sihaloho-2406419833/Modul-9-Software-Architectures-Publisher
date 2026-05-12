## Memahami Publisher dan Message Broker

**a. Berapa banyak data yang akan dikirim oleh program publisher ke message broker dalam sekali jalan?**
Program publisher akan mengirimkan 5 data (event) ke *message broker* dalam satu kali eksekusi (satu proses *run*). Kelima data tersebut berisi informasi *user_id* dan *user_name* dari Amir, Budi, Cica, Dira, dan Emir.

**b. URL "amqp://guest:guest@localhost:5672" sama dengan yang ada di program subscriber, apa artinya?**
Artinya, baik program *publisher* maupun *subscriber* terhubung ke *instance* (server) RabbitMQ (*message broker*) yang sama persis. Program *publisher* menggunakan URL tersebut untuk mengetahui ke mana ia harus mengirim (mempublikasikan) antrean pesan, sedangkan program *subscriber* menggunakan URL yang sama untuk mendengarkan dan mengambil (mengonsumsi) pesan-pesan tersebut dari server yang sama.

## Menjalankan RabbitMQ sebagai Message Broker
Berikut adalah tampilan RabbitMQ Management UI yang berhasil dijalankan menggunakan Docker:

![RabbitMQ Running](img.png)

## Sending and Processing Event

![Terminal Activity](img_1.png)

**Apa yang terjadi?**
Ketika menjalankan perintah `cargo run` pada direktori publisher, program publisher mengirimkan 5 data event secara berurutan ke *message broker* (RabbitMQ). Kemudian, program subscriber yang sedang *listening* ke *message broker* yang sama mengambil antrean pesan tersebut dan memprosesnya (mencetaknya ke terminal).