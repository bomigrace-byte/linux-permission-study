# 보너스: 계정별 접근 범위

요구사항 1과 3에서 만든 계정(vomefall6468, devuser, guestuser)과 디렉토리(/srv/practice 755, /srv/practice/shared 770)를 그대로 사용했다.

| 계정 | 디렉토리 | 목록 읽기 | 파일 만들기 | 진입 |
|---|---|---|---|---|
| 자기 계정 (vomefall6468) | /srv/practice | 됨 | 됨 | 됨 |
| 자기 계정 (vomefall6468) | /srv/practice/shared | 됨 | 됨 | 됨 |
| devuser | /srv/practice | 됨 | `touch: cannot touch '/srv/practice/bonus_dev.txt': Permission denied` | 됨 |
| devuser | /srv/practice/shared | 됨 | 됨 | 됨 |
| guestuser | /srv/practice | 됨 | `touch: cannot touch '/srv/practice/bonus_guest.txt': Permission denied` | 됨 |
| guestuser | /srv/practice/shared | `ls: cannot open directory '/srv/practice/shared': Permission denied` | `touch: setting times of '/srv/practice/shared/bonus_guest.txt': Permission denied` | `-bash: cd: /srv/practice/shared: Permission denied` |

## 실행 기록

### 자기 계정 (vomefall6468)

```
$ ls /srv/practice
bonus_vomefall6468.txt  box  read.txt  run.sh  shared
$ touch /srv/practice/bonus_me.txt
$ cd /srv/practice
$ ls /srv/practice
bonus_me.txt  bonus_vomefall6468.txt  box  read.txt  run.sh  shared
$ cd /srv/practice/shared
$ ls /srv/practice/shared
memo.txt
$ touch /srv/practice/shared/bonus_me.txt
$ cd /srv/practice/shared
$ ls /srv/practice/shared
bonus_me.txt  memo.txt
```

### devuser

```
devuser@DESKTOP-ATKAH7S:~$ cd /srv/practice
devuser@DESKTOP-ATKAH7S:/srv/practice$ ls /srv/practice
bonus_me.txt  bonus_vomefall6468.txt  box  read.txt  run.sh  shared
devuser@DESKTOP-ATKAH7S:/srv/practice$ touch /srv/practice/bonus_dev.txt
touch: cannot touch '/srv/practice/bonus_dev.txt': Permission denied
devuser@DESKTOP-ATKAH7S:/srv/practice$ cd /srv/practice/shared
devuser@DESKTOP-ATKAH7S:/srv/practice/shared$ ls /srv/practice/shared
bonus_me.txt  memo.txt
devuser@DESKTOP-ATKAH7S:/srv/practice/shared$ touch /srv/practice/shared/bonus_dev.txt
devuser@DESKTOP-ATKAH7S:/srv/practice/shared$ ls /srv/practice/shared
bonus_dev.txt  bonus_me.txt  memo.txt
```

### guestuser

```
guestuser@DESKTOP-ATKAH7S:~$ cd /srv/practice
guestuser@DESKTOP-ATKAH7S:/srv/practice$ ls /srv/practice
bonus_me.txt  bonus_vomefall6468.txt  box  read.txt  run.sh  shared
guestuser@DESKTOP-ATKAH7S:/srv/practice$ touch /srv/practice/bonus_guest.txt
touch: cannot touch '/srv/practice/bonus_guest.txt': Permission denied
guestuser@DESKTOP-ATKAH7S:/srv/practice$ cd /srv/practice/shared
-bash: cd: /srv/practice/shared: Permission denied
guestuser@DESKTOP-ATKAH7S:/srv/practice$ ls /srv/practice/shared
ls: cannot open directory '/srv/practice/shared': Permission denied
```

guestuser로 shared에 파일 만들기 시도:

```
$ su - guestuser
Password:
guestuser@DESKTOP-ATKAH7S:~$ whoami
guestuser
guestuser@DESKTOP-ATKAH7S:~$ cd /srv/practice
guestuser@DESKTOP-ATKAH7S:/srv/practice$ touch /srv/practice/shared/bonus_guest.txt
touch: setting times of '/srv/practice/shared/bonus_guest.txt': Permission denied
guestuser@DESKTOP-ATKAH7S:/srv/practice$ exit
logout
```

거부 뒤 파일이 정말 생기지 않았는지 devuser로 확인 (bonus_guest.txt 없음):

```
$ su - devuser
Password:
devuser@DESKTOP-ATKAH7S:~$ ls -l /srv/practice/shared
total 4
-rw-rw-r-- 1 devuser      devuser      0 Dec 14 11:52 bonus_dev.txt
-rw-r--r-- 1 vomefall6468 vomefall6468 0 Dec 14 11:48 bonus_me.txt
-rw-rw-r-- 1 devuser      devuser      3 Dec 13 02:56 memo.txt
devuser@DESKTOP-ATKAH7S:~$ exit
logout
```

## 같은 devuser인데 폴더마다 칸이 다른 이유

그룹 칸은 내가 속한 아무 그룹이 아니라, 그 폴더에 적힌 그룹 하나만 뜻한다. devuser는 devteam 소속이지만 `/srv/practice`의 그룹은 `vomefall6468`이라서 기타 칸으로 검사되고, `/srv/practice/shared`의 그룹은 `devteam`이라서 그룹 칸으로 검사된다.

```
$ ls -ld /srv/practice
drwxr-xr-x 2 vomefall6468 vomefall6468 4096 Dec 12 01:30 /srv/practice
                          ↑ 그룹: vomefall6468
$ ls -ld /srv/practice/shared
drwxrwx--- 2 vomefall6468 devteam 4096 Dec 13 02:53 /srv/practice/shared
                          ↑ 그룹: devteam
```

| 폴더 | 폴더에 적힌 그룹 | devuser가 그 그룹 소속? | devuser가 검사받는 칸 | 결과 |
|---|---|:---:|---|---|
| `/srv/practice` (755) | `vomefall6468` | ✗ | **기타** 칸 `r-x` | 목록 · 진입만, 파일 만들기 거부 |
| `/srv/practice/shared` (770) | `devteam` | ✓ | **그룹** 칸 `rwx` | 목록 · 진입 · 파일 만들기 모두 됨 |

## 정리 (내 말로 쓰기)

- /srv/practice(755): 소유자 vomefall6468은 소유자 칸이라 전부 접근-편집 가능했다. devuser와 guestuser는 둘 다 기타 칸이라서 접근-읽기만 가능했다(목록 읽기, 진입은 됨, 파일 만들기는 Permission denied).
- /srv/practice/shared(770): 소유자 vomefall6468은 전부 접근-편집 가능했다. devuser는 devteam 그룹 칸이라서 읽기-편집 가능했다. guestuser는 기타 칸(0)이라서 접근도 편집도 불가능했다.
