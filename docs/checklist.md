# 계정과 권한 점검 체크리스트

- 환경: Windows WSL2, Ubuntu 26.04.1 LTS
- 작업 계정: vomefall6468 (sudo 그룹 소속 일반 계정)
- 실습 디렉토리: /srv/practice

## 점검표

| 항목 | 확인 명령어 | 결과 |
|---|---|---|
| 작업 계정이 일반 계정인지 | `whoami`, `groups` | vomefall6468, sudo 그룹 소속 (root 아님) |
| 실습 디렉토리 소유자 | `ls -ld /srv/practice` | `drwxr-xr-x vomefall6468 vomefall6468` |
| devuser 그룹 소속 | `id devuser` | `groups=1004(devuser),1003(devteam)` → devteam 소속 |
| guestuser 생성 | `sudo useradd -m -s /bin/bash guestuser`, `sudo passwd guestuser` | `passwd: password updated successfully` |
| guestuser 그룹 소속 | `id guestuser` | `groups=1005(guestuser)` → devteam 미소속 |
| devteam 그룹 id와 구성원 | `getent group devteam` | `devteam:x:1003:devuser` → 그룹 id 1003, 구성원 devuser |
| 계정 전환 확인 | `su - devuser` 후 `whoami` | devuser |
| 계정 전환 확인 (그룹 밖) | `su - guestuser` 후 `whoami` | guestuser |
| 읽기 전용 파일 1차 삭제 (폴더 755) | `chmod 444 test.txt`, `rm test.txt`, `ls -l test.txt` | 삭제됨 (`No such file or directory`) |
| 읽기 전용 파일 2차 삭제 (폴더 555) | `chmod 555 /srv/practice`, `rm -f test.txt`, `ls -l test.txt` | `Permission denied`, 파일 남아 있음 |
| 폴더 쓰기 권한 복구 | `chmod 755 /srv/practice`, `ls -ld /srv/practice` | `drwxr-xr-x` |
| 공유 디렉토리 권한 | `ls -ld /srv/practice/shared` | `drwxrwx--- vomefall6468 devteam` (770) |
| 공유 디렉토리 devuser 접근 | `su - devuser` 후 `cd`, `echo hi > memo.txt`, `cat`, `ls -l` | 진입, 쓰기, 읽기, 목록 모두 성공 |
| 공유 디렉토리 guestuser 접근 | `su - guestuser` 후 `ls`, `cd`, `touch` | 세 가지 모두 `Permission denied` |
| 새 팀원 그룹 추가와 제거 | `usermod -aG devteam devuser2`, `gpasswd -d devuser2 devteam`, `sudo -u devuser2 ls` | 추가 직후 목록 보임, 제거 직후 `Permission denied` (폴더 권한 770 그대로) |
| 프로세스 실행 계정 | `ps -eo user:20,pid,comm \| grep sleep` | 내 sleep은 vomefall6468, sudo sleep은 root |
| root 프로세스 kill 시도 | `kill 12302` (sudo 없이) | `Operation not permitted` |

## 요구사항 1. 계정과 그룹 생성

### devteam 그룹과 devuser (그룹 안)

```
$ sudo groupadd devteam
$ sudo useradd -m -s /bin/bash devuser
$ sudo passwd devuser
New password:
Retype new password:
passwd: password updated successfully
$ sudo usermod -aG devteam devuser
$ id devuser
uid=1002(devuser) gid=1004(devuser) groups=1004(devuser),1003(devteam)
$ su - devuser
Password:
devuser@DESKTOP-ATKAH7S:~$ whoami
devuser
devuser@DESKTOP-ATKAH7S:~$ exit
logout
```

### guestuser (그룹 밖) 생성과 id 확인

처음 만든 guestuser는 생성 출력을 남기지 못해서, 2026-12-14에 지우고 같은 이름으로 다시 만들며 기록했다. guestuser는 거부만 당해 만든 파일이 없어서 다시 만들어도 실습 결과에 영향이 없다.

```
$ sudo userdel -r guestuser
userdel: guestuser mail spool (/var/mail/guestuser) not found
$ sudo useradd -m -s /bin/bash guestuser
$ sudo passwd guestuser
New password:
Retype new password:
passwd: password updated successfully
$ id guestuser
uid=1003(guestuser) gid=1005(guestuser) groups=1005(guestuser)
$ su - guestuser
Password:
(로그인 안내문 생략)
guestuser@DESKTOP-ATKAH7S:~$ whoami
guestuser
guestuser@DESKTOP-ATKAH7S:~$ ls /srv/practice/shared
ls: cannot open directory '/srv/practice/shared': Permission denied
guestuser@DESKTOP-ATKAH7S:~$ exit
logout
```

