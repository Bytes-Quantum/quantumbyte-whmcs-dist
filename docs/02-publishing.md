# Publishing

From 1.6, your customers run their own apps. QuantumByte builds the app and
hands the customer one file to run it, `docker-compose.yml`. The customer
starts it on any server they choose. QuantumByte keeps no list of servers,
checks no domain and sees nothing of the server.

1. [What the customer does](#what-the-customer-does)
2. [What the server needs](#what-the-server-needs)
3. [The web server in front](#the-web-server-in-front)
4. [Updating an app](#updating-an-app)
5. [What you control](#what-you-control)
6. [What nobody can do any more](#what-nobody-can-do-any-more)
7. [If you sell VPS plans](#if-you-sell-vps-plans)
8. [A reply for your support team](#a-reply-for-your-support-team)

## What the customer does

1. Builds the app in AI Builder, signed in from your client area with
   **Open AI Builder**.
2. Presses **Publish App**, then **Publish Now**. QuantumByte makes the app
   into a Docker image.
3. When the build is done, presses **Show docker-compose.yml**. The button is
   also in **Deployment Settings** (in the menu under the app's name).
   QuantumByte may ask for a code from an authenticator app, or ask the
   customer to set one up first. The customer then chooses the database:
   **Include MongoDB** (MongoDB runs beside the app) or **Just the app** (the
   customer has a MongoDB of their own).
4. Saves the file as `docker-compose.yml` in an empty folder on the server.
   With **Just the app**, follows
   [Using your own MongoDB](#using-your-own-mongodb) first. Then runs, in
   that folder:

   ```sh
   chmod 600 docker-compose.yml
   docker compose up -d
   ```

   No registry login is needed.
5. The app answers on `127.0.0.1:3000`. If port 3000 is taken, the customer
   changes `x-port` near the top of the file. The customer points their
   domain at the server, opens ports 80 and 443, and sets up
   [a web server with HTTPS](#the-web-server-in-front). QuantumByte gives the
   app no address and does not check the domain or the server. Your WHMCS
   writes and shows no DNS for the app.
6. As soon as the domain works, opens `https://<their domain>/sign-in` and
   creates the first account. **The first person to register owns the app**
   and everything it collects, so the customer should not leave this for
   later.

**Things to note**

- The image link in the file works for 30 minutes. After that, the customer
  needs a new file to install or update. Getting a new file stops the old
  link. An app that is already running doesn't need the link.
- The file holds the app's passwords, so it must stay private.
- If the download stalls for several minutes, the customer presses Ctrl+C
  and runs `docker compose up -d` again.

### Using your own MongoDB

With **Just the app**, the customer puts the address of their MongoDB between
the quotes at `x-mongodb-uri`, near the top of the file:

- The address must include the database name, as in
  `mongodb://user:password@db.example.com:27017/app?authSource=admin`.
- Each `$` in it must be written as `$$`, and each `'` as `''`.
- `localhost` does not work: inside the app's container it means the
  container itself.

## What the server needs

- An x86-64 (Intel or AMD) processor. Apps don't run on ARM servers.
- Docker with the Compose plugin 2.23.1 or later. To check the version,
  run `docker compose version`.
- For **Include MongoDB**, a processor with AVX: MongoDB 7 does not start
  without it. Some VPS plans hide AVX from the VM. To check, run
  `grep -c avx /proc/cpuinfo` on the server: 0 means no AVX. The customer can
  then choose **Just the app** and use a MongoDB hosted elsewhere.
- Outbound HTTPS (443), on install and on every update, to QuantumByte's
  registry and API (both named in `docker-compose.yml`) and to Docker Hub
  for the MongoDB image, which both database options use.

## The web server in front

The web server must pass the app's domain name on to the app. Without it,
the app refuses sign-in and every form.

- **Caddy** does it by itself: `reverse_proxy 127.0.0.1:3000` is enough.
- **Apache** needs `ProxyPreserveHost On`.
- **nginx** needs the `Host` line below. It also refuses uploads over 1 MB
  unless `client_max_body_size` is set.

```nginx
client_max_body_size 20m;
location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

## Updating an app

1. The customer presses **Package ready** → **Publish latest changes** →
   **Republish Now**.
2. When the build is done, they press **Show docker-compose.yml** and choose
   **the same database option as before**. The file always opens on
   **Include MongoDB**. Choosing that for an app that uses the customer's own
   MongoDB starts the app with an empty database.
3. They replace the old file. The new one doesn't keep their edits, so they
   make them again: `x-mongodb-uri` with **Just the app**, and `x-port` if
   they changed it.
4. They run `docker compose up -d` again. The app's data stays.

**If the app was first installed from four files** instead of one
`docker-compose.yml`, the old settings are in `local.env`. Before starting
the new file, the customer carries them over:

- With the included MongoDB: the database password in `local.env` replaces
  the one in the new file, at both `x-mongodb-uri` and
  `MONGO_INITDB_ROOT_PASSWORD`.
- With their own MongoDB: `MONGODB_URI` from `local.env` goes to
  `x-mongodb-uri`.
- Settings they added to `local.env` themselves go under the app's
  `environment`.

## What you control

| You do | What happens |
| --- | --- |
| **Suspend** the AI Builder service | Publishing is paused for the apps made under it: they get no new releases. The customer can still sign in and build. |
| **Unsuspend** | Publishing works again. |
| **Terminate** every AI Builder service of the customer | The account closes. The link in the customer's `docker-compose.yml` stops working, so no new image or content can be downloaded. |
| **Create** the terminated service again, within 30 days | The account is restored and the customer can get a new `docker-compose.yml`. |

After the customer signs in to QuantumByte, plans and credits are all that
is left for you to manage. Credits, plans and renewals work as before
([Operations](04-operations.md)).

## What nobody can do any more

An app already running on the customer's server keeps running. Neither
QuantumByte nor the module can stop it. Suspending or terminating changes
only what the customer can publish and download from now on.

QuantumByte and the module also cannot:

- see which servers a customer has, or whether an app runs on them;
- see a server's address, health or last release;
- limit how many servers a customer uses;
- reach into a server: nothing of QuantumByte runs there that connects back
  to it.

The customer's server, data, backups and certificates belong to the customer.
QuantumByte makes no backups of a published app's data: the customer makes
their own.

## If you sell VPS plans

A VPS you sell is a server like any other. A customer may run their app on
it, but the module no longer registers it at QuantumByte or links it from
the VPS's page. You still run the machine, and you set its domain record
yourself with your own DNS tools. Check that your plans meet
[What the server needs](#what-the-server-needs), especially AVX.

## A reply for your support team

Paste this when a customer asks how to run their app.

**English**

> **How do I run my app on my server?**
>
> Your server needs an Intel or AMD processor and Docker with the Compose
> plugin 2.23.1 or later. To use **Include MongoDB**, the processor also
> needs AVX: run `grep -c avx /proc/cpuinfo` on the server, and 0 means it has
> none.
>
> 1. Press **Open AI Builder** in our client area. On your app, press
>    **Publish App**, then **Publish Now**.
> 2. When the build is done, press **Show docker-compose.yml** and choose
>    **Include MongoDB**, or **Just the app** if you have a MongoDB of your
>    own.
> 3. Save the file as `docker-compose.yml` in an empty folder on your
>    server. With **Just the app**, put your MongoDB's address at
>    `x-mongodb-uri` near the top, with the database name in it. Write each
>    `$` as `$$`.
> 4. Within 30 minutes, run `chmod 600 docker-compose.yml` and then
>    `docker compose up -d` in that folder. After 30 minutes you need a new
>    file. If the download stalls for several minutes, press Ctrl+C and run
>    `docker compose up -d` again. Keep the file private: it holds your
>    app's passwords.
> 5. Point your domain at your server and put a web server with HTTPS in
>    front of `127.0.0.1:3000`. With nginx, add
>    `proxy_set_header Host $host;`, or sign-in will fail.
> 6. Right after that, open `https://<your domain>/sign-in` and create the
>    first account. The first person to register owns the app.
>
> To update the app, press **Package ready** → **Publish latest changes** →
> **Republish Now**. Get a new `docker-compose.yml` with the **same database
> option as before**, make your edits to `x-mongodb-uri` and `x-port` again,
> replace the old file and run `docker compose up -d`. Your data stays.
>
> We cannot see what runs on your server. Please make your own backups.

**Bahasa Indonesia**

> **Bagaimana cara menjalankan aplikasi saya di server saya?**
>
> Server Anda memerlukan prosesor Intel atau AMD, serta Docker dengan plugin
> Compose versi 2.23.1 atau lebih baru. Untuk memakai **Sertakan MongoDB**,
> prosesornya juga harus mendukung AVX: jalankan
> `grep -c avx /proc/cpuinfo` di server, dan hasil 0 berarti tidak mendukung.
>
> 1. Tekan **Open AI Builder** di area klien kami. Pada aplikasi Anda, tekan
>    **Publish App**, lalu **Publikasikan Sekarang**.
> 2. Setelah build selesai, tekan **Tampilkan docker-compose.yml** lalu
>    pilih **Sertakan MongoDB**, atau **Aplikasinya saja** jika Anda punya
>    MongoDB sendiri.
> 3. Simpan filenya sebagai `docker-compose.yml` dalam folder kosong di
>    server Anda. Jika memilih **Aplikasinya saja**, isi alamat MongoDB Anda
>    pada `x-mongodb-uri` di bagian atas file, lengkap dengan nama
>    databasenya. Tulis setiap `$` sebagai `$$`.
> 4. Dalam waktu 30 menit, jalankan `chmod 600 docker-compose.yml` lalu
>    `docker compose up -d` di folder itu. Setelah 30 menit, Anda perlu
>    mengambil file baru. Jika unduhan macet selama beberapa menit, tekan
>    Ctrl+C lalu jalankan `docker compose up -d` lagi. Jaga kerahasiaan file
>    ini karena berisi kata sandi aplikasi Anda.
> 5. Arahkan domain Anda ke server Anda dan pasang web server dengan HTTPS
>    di depan `127.0.0.1:3000`. Jika memakai nginx, tambahkan
>    `proxy_set_header Host $host;`. Tanpa baris itu, login akan gagal.
> 6. Segera setelah itu, buka `https://<domain Anda>/sign-in` dan buat akun
>    pertama. Orang pertama yang mendaftar menjadi pemilik aplikasi.
>
> Untuk memperbarui aplikasi, tekan **Paket aplikasi siap** →
> **Publikasikan perubahan terbaru** → **Publikasikan Ulang**. Ambil
> `docker-compose.yml` yang baru dengan **pilihan database yang sama seperti
> sebelumnya**, ulangi perubahan Anda pada `x-mongodb-uri` dan `x-port`,
> ganti file yang lama, lalu jalankan `docker compose up -d`. Data Anda tetap
> ada.
>
> Kami tidak bisa melihat apa yang berjalan di server Anda. Mohon buat
> sendiri cadangan datanya.
