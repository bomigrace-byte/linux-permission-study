# 동료평가 문답 자료 (스터디 자료)

1번은 실험 상황을 몰라도 읽히도록 개념 위주로, 2번은 과제 목표별로 내 실습 근거와 함께, 4번은 미션에서 쓴 명령어를 원래 뜻과 함께 정리했다.

## 1. 핵심 개념 9개

| 개념 질문 | 정리 |
|---|---|
| 파일 삭제는 어떤 권한이 결정하나요? | 파일을 지우는 건 **폴더의 목록을 바꾸는 일**이에요. 그래서 파일 권한이 아니라 그 파일이 든 **폴더의 w와 x**가 결정해요(w = 목록 고치기, x = 안으로 들어가 이름 찾기). 읽기 전용(444) 파일도 폴더에 w·x가 있으면 지워지고, 둘 중 하나만 빠져도(555, 655) 거부돼요. |
| 권한 세 칸(소유자 · 그룹 · 기타)은 각각 누구에게 적용되나요? | 소유자는 파일 주인 1명, 그룹은 **파일에 적힌 그룹의 구성원**, 기타는 둘 다 아닌 모든 사람이에요. 770이면 기타 칸이 0이라 외부인은 아무것도 못 해요. |
| 권한 검사는 어떤 순서로 하나요? | 소유자 → 그룹 → 기타 순서로 보다가 **처음 맞는 칸 하나**에서 끝나요. 그래서 주인은 소유자 칸에 r이 없으면(예: 262) 그룹 · 기타 칸에 r이 있어도 못 읽어요. |
| "그룹 칸"의 그룹은 어떤 그룹인가요? | 내가 속한 아무 그룹이 아니라 **그 파일 · 폴더에 적힌 그룹 하나**예요. 같은 사람도 폴더마다 적힌 그룹이 다르면 기타 칸으로 검사될 수 있어요. |
| 권한을 왜 그룹으로 관리하나요? | 주인은 1명뿐이라, 그룹 없이 여러 명에게 주려면 **기타 칸을 열어야** 하고 그러면 모두에게 열려요. 그룹을 쓰면 권한은 그대로 두고 **구성원 명단만** 관리하면 돼요. (최소 권한 원칙) |
| 같은 `Permission denied`인데 원인이 다를 수 있나요? | 네. **파일 자체 권한** 때문일 수도, **가는 길의 폴더 권한** 때문일 수도 있어요. `ls -l`로 파일을 보고, 문제없으면 `ls -ld`나 `namei -l`로 위쪽 폴더를 봐요. |
| 파일의 x와 폴더의 x는 어떻게 다른가요? | 파일의 x는 **프로그램으로 실행**, 폴더의 x는 **들어가서 안의 파일에 닿기**예요. 그래서 보통 파일은 644(x 없음), 폴더는 755(x 있음)를 써요. |
| 종료 코드 126은 무슨 뜻인가요? | 명령은 **찾았지만 실행 권한이 없어서** 실행하지 못했다는 뜻이에요. x 없는 스크립트를 `./`로 실행하면 `Permission denied`와 함께 나오고, x를 주면 0(성공)이 돼요. |
| 프로세스 권한과 sudo는 어떤 관계인가요? | 프로세스는 **실행한 계정의 권한**으로 움직여요. 일반 계정은 자기 프로세스만 끌 수 있고, root 프로세스는 sudo가 필요해요(`Operation not permitted`). sudo는 **내 권한으로 안 되는 일에만, 그 명령 하나에** 써요. |

## 2. 과제 목표 5개 기준 정리

### 목표 1. 계정을 만들고 전환한 뒤, 지금 실행하는 주체 확인

- 한 줄 답: `useradd`로 만들고 `passwd`로 비밀번호를 정한 뒤, `su -`로 바꾸고 `whoami`로 지금 누구인지 확인해요.
- 증거: `su - devuser` → `whoami` → `devuser` / `id devuser` → `groups=…,1003(devteam)` ([checklist.md](checklist.md) 요구사항 1)
- 꼬리 질문 "프롬프트만 보면 되지 않아요?" → 프롬프트는 바뀌어 보일 뿐이고, 확실한 건 `whoami`예요. 소속 그룹까지 보려면 `id`를 써요.

### 목표 2. 파일과 폴더에서 rwx가 결정하는 것