### devteam 그룹 id 확인

```
$ getent group devteam
devteam:x:1003:devuser
```

그룹 id는 1003이고, 구성원은 devuser 하나다. guestuser는 목록에 없다.

실습 디렉토리 준비:

```
$ sudo mkdir /srv/practice
$ sudo chown vomefall6468:vomefall6468 /srv/practice
$ ls -ld /srv/practice
drwxr-xr-x 2 vomefall6468 vomefall6468 4096 Dec 12 00:49 /srv/practice
```

## 요구사항 2. 읽기 전용 파일 삭제 실험

| 시도 | 결과 |
|---|---|
| 실습 디렉토리에 읽기 전용 파일을 만들고 삭제해 본다 | write-protected 확인 질문에 y 입력 후 삭제됨. `ls -l test.txt` → `No such file or directory` |
| 같은 이름의 읽기 전용 파일을 다시 만들고, 디렉토리의 쓰기 권한을 제거한 뒤 삭제해 본다 | `rm: cannot remove 'test.txt': Permission denied`. 파일이 그대로 남아 있음 |

첫 번째 시도 (폴더 755):

```
$ cd /srv/practice
$ echo hello > test.txt
$ chmod 444 test.txt
$ ls -l test.txt
-r--r--r-- 1 vomefall6468 vomefall6468 6 Dec 12 01:18 test.txt
$ rm test.txt
rm: remove write-protected regular file 'test.txt'? y
$ ls -l test.txt
ls: cannot access 'test.txt': No such file or directory
```

두 번째 시도 (폴더 555):

```
$ echo hello > test.txt
$ chmod 444 test.txt
$ chmod 555 /srv/practice
$ ls -ld /srv/practice
dr-xr-xr-x 2 vomefall6468 vomefall6468 4096 Dec 12 01:20 /srv/practice
$ rm -f test.txt
rm: cannot remove 'test.txt': Permission denied
$ ls -l test.txt
-r--r--r-- 1 vomefall6468 vomefall6468 6 Dec 12 01:20 test.txt
$ chmod 755 /srv/practice
$ ls -ld /srv/practice
drwxr-xr-x 2 vomefall6468 vomefall6468 4096 Dec 12 01:30 /srv/practice
```

### 두 시도의 결과가 달랐던 이유

두 번 다 파일 권한은 444로 같았다. 폴더가 755일 때는 파일이 지워졌고, 폴더를 555로 바꾼 뒤에는 rm이 Permission denied로 거부됐다. 차이는 디렉터리 소유자의 쓰기(w) 권한이 빠졌다는 점뿐이었다. 파일을 지우는 건 폴더의 목록표를 고치는 것이므로, 파일 삭제 가능 여부는 파일 권한이 아니라 폴더의 권한(w와 x)이 결정한다. 첫 번째 시도의 write-protected 질문은 확인만 했을 뿐 삭제를 막지는 않았다.

### 보강 (2026-12-16): 폴더의 w와 x가 둘 다 필요한지

```
vomefall6468@DESKTOP-ATKAH7S:/srv/practice$ mkdir deltest
# 파일은 매번 444, 폴더(deltest) 권한만 바꿔 rm -f → 확인은 폴더를 755로 되돌린 뒤 ls -l
== 755 ==
drwxr-xr-x 2 vomefall6468 vomefall6468 4096 Dec 16 23:01 deltest
total 0
== 355 ==
d-wxr-xr-x 2 vomefall6468 vomefall6468 4096 Dec 16 23:01 deltest
total 0
== 555 ==
dr-xr-xr-x 2 vomefall6468 vomefall6468 4096 Dec 16 23:01 deltest
rm: cannot remove 'deltest/t.txt': Permission denied
total 4
-r--r--r-- 1 vomefall6468 vomefall6468 6 Dec 16 23:01 t.txt
== 655 ==
drw-r-xr-x 2 vomefall6468 vomefall6468 4096 Dec 16 23:01 deltest
rm: cannot remove 'deltest/t.txt': Permission denied
total 4
-r--r--r-- 1 vomefall6468 vomefall6468 6 Dec 16 23:01 t.txt
```

| 폴더 | 소유자 칸 | 결과 |
|---|---|---|
| 755 | rwx | 삭제됨 |
| 355 | -wx | 삭제됨 (r 없어도) |
| 555 | r-x | 거부 (w 없음) |
| 655 | rw- | 거부 (x 없음) |

