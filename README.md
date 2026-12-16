<div align="center">

<img src="assets/hero.svg" alt="아무나 내 문서를 삭제하지 못하게 하기: 리눅스 권한 실습" width="100%"/>

<br/><br/>

![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04_LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![WSL2](https://img.shields.io/badge/WSL2-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-Shell-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Git](https://img.shields.io/badge/Git-Version_Control-F05032?style=for-the-badge&logo=git&logoColor=white)

<br/>

<a href="docs/checklist.md"><img src="https://img.shields.io/badge/📋_점검_체크리스트-보기-2ea44f?style=for-the-badge" alt="점검 체크리스트"/></a>
<a href="docs/failure-recovery.md"><img src="https://img.shields.io/badge/🛠️_실패_재현과_복구-보기-E95420?style=for-the-badge" alt="실패 재현과 복구"/></a>
<a href="docs/bonus.md"><img src="https://img.shields.io/badge/⭐_보너스_접근_범위-보기-8957e5?style=for-the-badge" alt="보너스"/></a>
<a href="docs/my-words.md"><img src="https://img.shields.io/badge/🧠_내_말로_정리한_핵심-보기-1f6feb?style=for-the-badge" alt="내 말로 정리한 핵심"/></a>
<a href="docs/study-qa.md"><img src="https://img.shields.io/badge/🎤_동료평가_문답-보기-d29922?style=for-the-badge" alt="동료평가 문답"/></a>
<a href="https://bomigrace-byte.github.io/linux-permission-study/slides/"><img src="https://img.shields.io/badge/📽️_발표_슬라이드-보기-12172A?style=for-the-badge" alt="발표 슬라이드"/></a>

</div>

<div align="center">

<br/>

</div>

<div align="center">

### 여러 사람이 함께 쓰는 서버에서,<br/>필요 이상의 권한은 한 사람의 실수로<br/>모두의 작업을 날릴 수 있습니다.

**최소 권한 원칙**에 따라<br/>
계정과 폴더 권한을 직접 설계하고,<br/>
막혔을 때 **왜 막혔는지**<br/>
명령어로 찾아낸 과정을 기록했습니다.

</div>

<div align="center">

<br/>

</div>

<div align="center">

<table>
<tr>
<td width="33%" align="center" valign="top">
<h3>👥</h3>
<b>계정과 그룹 설계</b><br/><br/>
팀원 <code>devuser</code>, 외부인 <code>guestuser</code>,<br/>팀 그룹 <code>devteam</code>을 만들고<br/>소속을 <code>id</code>로 검증<br/><br/>새 팀원도 폴더 권한은 그대로,<br/>그룹 명단에 <b>한 줄로</b> 넣고 빼기
</td>
<td width="33%" align="center" valign="top">
<h3>🔍</h3>
<b>권한 오류 원인 판별</b><br/><br/>
같은 <code>Permission denied</code>를<br/><code>ls -l</code> · <code>ls -ld</code> · <code>namei -l</code>로<br/>파일 문제인지 폴더 문제인지 구분
</td>
<td width="33%" align="center" valign="top">
<h3>🛡️</h3>
<b>최소 권한 원칙</b><br/><br/>
평소엔 일반 계정으로,<br/>내 권한으로 안 되는 일에만<br/><code>sudo</code>를 그 명령 하나에만
</td>
</tr>
</table>

</div>

<div align="center">

## 📽️ 동료평가 발표 슬라이드

과제 목표 5개를 축으로 만든 13장짜리 발표 자료예요.<br/>
그림을 누르면 웹에서 바로 넘겨 볼 수 있어요 (← → 키 또는 화면 클릭).

<a href="https://bomigrace-byte.github.io/linux-permission-study/slides/"><img src="slides/cover.png" width="720" alt="발표 슬라이드 표지"/></a>

[🌐 웹으로 보기](https://bomigrace-byte.github.io/linux-permission-study/slides/) · [📄 PDF](slides/linux-permission-slides.pdf) · [📊 PPTX (발표자 노트 포함)](slides/linux-permission-slides.pptx)

</div>

<div align="center">

## 🎤 동료평가 문답 (스터디 자료)

권한의 핵심 개념 9개를 문답으로 정리했어요.<br/>과제 목표별 정리는 아래 펼치기에 있어요.<br/>
전체 자료 👉 [study-qa.md](docs/study-qa.md)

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

</div>

<details markdown="block">
<summary markdown="span"><b>🎯 과제 목표 5개 기준 정리 펼쳐 보기</b></summary>

### 목표 1. 계정을 만들고 전환한 뒤, 지금 실행하는 주체 확인

- 한 줄 답: `useradd`로 만들고 `passwd`로 비밀번호를 정한 뒤, `su -`로 바꾸고 `whoami`로 지금 누구인지 확인해요.
- 증거: `su - devuser` → `whoami` → `devuser` / `id devuser` → `groups=…,1003(devteam)` ([checklist.md](docs/checklist.md) 요구사항 1)
- 꼬리 질문 "프롬프트만 보면 되지 않아요?" → 프롬프트는 바뀌어 보일 뿐이고, 확실한 건 `whoami`예요. 소속 그룹까지 보려면 `id`를 써요.

### 목표 2. 파일과 폴더에서 rwx가 결정하는 것

- 한 줄 답: 파일은 읽기 · 내용 추가 · 실행이고, 폴더는 목록 읽기 · **안의 파일 삭제** · **들어가기**예요.
- 증거: 444 파일 삭제 실험(755·355는 삭제, 555·655는 거부) / `box` 600에서 `cd` 거부 (README 실험 1, [my-words.md](docs/my-words.md) Q1 · Q2)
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

</details>

<details markdown="block">
<summary markdown="span"><b>💡 막히지 않는 팁</b></summary>

- 숫자는 r=4, w=2, x=1을 더하고 소유자 · 그룹 · 기타 순서로 읽는다는 것만 기억하면 돼요.
- 모르는 질문이 나오면 "제 실험에서는 이랬습니다" 하고 README의 출력 블록을 가리키면 돼요. 모든 출력이 직접 실행한 거라서 가장 강한 근거예요.

</details>

<details markdown="block">
<summary markdown="span"><b>📚 명령어 사전 (원래 뜻과 함께)</b></summary>

이름이 낯선 명령어는 대부분 영어 줄임말이다. 원래 뜻을 알면 하는 일이 바로 보인다.

#### 계정과 그룹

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

#### 계정 바꾸기와 관리자 권한

| 명령 | 원래 뜻 | 하는 일 | 미션에서 쓴 예 |
|---|---|---|---|
| `su -` | switch user | 다른 계정으로 바꾸기. `-`는 새로 로그인한 것처럼 (집 폴더로 이동, 설정 새로) | `su - guestuser` |
| `exit` | exit | 바꾼 계정에서 원래 계정으로 돌아오기 | `exit` |
| `sudo` | superuser do | 이 명령 하나만 관리자(root) 권한으로 실행. 내 비밀번호를 넣음 | `sudo mkdir /srv/practice` |
| `sudo -u 계정` | as user | 이 명령 하나만 다른 계정으로 실행 | `sudo -u devuser2 ls /srv/practice/shared` |
| `sudo -v` | validate | 비밀번호를 미리 넣어 두기 | `sudo -v` |

#### 권한 보기와 바꾸기

| 명령 | 원래 뜻 | 하는 일 | 미션에서 쓴 예 |
|---|---|---|---|
| `ls -l` | list, long | 파일 목록을 권한 · 소유자 · 그룹까지 자세히 | `ls -l read.txt` |
| `ls -ld` | list, long, directory | 폴더 안이 아니라 **폴더 자체**의 권한 보기 | `ls -ld /srv/practice` |
| `namei -l` | name i(node) | 경로를 한 칸씩 따라가며 폴더마다 권한 보기 | `namei -l /srv/practice/box/inside.txt` |
| `chmod` | change mode | 권한 숫자 바꾸기 (`u+x`는 소유자(user)에게 x 추가) | `chmod 770 shared`, `chmod u+x run.sh` |
| `chown` | change owner | 소유자(와 그룹) 바꾸기 | `sudo chown vomefall6468:vomefall6468 /srv/practice` |
| `chgrp` | change group | 그룹만 바꾸기 | `sudo chgrp devteam /srv/practice/shared` |

#### 파일 다루기

| 명령 | 원래 뜻 | 하는 일 | 미션에서 쓴 예 |
|---|---|---|---|
| `mkdir` | make directory | 폴더 만들기 | `mkdir box` |
| `touch` | touch | 빈 파일 만들기 (있으면 시간만 갱신) | `touch memo2.txt` |
| `echo … >` | echo | 글자를 파일에 쓰기 (`>` 덮어쓰기, `>>` 덧붙이기) | `echo hi > memo.txt` |
| `cat` | concatenate | 파일 내용 보기 | `cat read.txt` |
| `rm -f` | remove, force | 파일 지우기. `-f`는 묻지 않고 | `rm -f test.txt` |
| `./파일` | 현재 폴더(.)의 파일 | 이 폴더에 있는 프로그램 실행 | `./run.sh` |
| `#!/bin/bash` | shebang | 이 파일을 bash로 실행하라는 첫 줄 표시 | run.sh 첫 줄 |

#### 프로세스와 결과 확인

| 명령 | 원래 뜻 | 하는 일 | 미션에서 쓴 예 |
|---|---|---|---|
| `sleep 300 &` | sleep | 300초 기다리는 프로세스. `&`는 뒤에서 돌리기 | `sleep 300 &` |
| `ps -eo` | process status | 프로세스 목록. `-e` 전부(every), `-o` 보여 줄 칸 지정(output) | `ps -eo user:20,pid,comm` |
| `grep` | global regular expression print | 출력에서 원하는 글자가 있는 줄만 고르기 | `grep sleep` (ps 결과 뒤에 붙여서) |
| `kill` | kill | 프로세스 끝내기 신호 보내기 | `kill 12302` |
| `echo $?` | 직전 종료 코드 | 바로 앞 명령의 결과 번호 (0 성공, 126 실행 권한 없음) | `echo $?` → `126` |
| `lsb_release -a` | Linux Standard Base | 리눅스 배포판 버전 보기 | `lsb_release -a` |

</details>


---

<div align="center">

<br/>

---

## 🗺️ 미션 로드맵

| | 단계 | 한 일 | |
|:---:|---|---|:---:|
| 1️⃣ | 계정과 그룹 | `devuser` · `guestuser` · `devteam` 생성, `su`로 계정 전환 | ✅ |
| 2️⃣ | 삭제 실험 | 읽기 전용(444) 파일을 폴더 권한만 바꿔 두 번 삭제 | ✅ |
| 3️⃣ | 공유 폴더 | `devteam`만 쓰는 `/srv/practice/shared` (770) | ✅ |
| 4️⃣ | 거부 재현과 복구 | 읽기 · 실행 · 진입 거부를 일부러 만들고 고치기 | ✅ |
| 5️⃣ | 프로세스 계정 | 내 `sleep`과 `sudo sleep`의 주인 비교 | ✅ |
| 6️⃣ | 체크리스트 | 항목 · 명령어 · 결과 3열 표로 정리 | ✅ |
| ➕ | 그룹 운영 효과 | 새 팀원을 그룹에 넣고 빼기만 해서 접근이 바뀌는지 확인 | ✅ |
| ⭐ | 보너스 | 3개 계정 × 2개 폴더 접근 범위 표 | ✅ |

---

## 🧠 내 말로 정리한 핵심

미션 중 받은 질문에 **직접 실험하고 내 말로 답한 것**만 모았어요.<br/>
근거 출력까지 함께 보려면 👉 [my-words.md](docs/my-words.md)

| | 질문 | 내 답 |
|:---:|---|---|
| Q1 | 444 파일이 왜 한 번은 지워지고 한 번은 안 지워졌나? | 파일을 지우는 건 폴더의 목록표를 고치는 것이므로, 파일 삭제 가능 여부는 파일 권한이 아니라 **폴더의 w와 x 권한**이 결정한다. |
| Q2 | rwx는 파일과 폴더에서 무엇을 정하나? | 파일은 읽기 · 내용 추가 · 실행, 폴더는 목록 읽기 · **안의 파일 삭제** · **폴더로 이동** |
| Q3 | guestuser는 왜 공유 폴더에 못 들어갔나? | 770 중 0에 해당되는 **기타 사용자**라서 막혔다. |
| Q4 | 같은 Permission denied, 원인은? | 하나는 **파일의 읽기 권한**이 없어서, 다른 하나는 **폴더의 실행 권한**이 없어서. |
| Q5 | 막히면 무엇부터 보나? | `ls -l`로 파일 권한을 보고, 문제없으면 `ls -ld`나 `namei -l`로 **위쪽 폴더**를 본다. |
| Q6 | 주인인데 왜 그룹 · 기타의 r이 소용없나? | 나는 소유자라서 **소유자 칸만** 검사되고, 그룹 칸과 기타 칸에 r이 있어도 소용없었다. |
| Q7 | sudo는 언제 쓰나? | 내 작업 관리는 내가 하지만, **내가 할 수 없는 작업만** 관리자 모드(sudo)로 진행한다. |
| Q8 | 계정마다 접근 범위가 왜 다른가? | (shared 770) devuser는 devteam **그룹 칸**이라서 읽기-편집 가능했다. guestuser는 **기타 칸**(0)이라서 접근도 편집도 불가능했다. |
| Q9 | 왜 그룹으로 관리하나? | 팀원이 늘어나도 그룹 없이는 폴더 권한을 계속 바꿔야 하지만, 그룹이 있으면 **그룹 명단만** 관리하면 된다. |

---

## 💡 권한, 이렇게 읽어요

<img src="assets/permission-bits.svg" alt="drwxrwx--- 권한 구조: 종류, 소유자, 그룹, 기타" width="100%"/>

<br/>

<img src="assets/check-flow.svg" alt="권한 검사 순서: 소유자, 그룹, 기타 중 처음 맞는 칸 하나만 검사" width="100%"/>

> 💬 **직접 확인한 것**<br/>
> 나는 소유자라서 소유자 칸만 검사되고,<br/>
> 그룹 칸과 기타 칸에 r이 있어도 소용없었다.<br/>
> (`chmod 262`, `226`은 거부 · `464`, `446`은 읽힘)

<details markdown="block">
<summary markdown="span"><b>📖 파일과 폴더에서 rwx가 뜻하는 것 (대응표)</b></summary>

<br/>

| 대상 | r | w | x | 실습 숫자 |
|---|---|---|---|:---:|
| 📄 파일 | 내용 읽기<br/>(`cat`) | 내용 추가<br/>(`echo >>`) | 파일 실행<br/>(`./run.sh`) | `444` |
| 📁 폴더 | 목록 읽기<br/>(`ls`) | 안의 파일 삭제<br/>= 목록 변경 (`rm`) | 폴더로 이동<br/>안의 파일 접근 (`cd`) | `555` |

</details>

---

## 🧪 실험 1 · 읽기 전용 파일은 왜 지워졌을까?

<img src="assets/delete-experiment.svg" alt="1차 시도 폴더 755에서는 삭제됨, 2차 시도 폴더 555에서는 Permission denied" width="100%"/>

> 💬 **내 설명**<br/>
> 두 번 다 파일 권한은 444로 같았다.<br/>
> 폴더가 755일 때는 파일이 지워졌고,<br/>
> 폴더를 555로 바꾼 뒤에는 rm이 Permission denied로 거부됐다.<br/>
> 차이는 디렉터리 소유자의 쓰기(w) 권한이 빠졌다는 점뿐이었다.<br/>
>
> **파일을 지우는 건 폴더의 목록표를 고치는 것**이므로,<br/>
> 파일 삭제 가능 여부는 파일 권한이 아니라<br/>
> **폴더의 권한(w와 x)**이 결정한다.<br/>
>
> 첫 번째 시도의 write-protected 질문은<br/>
> 확인만 했을 뿐 삭제를 막지는 않았다.

**🔁 보강 (피드백 후): w와 x는 둘 다 필요할까?** 파일은 444 그대로, 폴더 소유자 칸만 바꿔 다시 실험했어요.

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

> 💬 **내 설명 (보강)**<br/>
> 355는 소유자에게 쓰기(w)와 접근(x) 권한이 있어서 삭제할 수 있었다.<br/>
> 읽기(r)가 없어도 지워졌으니 r은 상관없다.<br/>
> 655는 읽기·쓰기 권한만 있고 접근(x) 권한이 없어서, 삭제하려고 폴더 안에 접근할 수 없었다.<br/>
> 555는 접근은 되지만 쓰기(w)가 없어서 거부됐다.<br/>
> 444는 폴더가 아니라 폴더 안 파일의 권한이라 상관없었다.<br/>
> 즉 파일 삭제는 그 파일이 든 폴더에 w와 x가 둘 다 있어야 가능하다.

---

## 🛠️ 실험 2 · 같은 오류, 다른 원인

<img src="assets/denied-causes.svg" alt="읽기 거부, 실행 거부, 진입 거부의 오류 메시지와 원인, 확인 명령, 복구 명령" width="100%"/>

`namei -l`로 경로를 따라가면 **어디서 막혔는지** 한눈에 보여요.

</div>

```console
$ namei -l /srv/practice/box/inside.txt
f: /srv/practice/box/inside.txt
drwxr-xr-x root         root         /
drwxr-xr-x root         root         srv
drwxr-xr-x vomefall6468 vomefall6468 practice
drw------- vomefall6468 vomefall6468 box            ← 여기만 x가 없다
                                     inside.txt - Permission denied
```

<div align="center">

> 💬 **내 점검 절차**<br/>
> Permission denied가 나오면<br/>
> ① `ls -l`로 파일 권한을 보고,<br/>
> ② 문제없으면 `ls -ld`나 `namei -l`로 위쪽 폴더를 본다.

---

## ⚙️ 실험 3 · 프로세스도 주인이 있다

</div>

<div align="center">

<table>
<tr>
<td width="55%" valign="top">
<pre><code>$ sleep 300 &amp;
$ sudo sleep 300 &amp;
$ ps -eo user:20,pid,comm | grep sleep
vomefall6468            12289 sleep
root                    12302 sleep
$ kill 12302
-bash: kill: (12302) - Operation not permitted
$ sudo kill 12302
[2]+  Terminated              sudo sleep 300</code></pre>
</td>
<td width="45%" valign="top">
<b>같은 <code>sleep</code>, 다른 주인</b><br/><br/>
프로그램은<br/>실행한 계정의 권한으로 동작해요.<br/>
그래서 root가 띄운 프로세스는<br/>일반 계정으로 끌 수 없었어요.
<blockquote>💬 내 작업 관리는 내가 하지만,<br/>
내가 할 수 없는 작업은<br/>
관리자 모드(sudo)로 진행한다.</blockquote>
</td>
</tr>
</table>

</div>

<div align="center">

---

## 👥 실험 4 · 왜 사람마다가 아니라 그룹으로 관리할까?

새 팀원 `devuser2`를 만들고,<br/>
**폴더 권한은 그대로 둔 채** 그룹에 넣고 빼기만 했어요.

</div>

```console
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

<div align="center">

| 상황 | 그룹 없이 | 그룹(devteam)으로 |
|---|---|---|
| 팀원 여러 명에게 쓰기 허용 | 주인은 1명뿐이라 기타 칸을 열어야 함 (777) → guestuser도 들어옴 | 그룹 칸만 열기 (770), 외부인은 기타 칸 0으로 막힘 |
| 새 팀원 합류 | 폴더 권한을 다시 `chmod` | `sudo usermod -aG devteam 이름` 한 줄 |
| 팀원 탈퇴 | 폴더 권한을 다시 `chmod` | `sudo gpasswd -d 이름 devteam` 한 줄 |
| 10명, 100명으로 증가 | 사람이 바뀔 때마다 폴더 권한 수정, 실수 위험 증가 | 폴더 권한 770 고정, 그룹 명단만 관리 |

> 💬 **내 정리**<br/>
> 그룹이 없으면 팀원 여러 명에게 쓰기를 주려면<br/>
> 기타 칸을 열어야 하고,<br/>
> 그러면 guestuser 같은 기타 사용자도 들어올 수 있다.<br/>
>
> 그룹이 있으면 새 팀원이 와도<br/>
> 폴더 권한은 770 그대로 두고,<br/>
> `usermod -aG` 명령 하나로 끝난다.<br/>
>
> 팀원이 10명, 100명으로 늘어나면<br/>
> 그룹 없이는 폴더 권한을 계속 바꿔야 하지만,<br/>
> 그룹이 있으면 **그룹 명단만** 관리하면 된다.

### 🔒 권한을 좁히면 불편하다 · 그래도 777이 아닌 이유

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

> 💬 **내 설명**<br/>
> **불편:** 권한을 좁히니 쓰고 만드는 게 불편했다. devuser는 팀원인데도 /srv/practice(755)에서는 기타 칸(r-x)이라 파일을 만들지 못했고(`touch: ... Permission denied`), 폴더를 555로 막았을 때는 소유자인 나도 내 파일을 지우지 못했다.<br/>
>
> **777로 열면:** 불편을 없애려고 777로 다 열어 두면 누구나 접근해서 무슨 짓을 할지 몰라 보안이 취약하다. 팀원이 아닌 guestuser도 파일을 만들고 지울 수 있게 된다.<br/>
>
> **그래서 지금 구조:** 나와 필요한 사람은 그룹(devteam)에 넣어서 권한을 주고, 필요 없는 사람은 접근을 막는다. 그래서 practice는 그대로 두고, 함께 쓸 곳만 770 공유 폴더(shared)로 따로 만들었다.

---

## ⭐ 보너스 · 계정별 접근 범위

<img src="assets/access-matrix.svg" alt="계정 3개와 폴더 2개의 목록 읽기, 파일 만들기, 진입 가능 여부" width="100%"/>

> 💬 **내 정리**
> **`/srv/practice` (755)**<br/>
> 소유자는 전부 접근-편집 가능했다.<br/>
> devuser와 guestuser는 둘 다 **기타 칸**이라서<br/>
> 접근-읽기만 가능했다.
>
> **`/srv/practice/shared` (770)**<br/>
> 소유자는 전부 가능했다.<br/>
> devuser는 devteam **그룹 칸**이라서 읽기-편집 가능했다.<br/>
> guestuser는 **기타 칸(0)** 이라서<br/>
> 접근도 편집도 불가능했다.

### 🔎 같은 devuser인데, 왜 폴더마다 칸이 다를까?

**그룹 칸은 "내가 속한 아무 그룹"이 아니라,<br/>그 폴더에 적힌 그룹 하나만** 뜻해요.<br/>
devuser는 devteam 소속이지만, `/srv/practice`의 그룹은 devteam이 아니에요.

</div>

```console
$ ls -ld /srv/practice
drwxr-xr-x 2 vomefall6468 vomefall6468 4096 Dec 12 01:30 /srv/practice
                          ↑ 그룹: vomefall6468
$ ls -ld /srv/practice/shared
drwxrwx--- 2 vomefall6468 devteam 4096 Dec 13 02:53 /srv/practice/shared
                          ↑ 그룹: devteam
```

<div align="center">

| 폴더 | 폴더에 적힌 그룹 | devuser가 그 그룹 소속? | devuser가 검사받는 칸 | 결과 |
|---|---|:---:|---|---|
| `/srv/practice` (755) | `vomefall6468` | ✗ | **기타** 칸 `r-x` | 목록 · 진입만, 파일 만들기 거부 |
| `/srv/practice/shared` (770) | `devteam` | ✓ | **그룹** 칸 `rwx` | 목록 · 진입 · 파일 만들기 모두 됨 |

> 숫자(755와 770)만 다른 게 아니라,<br/>
> **폴더에 적힌 그룹 이름**이 달라서 devuser가 받는 칸이 달라졌어요.<br/>
> shared의 그룹은 3단계에서 `sudo chgrp devteam`으로 바꿨어요.

거부 메시지 원문은 👉 [bonus.md](docs/bonus.md)

---

## 🧩 시행착오에서 배운 것

<details markdown="block">
<summary markdown="span"><b>실수 노트 펼쳐 보기</b></summary>

<br/>

| 실수 | 나온 메시지 | 배운 점 |
|---|---|---|
| `ls -l text.txt`<br/>(test를 text로 오타) | `No such file or directory` | 권한 문제가 아니라<br/>**경로 문제**일 수도 있다 |
| `touch spring /bonus...`<br/>(띄어쓰기) | `/`에 만들려다<br/>`Permission denied` | 띄어쓰기 하나로<br/>**인자가 두 개**가 된다 |
| `nnamei` | `did you mean: namei` | 셸이 비슷한 명령을 추천해 준다 |
| 윈도우에서 받은 파일을<br/>그대로 복사 | `*.md:Zone.Identifier`가<br/>커밋됨 | `git rm`으로 지우고<br/>다시 push |

</details>

---

## 🎓 배운 점

| | |
|:---:|---|
| 🛡️ | **최소 권한 원칙**<br/>내 권한으로 안 되는 일에만, 그 명령 하나에만 `sudo` |
| 📁 | 파일 삭제는 **파일이 아니라 폴더**의 w 권한이 결정한다 |
| 🔢 | 권한 검사는 소유자 → 그룹 → 기타 중<br/>**처음 맞는 칸 하나**에서 끝난다 |
| 🔍 | 같은 오류 메시지도<br/>`ls -l` · `ls -ld` · `namei -l`로 원인을 구분할 수 있다 |

---

## 📁 저장소 구조

</div>

```
.
├── docs/
│   ├── checklist.md          # 산출물 1 · 계정과 권한 점검 체크리스트
│   ├── failure-recovery.md   # 산출물 2 · 권한 실패 3종 재현과 복구 기록
│   ├── bonus.md              # 보너스 · 계정별 접근 범위 표
│   ├── my-words.md           # 내 말로 정리한 핵심 Q&A 9개
│   └── study-qa.md           # 동료평가 문답 (스터디 자료)
├── slides/                   # 동료평가 발표 슬라이드 (웹 · PDF · PPTX)
├── assets/                   # README 그림 (SVG)
└── README.md
```

<div align="center">

<br/>

<img src="assets/footer.svg" alt="필요한 만큼만, 필요한 사람에게. 최소 권한 원칙" width="100%"/>

</div>

<div align="center">
<sub>명령어와 출력은 모두<br/>실제 실습 환경(Ubuntu 26.04 · WSL2)에서 직접 실행한 결과입니다.</sub>
</div>
