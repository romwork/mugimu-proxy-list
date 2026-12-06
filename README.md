# Daftar Proxy Mugimu

Repo ini tempat menaruh daftar IP proxy per region untuk Mugimu.

URL yang dipasang di Mugimu:

https://raw.githubusercontent.com/romwork/mugimu-proxy-list/main/proxies.txt

Format isi `proxies.txt`:

- Header region ditulis `[US]`, `[SG]`, `[JP]`, `[AU]`, `[CA]`, atau `[UK]`.
- Di bawah header, tulis satu proxy per baris.
- Baris `1.2.3.4:8080` dianggap proxy HTTP.
- Baris `socks5://5.6.7.8:1080` dianggap proxy SOCKS5.
- Baris diawali `#` adalah komentar dan tidak dibaca sebagai proxy.

Mugimu akan membaca daftar ini, mengecek proxy yang aktif, lalu hanya menampilkan region yang proxy-nya aktif.