355는 소유자에게 쓰기(w)와 접근(x) 권한이 있어서 삭제할 수 있었다. 읽기(r)가 없어도 지워졌으니 r은 상관없다. 655는 읽기·쓰기 권한만 있고 접근(x) 권한이 없어서, 삭제하려고 폴더 안에 접근할 수 없었다. 555는 접근은 되지만 쓰기(w)가 없어서 거부됐다. 444는 폴더가 아니라 폴더 안 파일의 권한이라 상관없었다. 즉 파일 삭제는 그 파일이 든 폴더에 w와 x가 둘 다 있어야 가능하다.

### rwx 권한 대응표

| 대상 | r로 할 수 있던 것 | w로 할 수 있던 것 | x로 할 수 있던 것 | 숫자 표기 |
|---|---|---|---|---|
| 파일 | 내용 읽기 (`cat read.txt`) | 내용 추가 (`echo more >> read.txt`) | 파일 실행 (`./run.sh`) | 444 |
| 디렉토리 | 폴더 안 목록 읽기 (`ls`) | 안의 파일 삭제, 즉 폴더 목록 변경 (`rm`) | 폴더로 이동, 폴더 안 파일에 접근 (`cd box`, `cat box/inside.txt`) | 555 |

파일 w 확인:

```
$ chmod 444 read.txt
$ echo more >> read.txt
-bash: read.txt: Permission denied
$ chmod 644 read.txt
$ echo more >> read.txt
$ cat read.txt
secret
more
```

## 요구사항 3. 공유 디렉토리 그룹 경계

```
$ mkdir /srv/practice/shared
$ sudo chgrp devteam /srv/practice/shared
$ chmod 770 /srv/practice/shared
$ ls -ld /srv/practice/shared
drwxrwx--- 2 vomefall6468 devteam 4096 Dec 13 02:53 /srv/practice/shared
```

그룹 소속 계정(devuser) 접근 성공:

```
$ su - devuser
devuser@DESKTOP-ATKAH7S:~$ cd /srv/practice/shared
devuser@DESKTOP-ATKAH7S:/srv/practice/shared$ echo hi > memo.txt
devuser@DESKTOP-ATKAH7S:/srv/practice/shared$ cat memo.txt
hi
devuser@DESKTOP-ATKAH7S:/srv/practice/shared$ ls -l
total 4
-rw-rw-r-- 1 devuser devuser 3 Dec 13 02:56 memo.txt
devuser@DESKTOP-ATKAH7S:/srv/practice/shared$ exit
logout
```

그룹 밖 계정(guestuser) 접근 거부:

```
$ su - guestuser
guestuser@DESKTOP-ATKAH7S:~$ ls /srv/practice/shared
ls: cannot open directory '/srv/practice/shared': Permission denied
guestuser@DESKTOP-ATKAH7S:~$ cd /srv/practice/shared
-bash: cd: /srv/practice/shared: Permission denied
guestuser@DESKTOP-ATKAH7S:~$ touch /srv/practice/shared/memo2.txt
touch: setting times of '/srv/practice/shared/memo2.txt': Permission denied
guestuser@DESKTOP-ATKAH7S:~$ exit
logout
```

거부 뒤 파일이 생기지 않았는지 devuser로 확인:

```
$ su - devuser
devuser@DESKTOP-ATKAH7S:~$ ls -l /srv/practice/shared
total 4
-rw-rw-r-- 1 devuser devuser 3 Dec 13 02:56 memo.txt
```

### 어느 자리가 거부를 만들었나

guestuser는 770 중 0에 해당되는 기타 사용자라서 막혔다.

### 그룹으로 관리하는 이유: 계정이 늘어날 때

새 팀원 devuser2를 만들어, 폴더 권한은 그대로 둔 채 devteam에 넣고 빼기만 해 봤다.

```
$ sudo useradd -m -s /bin/bash devuser2
$ sudo usermod -aG devteam devuser2
$ id devuser2
uid=1003(devuser2) gid=1005(devuser2) groups=1005(devuser2),1003(devteam)
$ sudo -u devuser2 ls /srv/practice/shared
bonus_dev.txt  bonus_me.txt  memo.txt
$ sudo gpasswd -d devuser2 devteam
Removing user devuser2 from group devteam
$ id devuser2
uid=1003(devuser2) gid=1005(devuser2) groups=1005(devuser2)
$ sudo -u devuser2 ls /srv/practice/shared
ls: cannot open directory '/srv/practice/shared': Permission denied
```

그룹에 넣자마자 shared 목록이 보였고, 빼자마자 `Permission denied`로 막혔다. 그 사이 `/srv/practice/shared`의 권한(770)은 한 번도 바꾸지 않았다. (실험 뒤 `sudo userdel -r devuser2`로 정리)

