# 보너스: 계정별 접근 범위

요구사항 1과 3에서 만든 계정(vomefall6468, devuser, guestuser)과 디렉토리(/srv/practice 755, /srv/practice/shared 770)를 그대로 사용했다.

| 계정 | 디렉토리 | 목록 읽기 | 파일 만들기 | 진입 |
|---|---|---|---|---|
| 자기 계정 (vomefall6468) | /srv/practice | 됨 | 됨 | 됨 |
| 자기 계정 (vomefall6468) | /srv/practice/shared | 됨 | 됨 | 됨 |
| devuser | /srv/practice | 됨 | `touch: cannot touch '/srv/practice/bonus_dev.txt': Permission denied` | 됨 |
| devuser | /srv/practice/shared | 됨 | 됨 | 됨 |
| guestuser | /srv/practice | 됨 | `touch: cannot touch '/srv/practice/bonus_guest.txt': Permission denied` | 됨 |
| guestuser | /srv/practice/shared | `ls: cannot open directory '/srv/practice/shared': Permission denied` | `touch: setting times of '/srv/practice/shared/memo2.txt': Permission denied` | `-bash: cd: /srv/practice/shared: Permission denied` |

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

shared 파일 만들기는 요구사항 3 실습 때 guestuser로 시도한 기록:

```
guestuser@DESKTOP-ATKAH7S:~$ touch /srv/practice/shared/memo2.txt
touch: setting times of '/srv/practice/shared/memo2.txt': Permission denied
```

## 정리 (내 말로 쓰기)

- /srv/practice(755): 소유자 vomefall6468은 소유자 칸이라 전부 접근-편집 가능했다. devuser와 guestuser는 둘 다 기타 칸이라서 접근-읽기만 가능했다(목록 읽기, 진입은 됨, 파일 만들기는 Permission denied).
- /srv/practice/shared(770): 소유자 vomefall6468은 전부 접근-편집 가능했다. devuser는 devteam 그룹 칸이라서 읽기-편집 가능했다. guestuser는 기타 칸(0)이라서 접근도 편집도 불가능했다.
