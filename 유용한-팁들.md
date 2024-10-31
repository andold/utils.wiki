# 데이터베이스 선정
- DB-Engines Ranking - Trend Popularity [☞](https://db-engines.com/en/ranking_trend)

# postgresql 다운로드 설치
- Linux downloads (Debian) [☞](https://www.postgresql.org/download/linux/debian/)

# Network Usage Monitoring in Linux using Java 
- /proc/net/dev [☞](https://stackoverflow.com/questions/10471767/network-usage-monitoring-in-linux-using-java)
```
$ cat /proc/net/dev
Inter-|   Receive                                                |  Transmit
 face |bytes    packets errs drop fifo frame compressed multicast|bytes    packets errs drop fifo colls carrier compressed
    lo: 3017492    4738    0    0    0     0          0         0  3017492    4738    0    0    0     0       0          0
enP4p65s0:       0       0    0    0    0     0          0         0        0       0    0    0    0     0       0          0
 wlan0: 22635732   24449    0   66    0     0          0         0  2728218   15482    0    0    0     0       0          0
```

# Compatibility Matrix
- gradle java [☞](https://docs.gradle.org/current/userguide/compatibility.html)
  - java(18) gradle(7.5)
- lombok java [☞](https://jinseobbae.github.io/java/2023/02/27/lombok-version-compatibility.html)
  - java(18) lombok(1.18.24)

# 데비안 한글전환키 설정
- xkb 로 Linux 한영(한글/영어) 한자 전환키 설정 [☞](https://www.lesstif.com/lpt/xkb-linux-118096069.html)

# 설명서
- 슈퍼히어로 GK-K530 레인보우 게이밍 기계식 키보드 [☞](https://g-clicker.com/product/%EC%A7%80%ED%81%B4%EB%A6%AD%EC%BB%A4-%EC%8A%88%ED%8D%BC%ED%9E%88%EC%96%B4%EB%A1%9C-gk-k530-%EB%A0%88%EC%9D%B8%EB%B3%B4%EC%9A%B0-%EA%B2%8C%EC%9D%B4%EB%B0%8D-%EA%B8%B0%EA%B3%84%EC%8B%9D-%ED%82%A4%EB%B3%B4%EB%93%9C/231/category/78/display/1/)

# Link to Other
- 공개키 linux 여러개 github [☞](https://github.com/andold/stock/wiki/%EA%B3%B5%EA%B0%9C%ED%82%A4-linux-%EC%97%AC%EB%9F%AC%EA%B0%9C)

# 삼바 설치 설정
- 참조) 삼바 서버 설정 (Debian Stretch Samba Server) [☞](https://notme.tistory.com/55)
- 참조) 리눅스(Linux) 삼바(Samba) 설치, 설정 및 사용법, 연결 방법 [☞](https://minddoodle.tistory.com/entry/%EB%A6%AC%EB%88%85%EC%8A%A4Linux-%EC%82%BC%EB%B0%94samba-%EC%84%A4%EC%A0%95)
```
sudo apt-get install samba
sudo adduser [공유할 계정]
sudo smbpasswd -a [공유할 계정]
sudo vi /etc/samba/smb.conf
sudo service smbd restart
sudo smbstatus
$ sudo ufw allow 139/tcp
$ sudo ufw allow 445/tcp
$ sudo ufw allow 137/udp
$ sudo ufw allow 138/udp


sudo apt-get install smbclient
smbclient -L [호스트 주소]
mkdir -p [mount할 디렉터리 명]
sudo mount -t cifs //[Samba 서버 IP 주소]/[공유 Section 명] [mount할 디렉터리] -o username=[Samba 서버 접근 ID] -o password=[Samba 서버 접근 ID의 Password]
sudo umount [mount한 디렉터리]
sudo vi /etc/fstab
```

# linux mount
- Linux 명령어 - 삼바(Samba) 서버 접속 클라이언트 - Linux [☞](https://server-talk.tistory.com/463)
- How do I use a credential file for CIFS in /etc/fstab? [☞](https://askubuntu.com/questions/1119819/how-do-i-use-a-credential-file-for-cifs-in-etc-fstab)
```
apt-get -y install smbclient
smbclient //192.168.0.109/share_user/ -U share_user
smbclient //[IP]/[SAMBA 공유명]/ -U [사용자명]
apt-get -y install cifs-utils
mount -t cifs //[IP 또는 호스트]/[SAMBA 공유명] /[연결할 디렉토리] -o user=[사용자명], password=[패스워드]
mount -t cifs //192.168.0.109/share_user /smb_server -o username=share_user,password=test1,vers=2.0

sudo vi /etc/fstab
//[URL]/[sharename] /media/[mountpoint] cifs vers=3.0,credentials=/home/[username]/.sharelogin,iocharset=utf8,file_mode=0777,dir_mode=0777,uid=[username],gid=[username],nofail 0 0

vi ~/.sharelogin
username=[username]
password=[password]
```