| 상황 | 그룹 없이 | 그룹(devteam)으로 |
|---|---|---|
| 팀원 여러 명에게 쓰기 허용 | 주인은 1명뿐이라 기타 칸을 열어야 함 (777) → guestuser도 들어옴 | 그룹 칸만 열기 (770), 외부인은 기타 칸 0으로 막힘 |
| 새 팀원 합류 | 폴더 권한을 다시 `chmod` | `sudo usermod -aG devteam 이름` 한 줄 |
| 팀원 탈퇴 | 폴더 권한을 다시 `chmod` | `sudo gpasswd -d 이름 devteam` 한 줄 |
| 10명, 100명으로 증가 | 사람이 바뀔 때마다 폴더 권한 수정, 실수 위험 증가 | 폴더 권한 770 고정, 그룹 명단만 관리 |

- 그룹이 없으면 팀원 여러 명에게 쓰기를 주려면 기타 칸을 열어야 하고, 그러면 guestuser 같은 기타 사용자도 들어올 수 있다.
- 그룹이 있으면 새 팀원이 와도 폴더 권한은 770 그대로 두고, `usermod -aG` 명령 하나로 끝난다.
- 팀원이 10명, 100명으로 늘어나면 그룹 없이는 폴더 권한을 계속 바꿔야 하지만, 그룹이 있으면 그룹 명단만 관리하면 된다.

### 권한을 좁혔을 때의 불편과 대안 비교

실제로 겪은 불편 장면 (보너스 실습, 삭제 실험 2차):

```
devuser@DESKTOP-ATKAH7S:/srv/practice$ touch /srv/practice/bonus_dev.txt
touch: cannot touch '/srv/practice/bonus_dev.txt': Permission denied
```

```
vomefall6468$ chmod 555 /srv/practice
# (중간 ls -ld 생략)
vomefall6468$ rm -f test.txt
rm: cannot remove 'test.txt': Permission denied
```

| 선택 | devuser(팀원) | guestuser(외부) | 판단 |
|---|---|---|---|
| practice 755 그대로 | 못 만듦 (불편) | 못 만듦 | 안전하지만 팀 작업 불편 |
| practice 777로 열기 | 만들 수 있음 | **만들고 지울 수 있음** | 편하지만 위험 |
| shared 770 따로 (지금) | 만들 수 있음 | 막힘 | 필요한 곳만 필요한 사람에게 |

- **불편:** 권한을 좁히니 쓰고 만드는 게 불편했다. devuser는 팀원인데도 /srv/practice(755)에서는 기타 칸(r-x)이라 파일을 만들지 못했고(`touch: ... Permission denied`), 폴더를 555로 막았을 때는 소유자인 나도 내 파일을 지우지 못했다.
- **777로 열면:** 불편을 없애려고 777로 다 열어 두면 누구나 접근해서 무슨 짓을 할지 몰라 보안이 취약하다. 팀원이 아닌 guestuser도 파일을 만들고 지울 수 있게 된다.
- **그래서 지금 구조:** 나와 필요한 사람은 그룹(devteam)에 넣어서 권한을 주고, 필요 없는 사람은 접근을 막는다. 그래서 practice는 그대로 두고, 함께 쓸 곳만 770 공유 폴더(shared)로 따로 만들었다.

## 요구사항 5. 프로세스 실행 계정 확인

```
$ sleep 300 &
[1] 12289
$ sudo -v
$ sudo sleep 300 &
[2] 12298
$ ps -eo user:20,pid,comm | grep sleep
vomefall6468            12289 sleep
root                    12302 sleep
$ kill 12302
-bash: kill: (12302) - Operation not permitted
$ kill 12289
[1]-  Terminated              sleep 300
$ sudo kill 12302
[2]+  Terminated              sudo sleep 300
```

`sudo sleep 300 &`를 실행했을 때 화면의 `[2] 12298`은 sudo 자신의 번호이고, ps에 보이는 `12302`는 sudo가 root 권한으로 띄운 sleep의 번호다. 그래서 kill 대상은 12302다.

### 차이와 sudo 사용 범위

난 일반 계정인데 관리자인 root가 실행한 프로세스는 끌 수가 없다. sudo는 일시적으로 관리자 권한을 주기 때문에, sudo kill로는 root의 프로세스를 끌 수 있었다.

내 작업 관리는 내가 하지만, 내가 할 수 없는 작업은 관리자 모드(sudo)로 진행한다. 이번 미션에서 sudo를 쓴 곳은 /srv에 폴더 만들기와 chown, 계정과 그룹 만들기, chgrp devteam, root 프로세스 kill이다.