- 한 줄 답: 파일은 읽기 · 내용 추가 · 실행이고, 폴더는 목록 읽기 · **안의 파일 삭제** · **들어가기**예요.
- 증거: 444 파일 삭제 실험(755·355는 삭제, 555·655는 거부) / `box` 600에서 `cd` 거부 (README 실험 1, [my-words.md](my-words.md) Q1 · Q2)
- 꼬리 질문 "파일 삭제는 어느 권한이 정해요?" → 파일을 지우는 건 폴더의 목록표를 고치는 거라서 **폴더의 w와 x**가 정해요. r은 상관없어요(355도 삭제됨).

### 목표 3. 공유 폴더를 그룹만 쓰게 하고, 어느 자리가 거부를 만드는지

- 한 줄 답: shared를 `chgrp devteam` + `chmod 770`으로 만들었어요. guestuser는 770 중 0에 해당되는 **기타 칸**이라서 막혔어요.
- 증거: devuser는 `ls`, `echo >`, `cat` 성공 / guestuser는 `ls` · `cd` · `touch` 모두 `Permission denied` (README 보너스)
- 꼬리 질문
  - "devuser는 /srv/practice에서 왜 기타 칸이에요?" → 그 폴더의 그룹은 devteam이 아니라 vomefall6468이라서요. 그룹 칸은 **폴더에 적힌 그룹**만 뜻해요.
  - "왜 그룹으로 해요?" → 그룹이 없으면 기타 칸을 열어야 해서 외부인도 들어와요. 그룹이 있으면 폴더는 770 그대로 두고 명단만 관리하면 돼요. (README 실험 4)
  - "소유자인데 262면?" → 처음 맞는 칸 하나에서 검사가 끝나요. 소유자 칸에 r이 없으면 못 읽어요.

### 목표 4. 같은 거부 메시지, 다른 원인

- 한 줄 답: `cat read.txt`와 `cat box/inside.txt`는 둘 다 `Permission denied`였지만, 하나는 **파일의 읽기 권한**, 다른 하나는 **폴더의 실행 권한**이 없어서였어요.
- 증거: `ls -l read.txt` → `--w-------` / `namei -l`에서 `box` 줄만 `drw-------` (README 실험 2)
- 꼬리 질문 "어떻게 구분해요?" → `ls -l`로 파일을 보고, 문제없으면 `ls -ld`나 `namei -l`로 위쪽 폴더를 봐요.

### 목표 5. 프로세스 실행 계정을 확인하는 이유와 sudo 범위

- 한 줄 답: 프로세스는 **실행한 계정의 권한으로** 움직여요. 그래서 누가 실행했는지 봐야 그 프로세스가 무엇을 할 수 있는지 알 수 있어요.
- 증거: `ps -eo user:20,pid,comm` → 내 sleep은 `vomefall6468`, sudo sleep은 `root` / `kill 12302` → `Operation not permitted` / `sudo kill` → 종료 (README 실험 3)
- 꼬리 질문 "sudo는 언제 써요?" → 내 작업은 내 계정으로 하고, **내가 할 수 없는 일만, 그 명령 하나에만** sudo를 써요. 이번엔 /srv 폴더 만들기, 계정 · 그룹 만들기, chgrp, root 프로세스 kill에만 썼어요.

## 3. 막히지 않는 팁

- 숫자는 r=4, w=2, x=1을 더하고 소유자 · 그룹 · 기타 순서로 읽는다는 것만 기억하면 돼요.
- 모르는 질문이 나오면 "제 실험에서는 이랬습니다" 하고 README의 출력 블록을 가리키면 돼요. 모든 출력이 직접 실행한 거라서 가장 강한 근거예요.
## 4. 명령어 사전

이름이 낯선 명령어는 대부분 영어 줄임말이다. 원래 뜻을 알면 하는 일이 바로 보인다.

### 계정과 그룹

| 명령 | 원래 뜻 | 하는 일 | 미션에서 쓴 예 |
|---|---|---|---|
| `whoami` | who am I | 지금 명령을 실행하는 계정 이름 | `whoami` → `devuser` |
| `id` | identity | 계정 번호(uid), 기본 그룹(gid), 속한 그룹 전체 | `id devuser` |
| `groups` | groups | 내가 속한 그룹 목록 | `groups` → `vomefall6468 sudo …` |
| `useradd` | user add | 계정 만들기 (`-m` 집 폴더도 만들기, `-s` 쓸 셸 지정) | `sudo useradd -m -s /bin/bash devuser` |
| `passwd` | password | 계정 비밀번호 정하기 | `sudo passwd devuser` |
| `groupadd` | group add | 그룹 만들기 | `sudo groupadd devteam` |
| `usermod` | user modify | 계정 정보 바꾸기 (`-aG` 기존 그룹은 두고(append) 그룹(Group) 추가) | `sudo usermod -aG devteam devuser` |
| `gpasswd` | group password | 그룹 관리 도구 (`-d` 그룹에서 빼기(delete)) | `sudo gpasswd -d devuser2 devteam` |
| `userdel` | user delete | 계정 지우기 (`-r` 집 폴더까지(remove)) | `sudo userdel -r devuser2` |
| `groupdel` | group delete | 그룹 지우기 | `sudo groupdel bomiteam` |
| `getent` | get entries | 시스템 명단에서 항목 꺼내 보기 (`passwd` 계정, `group` 그룹) | `getent group devteam` |
| `chage` | change age | 비밀번호 기한 정보 (`-l` 목록 보기(list)) | `sudo chage -l guestuser` |

