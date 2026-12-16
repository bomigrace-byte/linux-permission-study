# 권한 관련 실패 3종의 재현과 복구 기록

- 모든 시도는 일반 계정 vomefall6468로, /srv/practice 안에서 수행했다 (sudo 사용 안 함).

## 1. 읽기 거부

재현 → 원인 확인 → 복구:

```
$ cd /srv/practice
$ echo secret > read.txt
$ chmod 200 read.txt
$ cat read.txt
cat: read.txt: Permission denied
$ ls -l read.txt
--w------- 1 vomefall6468 vomefall6468 7 Dec 13 03:16 read.txt
$ chmod 644 read.txt
$ cat read.txt
secret
```

- 오류 메시지 원문: `cat: read.txt: Permission denied`
- 원인: 파일 소유자 칸에 r(읽기)이 없음 (`--w-------`)
- 복구 명령어: `chmod 644 read.txt`

## 2. 실행 거부

run.sh 내용:

```
$ cat run.sh
#!/bin/bash
whoami
```

재현 → 원인 확인 → 복구:

```
$ chmod 644 run.sh
$ ./run.sh
-bash: ./run.sh: Permission denied
$ echo $?
126
$ ls -l run.sh
-rw-r--r-- 1 vomefall6468 vomefall6468 19 Dec 13 03:22 run.sh
$ chmod u+x run.sh
$ ./run.sh
vomefall6468
$ echo $?
0
```

- 오류 메시지 원문: `-bash: ./run.sh: Permission denied`, 종료 코드 `126`
- 원인: 파일에 x(실행) 권한이 없음 (`-rw-r--r--`)
- 복구 명령어: `chmod u+x run.sh` (복구 후 종료 코드 `0`)

## 3. 디렉토리 진입 거부

재현 → 원인 확인 → 복구:

```
$ mkdir box
$ echo hi > box/inside.txt
$ chmod 600 box
$ cd box
-bash: cd: box: Permission denied
$ cat box/inside.txt
cat: box/inside.txt: Permission denied
$ ls -ld box
drw------- 2 vomefall6468 vomefall6468 4096 Dec 13 03:24 box
$ chmod 755 box
$ cd box
$ cat inside.txt
hi
$ cd ..
```

- 오류 메시지 원문: `-bash: cd: box: Permission denied`, `cat: box/inside.txt: Permission denied`
- 원인: 디렉토리에 x(진입) 권한이 없음 (`drw-------`)
- 복구 명령어: `chmod 755 box`

## 같은 오류 메시지의 원인 구분

`cat read.txt`와 `cat box/inside.txt`는 둘 다 `Permission denied`였지만 원인이 달랐다. 하나는 파일의 읽기 권한이 없어서, 다른 하나는 폴더의 실행 권한이 없어서다.

확인 명령어:

- `ls -l read.txt` → 파일 권한 확인 (`--w-------`, r 없음)
- `ls -ld box` → 폴더 권한 확인 (`drw-------`, x 없음)
- `namei -l` → 경로의 폴더마다 권한을 한 번에 확인

거부 상태(box 600)에서 namei로 확인한 결과, box 줄에서만 x가 빠져 있고 그 아래 inside.txt에서 멈췄다:

```
$ chmod 600 box
$ namei -l /srv/practice/box/inside.txt
f: /srv/practice/box/inside.txt
drwxr-xr-x root         root         /
drwxr-xr-x root         root         srv
drwxr-xr-x vomefall6468 vomefall6468 practice
drw------- vomefall6468 vomefall6468 box
                                     inside.txt - Permission denied
$ chmod 755 box
```

### 점검 절차

Permission denied가 나오면 ls -l로 파일 권한을 보고, 문제없으면 ls -ld나 namei -l로 위쪽 폴더를 본다.

번호 순서로 정리하면 (같은 `Permission denied`라도 이 순서로 원인을 좁힌다):

1. **누가 실행했나 확인** · `whoami`, `id` → 어떤 계정이고 어떤 그룹에 속했는지
2. **그 계정이 어느 칸인지 보고 그 칸의 rwx 확인** · `ls -l 파일` → 소유자? 그룹? 기타? (처음 맞는 칸 하나만 적용)
3. **파일 칸에 문제없으면 위쪽 폴더 확인** · `namei -l 경로` → x가 빠진 폴더 찾기

| 단계 | 명령 | 이 미션에서 찾은 원인 |
|---|---|---|
| 1 | `id devuser`, `id guestuser` | guestuser는 devteam이 아님 → shared(770)에서 기타 칸 0 |
| 2 | `ls -l read.txt` | 읽기 거부: 파일 소유자 칸에 r 없음 (`chmod 200`) |
| 3 | `namei -l /srv/practice/box/inside.txt` | 진입 거부: box 줄만 `drw-------` (x 없음) |

### 권한 검사는 처음 맞는 부류 하나에서 끝남

read.txt 권한을 바꿔 가며 소유자 계정으로 읽어 본 결과:

```
$ chmod 222 read.txt
$ cat read.txt
cat: read.txt: Permission denied
$ chmod 622 read.txt
$ cat read.txt
secret
$ chmod 252 read.txt
$ cat read.txt
cat: read.txt: Permission denied
$ chmod 262 read.txt
$ cat read.txt
cat: read.txt: Permission denied
$ chmod 226 read.txt
$ cat read.txt
cat: read.txt: Permission denied
$ chmod 464 read.txt
$ cat read.txt
secret
$ chmod 446 read.txt
$ cat read.txt
secret
```

나는 소유자라서 소유자 칸만 검사되고, 그룹 칸과 기타 칸에 r이 있어도 소용없었다.
