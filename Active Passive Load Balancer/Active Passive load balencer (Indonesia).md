# Active/Passive load balancer (Indonesia)

## Pendahuluan

Active/Passive load balancer adalah sebuah konsep arsitektur untuk membangun sebuah sistem yang tahan terhadap gangguan yang dapat menyebabkan layanan sistem tersebut berhenti dengan cara membuat alternative server sebagai backup.

Tujuan dari writeup ini adalah untuk melakukan simulasi bagaimana membangun sebuah active/passive load balancer.

#### Tools :

1. Virtual Machine dengan sistem operasi linux ubuntu server sebanyak 4
2. Haproxy 
3. Keepalived
4. Browser
5. Nginx

#### Arsitektur :

![image.png](Active%20Passive%20load%20balencer%20(Indonesia)/image.png)

Saat client mengakses sebuah web, request tersebut akan dikirim ke active load balancer server melalui virtual IP. jika active balancer server mengalami gangguan, request akan di alihkan ke passive load balancer server. Untuk mengatur server active atau passive yang akan menangani requests, kita menggunakan keepalived.

Saat berhasil menjangkau active/passive load balancer server, haproxy akan mengatur penyebaran beban request ke semua web server yang tersedia untuk menangani ketika terjadi sangat banyak request sehingga tidak terjadi down.

Pada web server, Nginx digunakan untuk membuat web service

## Step by Step

### 1. Persiapan

Untuk melakukan simulasi ini diperlukan 4 buah virtual machine, yang dimana 2 vm sebagai web server dan 2 vm lagi sebagai active/passive load balancer.

QEMU/KVM digunakan dengan gui virt-manager untuk membuat virtual machine

![screenshot_20260606_204138.png](Active%20Passive%20load%20balencer%20(Indonesia)/screenshot_20260606_204138.png)

### 2. Installation dependency

Pada ubuntu-serv1 (ubuntu25.10) dan ubuntu-serv2 diinstall Nginx

Pada ubuntu-serv3 dan ubuntu-serv4 install haproxy dan keepalived

### 3. Configuration

Pada ubuntu-serv1 buatlah sebuah web sederhana untuk simulasi,kemudian letakan di  /var/www/html/index.html

```jsx
echo "<h1>respone 1</h1>" | tee /var/www/html/index.html
```

Kemudian lakukan hal yang hampir serupa pada ubuntu-serv2

```jsx
echo "<h1>respone 2</h1>" | tee /var/www/html/index.html
```