### 계정 바꾸기와 관리자 권한

| 명령 | 원래 뜻 | 하는 일 | 미션에서 쓴 예 |
|---|---|---|---|
| `su -` | switch user | 다른 계정으로 바꾸기. `-`는 새로 로그인한 것처럼 (집 폴더로 이동, 설정 새로) | `su - guestuser` |
| `exit` | exit | 바꾼 계정에서 원래 계정으로 돌아오기 | `exit` |
| `sudo` | superuser do | 이 명령 하나만 관리자(root) 권한으로 실행. 내 비밀번호를 넣음 | `sudo mkdir /srv/practice` |
| `sudo -u 계정` | as user | 이 명령 하나만 다른 계정으로 실행 | `sudo -u devuser2 ls /srv/practice/shared` |
| `sudo -v` | validate | 비밀번호를 미리 넣어 두기 | `sudo -v` |

### 권한 보기와 바꾸기

| 명령 | 원래 뜻 | 하는 일 | 미션에서 쓴 예 |
|---|---|---|---|
| `ls -l` | list, long | 파일 목록을 권한 · 소유자 · 그룹까지 자세히 | `ls -l read.txt` |
| `ls -ld` | list, long, directory | 폴더 안이 아니라 **폴더 자체**의 권한 보기 | `ls -ld /srv/practice` |
| `namei -l` | name i(node) | 경로를 한 칸씩 따라가며 폴더마다 권한 보기 | `namei -l /srv/practice/box/inside.txt` |
| `chmod` | change mode | 권한 숫자 바꾸기 (`u+x`는 소유자(user)에게 x 추가) | `chmod 770 shared`, `chmod u+x run.sh` |
| `chown` | change owner | 소유자(와 그룹) 바꾸기 | `sudo chown vomefall6468:vomefall6468 /srv/practice` |
| `chgrp` | change group | 그룹만 바꾸기 | `sudo chgrp devteam /srv/practice/shared` |

### 파일 다루기

| 명령 | 원래 뜻 | 하는 일 | 미션에서 쓴 예 |
|---|---|---|---|
| `mkdir` | make directory | 폴더 만들기 | `mkdir box` |
| `touch` | touch | 빈 파일 만들기 (있으면 시간만 갱신) | `touch memo2.txt` |
| `echo … >` | echo | 글자를 파일에 쓰기 (`>` 덮어쓰기, `>>` 덧붙이기) | `echo hi > memo.txt` |
| `cat` | concatenate | 파일 내용 보기 | `cat read.txt` |
| `rm -f` | remove, force | 파일 지우기. `-f`는 묻지 않고 | `rm -f test.txt` |
| `./파일` | 현재 폴더(.)의 파일 | 이 폴더에 있는 프로그램 실행 | `./run.sh` |
| `#!/bin/bash` | shebang | 이 파일을 bash로 실행하라는 첫 줄 표시 | run.sh 첫 줄 |

### 프로세스와 결과 확인

| 명령 | 원래 뜻 | 하는 일 | 미션에서 쓴 예 |
|---|---|---|---|
| `sleep 300 &` | sleep | 300초 기다리는 프로세스. `&`는 뒤에서 돌리기 | `sleep 300 &` |
| `ps -eo` | process status | 프로세스 목록. `-e` 전부(every), `-o` 보여 줄 칸 지정(output) | `ps -eo user:20,pid,comm` |
| `grep` | global regular expression print | 출력에서 원하는 글자가 있는 줄만 고르기 | `grep sleep` (ps 결과 뒤에 붙여서) |
| `kill` | kill | 프로세스 끝내기 신호 보내기 | `kill 12302` |
| `echo $?` | 직전 종료 코드 | 바로 앞 명령의 결과 번호 (0 성공, 126 실행 권한 없음) | `echo $?` → `126` |
| `lsb_release -a` | Linux Standard Base | 리눅스 배포판 버전 보기 | `lsb_release -a` |
