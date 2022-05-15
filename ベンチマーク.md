環境: ワカモレ
```
ベンチマーク1
// curl
time curl -o from_curl https://mirror.internet.asn.au/pub/ubuntu/releases/21.10/ubuntu-21.10-desktop-amd64.iso -k
curl -o from_curl  -k  5.31s user 11.51s system 4% cpu 5:56.16 total
// 本家pget
time ../../go/bin/pget -p 4  https://mirror.internet.asn.au/pub/ubuntu/releases/21.10/ubuntu-21.10-desktop-amd64.iso 
../../go/bin/pget -p 4  3.88s user 10.08s system 10% cpu 2:14.11 total
// 自作pget
time./download https://mirror.internet.asn.au/pub/ubuntu/releases/21.10/ubuntu-21.10-desktop-amd64.iso
./download   3.53s user 9.38s system 8% cpu 2:28.87 total

ベンチマーク2
// curl
time curl -o from_curl https://releases.ubuntu.com/focal/ubuntu-20.04.4-live-server-amd64.iso -k               
curl -o from_curl  -k  2.17s user 4.35s system 5% cpu 1:55.77 total
// 本家pget
time ../../go/bin/pget -p 4 https://releases.ubuntu.com/focal/ubuntu-20.04.4-live-server-amd64.iso             
../../go/bin/pget -p 4   1.49s user 3.54s system 11% cpu 44.356 total
// 自作pget
time ./download https://releases.ubuntu.com/focal/ubuntu-20.04.4-live-server-amd64.iso
./download   1.54s user 3.63s system 11% cpu 45.569 total

ベンチマーク3
// curl
time curl -o from_curl https://ftp.riken.jp/Linux/ubuntu-releases/22.04/ubuntu-22.04-live-server-amd64.iso -k
curl -o from_curl  -k  1.26s user 2.45s system 27% cpu 13.712 total
// 本家pget                                                                                   
time ../../go/bin/pget -p 4  https://ftp.riken.jp/Linux/ubuntu-releases/22.04/ubuntu-22.04-live-server-amd64.iso
../../go/bin/pget -p 4   0.82s user 2.45s system 21% cpu 14.970 total
// 自作pget
c1r23s4% time ./download https://ftp.riken.jp/Linux/ubuntu-releases/22.04/ubuntu-22.04-live-server-amd64.iso
./download   0.84s user 2.64s system 20% cpu 16.693 total
```