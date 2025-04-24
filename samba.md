# samba

```bash
sudo apt-get install smbclient
smbclient -L [호스트 주소]
mkdir -p [mount할 디렉터리 명]
sudo mount -t cifs //[Samba 서버 IP 주소]/[공유 Section 명] [mount할 디렉터리] -o username=[Samba 서버 접근 ID] -o password=[Samba 서버 접근 ID의 Password]
sudo umount [mount한 디렉터리]
sudo vi /etc/fstab
```



```
# linux mount
- Linux 명령어 - 삼바(Samba) 서버 접속 클라이언트 - Linux [☞](https://server-talk.tistory.com/463)
- How do I use a credential file for CIFS in /etc/fstab? [☞](https://askubuntu.com/questions/1119819/how-do-i-use-a-credential-file-for-cifs-in-etc-fstab)
```



```bash
sudo apt-get -y install smbclient
sudo smbclient //192.168.0.109/share_user/ -U share_user
sudo smbclient //[IP]/[SAMBA 공유명]/ -U [사용자명]
sudo apt-get -y install cifs-utils
sudo mount -t cifs //[IP 또는 호스트]/[SAMBA 공유명] /[연결할 디렉토리] -o user=[사용자명], password=[패스워드]
sudo mount -t cifs //192.168.0.109/share_user /smb_server -o username=share_user,password=test1,vers=2.0
sudo mount -t cifs //opi5/public /media/owl -o username=andold,password=chlgnldud1.,vers=2.0
sudo mount -t cifs //opi5/public /media/owl -o username=andold,password=chlgnldud1.,vers=2.0,uid=andold,gid=andold,iocharset=utf8,file_mode=0777,dir_mode=0777,nofail

sudo vi /etc/fstab
//[URL]/[sharename] /media/[mountpoint] cifs vers=3.0,credentials=/home/[username]/.sharelogin,iocharset=utf8,file_mode=0777,dir_mode=0777,uid=[username],gid=[username],nofail 0 0
//opi5/public /media/owl cifs vers=3.0,credentials=/home/andold/.credentials,iocharset=utf8,file_mode=0777,dir_mode=0777,uid=andold,gid=andold,nofail 0 0

vi ~/.credentials
username=andold
password=c.*\.

sudo systemctl daemon-reload
```