Jika sudah, maka jika kita coba akses di browser dengan IP [localhost](http://localhost) yg tersedia.

Untuk mengecheck IP gunakan perintah berikut :

```jsx
//untuk mengetahui interface yg digunakan gunakan perintah berikut
ip link
//untuk mengetahui IP nya gunakan ini
ip addr show enp0n1 //enp0n1 hanya contoh, kalian bisa check interface kalian di ip link
```

Hasil ketika mencoba mengakses web nya

```jsx
http://192.168.xxx.1/
```

![image.png](Active%20Passive%20load%20balencer%20(Indonesia)/9cc67f7f-69db-44ed-9db7-9ca024bbb6e3.png)

```jsx
http://192.168.xxx.2/
```

![image.png](Active%20Passive%20load%20balencer%20(Indonesia)/d4c13ba2-51d0-4ade-9ff1-8912801b8f8d.png)

Setelah berhasil sekarang kita malakukan konfigurasi terhadap server 3 dan 4 yang merupakan active/passive load balancer server

Pada server 3 dan 4 pergi ke /etc/haproxy/haproxy.cfg untuk melakukan konfigurasi, lalu tambahkan bagian ini di line paling bawah

```jsx

frontend http_front
        bind *:80
        stats uri /haproxy?stats
        default_backend http_back

backend http_back
        balance roundrobin
        server web01 192.168.xxx.1:80 check
        server web02 192.168.xxx.2:80 check   
```

frontend http_front digunakan untuk cara client (keepalived) untuk mengakses

dan stats uri digunakan untuk interface statistik haproxy, dapaat diakses melalui

```jsx
http://192.168.xxx.100/haproxy?stats
```

Berikut tampilan statistiknya

![image.png](Active%20Passive%20load%20balencer%20(Indonesia)/image%201.png)

backend http_back untuk mengatur pembagian beban kerja dengan algoritma roundrobin

Jika sudah, sekarang lakukan konfigurasi terhadap keepalived, untuk mengkonfigurasinya, dapat melalui /etc/keepalive/keepalive.conf

Gunakan konfigurasi berikut di ubuntu-serv3:

```jsx
global_defs {
    enable_script_security
    script_user root
}
vrrp_script check_haproxy {
    script "/usr/bin/pidof haproxy"
    interval 2
    weight 2
    user root
}
vrrp_instance VI_1 {
    state MASTER
    interface enp1s0
    virtual_router_id 51
    priority 101
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass rahasia1
    }
    virtual_ipaddress {
        192.168.xxx.100
       # Virtual IP (VIP)
    }
    track_script {
        check_haproxy
    }
}
```

Pada ubuntu-serv4 gunakan configuration berikut:

```jsx
orde4@orde4:/etc/keepalived$ sudo cat keepalived.conf
global_defs {
    enable_script_security
    script_user root
}
vrrp_script check_haproxy {
    script "/usr/bin/pidof haproxy"
    interval 2
    weight 2
    user root
}
vrrp_instance VI_1 {
    state BACKUP
    interface enp1s0
    virtual_router_id 51
    priority 100
             # Angka lebih tinggi = Prioritas Utama (Active)
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass rahasia1
    }
    virtual_ipaddress {
        192.168.xxx.100
       # Virtual IP (VIP)
    }
    track_script {
        check_haproxy
    }
}
```

Ubuntu-serv3 ini menggunakan state master dengan priority 101 yang artinya ini merupakan active server sedangkan pada ubuntu-serv4 menggunakan state backup dengan priority  100 yang artinya server ini adadlah server passive yang akan menggantikan ubuntu-serv3 secara otomatis jika ada agangguan.

virtual_ipaddres adalah ip yang akan di akses oleh client

Note : pada konfigurasi ini IP hanya contoh saja, itulah kenapa terdapat xxx pada 192.168.xxx.1

## Testing

### Test pembagian beban kerja  web server

pertama akses web nya menggunakan virtual ip yang di konfigurasi pada keepalived, pada kasus ini ip nya adalah 192.168.xxx.100 

```jsx
http://192.168.xxx.100/
```

jikaa sudah maka tampilanyaa sebagai berikut

![screenshot_20260606_211949.png](Active%20Passive%20load%20balencer%20(Indonesia)/screenshot_20260606_211949.png)

ini mengidentifikasikan bahwa yang di load berasal dari ubuntu-serv2. 

kemeudian jika dilakukan refresh lagi hasilnya sebagai berikut :

![screenshot_20260606_212113.png](Active%20Passive%20load%20balencer%20(Indonesia)/screenshot_20260606_212113.png)

Ini mengidentifikasikan bahawa sekarang menggunakan ubuntu-serv1

jadi pembagian beban kerja sudah berhasil

### Test active/passive server

Untuk melakukan test pada hal ini, kita akan mencoba mematikan server utama yaitu active server.

gunakan perintah berikut pada ubuntu-serv3 untuk stop layanan keepalived

```jsx
sudo systemctl stop keepalived
```

jika sudah kita check lagi web nya, berikut hasilnya

![screenshot_20260606_211949.png](Active%20Passive%20load%20balencer%20(Indonesia)/227caae7-be03-4067-acbf-d38227a5dcb4.png)

Hal ini masih bisa karena passive server pada ubuntu-serv4 mengambil alih jalurnya dari active server pada ubuntu-serv3

## Kesimpulan

Berdasarkan hasil tersebut web berhasil bertahan meskipun salah satu server mati, dan pembagian beban server juga di sebarkan ke web server lain. dengan ini kita dapat membangun sebuah web application yang bertahaan dari banyak gangguan seperti server down atau matinya salah satu server, tidak hanya itu, arsitektur active/passive load balance juga dapat di manfaatkan untuk memberikan layanan cloud computing yang dimana membutuhkan jaminan hidup 24 jam nonstop.
