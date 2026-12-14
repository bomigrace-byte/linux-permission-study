<div align="center">

# 🔐 아무나 내 문서를 삭제하지 못하게 하기

### 리눅스 사용자 · 그룹 · 권한 실습 기록

**누가 · 무엇을 · 어디까지** 할 수 있는지 직접 만들어 보고,<br/>
막혔을 때 **왜 막혔는지** 찾아낸 과정을 정리했습니다.

<br/>

![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04_LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![WSL2](https://img.shields.io/badge/WSL2-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-Shell-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Git](https://img.shields.io/badge/Git-Version_Control-F05032?style=for-the-badge&logo=git&logoColor=white)

![Requirements](https://img.shields.io/badge/요구사항-6%2F6_완료-2ea44f?style=flat-square)
![Bonus](https://img.shields.io/badge/보너스-완료-blueviolet?style=flat-square)

<br/>

[📋 점검 체크리스트](docs/checklist.md) &nbsp;·&nbsp; [🛠️ 실패 재현과 복구](docs/failure-recovery.md) &nbsp;·&nbsp; [⭐ 보너스: 계정별 접근 범위](docs/bonus.md)

</div>

<br/>

---

## 📌 목차

1. [한눈에 보기](#-한눈에-보기)
2. [실습 환경](#-실습-환경)
3. [핵심 개념](#-핵심-개념)
4. [실험 하이라이트](#-실험-하이라이트)
5. [계정별 접근 범위](#-계정별-접근-범위-보너스)
6. [시행착오에서 배운 것](#-시행착오에서-배운-것)
7. [배운 점](#-배운-점)
8. [저장소 구조](#-저장소-구조)

---

## 👀 한눈에 보기

> 여러 사람이 함께 쓰는 서버에서 **필요 이상의 권한**은 한 사람의 실수로 모두의 작업을 날릴 수 있습니다.<br/>
> 이 실습은 **최소 권한 원칙**에 따라 계정과 폴더 권한을 직접 설계하고, 권한 오류의 원인을 판별하는 연습입니다.

| 단계 | 한 일 | 결과 |
|:---:|---|:---:|
| 1 | 사용자 `devuser`, `guestuser`와 그룹 `devteam` 만들기 | ✅ |
| 2 | 읽기 전용(444) 파일을 두 번 삭제해 보고 결과 비교 | ✅ |
| 3 | `devteam`만 쓰는 공유 폴더 `/srv/practice/shared` (770) | ✅ |
| 4 | 읽기 · 실행 · 진입 거부를 일부러 만들고 복구 | ✅ |
| 5 | 내 계정 프로세스와 `sudo` 프로세스 비교 | ✅ |
| 6 | 점검 체크리스트 정리 | ✅ |
| ⭐ | 3개 계정 × 2개 폴더 접근 범위 표 | ✅ |

---

## 🖥️ 실습 환경

| 항목 | 내용 |
|---|---|
| OS | Ubuntu 26.04.1 LTS (Windows WSL2) |
| 작업 계정 | `vomefall6468` (sudo 가능한 일반 계정) |
| 실습 경로 | `/srv/practice` |
| 원칙 | 모든 작업은 일반 계정으로, 관리자 권한이 꼭 필요할 때만 `sudo` |

```
/srv/practice            drwxr-xr-x  vomefall6468 vomefall6468   (755)
├── shared/              drwxrwx---  vomefall6468 devteam        (770)
├── box/                 진입 거부 실험용 폴더
├── read.txt             읽기 거부 실험용 파일
└── run.sh               실행 거부 실험용 스크립트
```

| 계정 | 소속 그룹 | 역할 |
|---|---|---|
| `vomefall6468` | vomefall6468, sudo | 작업자 (폴더 소유자) |
| `devuser` | devuser, **devteam** | 팀원 |
| `guestuser` | guestuser | 팀 밖 사용자 |

---

## 💡 핵심 개념

### 1. 권한은 세 칸, 리눅스는 그중 **한 칸만** 본다

```
 -  rwx   r-x   r-x
 │  ───   ───   ───
 │  소유자  그룹   기타
 └ 종류 (d = 폴더, - = 파일)
```

```mermaid
flowchart LR
    A["접근 요청"] --> B{"소유자인가?"}
    B -- 예 --> C["소유자 칸만 검사"]
    B -- 아니오 --> D{"그룹 멤버인가?"}
    D -- 예 --> E["그룹 칸만 검사"]
    D -- 아니오 --> F["기타 칸 검사"]
```

> **직접 확인한 것:** `chmod 262 read.txt`처럼 그룹 칸에 r이 있어도, 나는 소유자라서 소유자 칸(`-w-`)만 검사되어 `Permission denied`가 났다.

### 2. 같은 r · w · x라도 파일과 폴더에서 뜻이 다르다

| 대상 | r | w | x | 실습 숫자 |
|---|---|---|---|:---:|
| 📄 파일 | 내용 읽기 (`cat`) | 내용 추가 (`echo >>`) | 파일 실행 (`./run.sh`) | `444` |
| 📁 폴더 | 목록 읽기 (`ls`) | 안의 파일 만들기 · 삭제 (`rm`) | 폴더로 이동 · 안의 파일 접근 (`cd`) | `555` |

### 3. 프로세스도 주인이 있다

프로그램은 **실행한 계정의 권한**으로 동작합니다. 같은 `sleep`이라도 내가 띄운 것과 `sudo`로 띄운 것은 주인이 다릅니다.

```
$ ps -eo user:20,pid,comm | grep sleep
vomefall6468            12289 sleep
root                    12302 sleep
$ kill 12302
-bash: kill: (12302) - Operation not permitted
```

---

## 🧪 실험 하이라이트

### ① 읽기 전용 파일인데 왜 한 번은 지워지고 한 번은 안 지워졌을까?

| 시도 | 파일 권한 | 폴더 권한 | 결과 |
|---|:---:|:---:|---|
| 1차 | `444` | `755` (w 있음) | ✅ 삭제됨 |
| 2차 | `444` | `555` (w 없음) | ❌ `rm: cannot remove 'test.txt': Permission denied` |

> 💬 **내 설명**<br/>
> 두 번 다 파일 권한은 444로 같았다. 폴더가 755일 때는 파일이 지워졌고, 폴더를 555로 바꾼 뒤에는 rm이 Permission denied로 거부됐다. 차이는 디렉터리 소유자의 쓰기(w) 권한이 빠졌다는 점뿐이었다. **파일을 지우는 건 폴더의 목록표를 고치는 것**이므로, 파일 삭제 가능 여부는 파일 권한이 아니라 폴더의 w 권한이 결정한다.

### ② 같은 `Permission denied`, 다른 원인

| 상황 | 오류 메시지 | 진짜 원인 | 찾아낸 명령어 | 복구 |
|---|---|---|---|---|
| 읽기 거부 | `cat: read.txt: Permission denied` | 파일에 r 없음 | `ls -l read.txt` | `chmod 644` |
| 실행 거부 | `-bash: ./run.sh: Permission denied` (종료 코드 126) | 파일에 x 없음 | `ls -l run.sh` | `chmod u+x` |
| 진입 거부 | `-bash: cd: box: Permission denied` | 폴더에 x 없음 | `ls -ld box`, `namei -l` | `chmod 755` |

`namei -l`로 경로를 따라가면 **어디서 막혔는지** 한눈에 보입니다.

```
$ namei -l /srv/practice/box/inside.txt
f: /srv/practice/box/inside.txt
drwxr-xr-x root         root         /
drwxr-xr-x root         root         srv
drwxr-xr-x vomefall6468 vomefall6468 practice
drw------- vomefall6468 vomefall6468 box            ← 여기만 x가 없다
                                     inside.txt - Permission denied
```

> 💬 **내 점검 절차**<br/>
> Permission denied가 나오면 `ls -l`로 파일 권한을 보고, 문제없으면 `ls -ld`나 `namei -l`로 위쪽 폴더를 본다.

### ③ 팀원만 들어올 수 있는 공유 폴더

```
$ ls -ld /srv/practice/shared
drwxrwx--- 2 vomefall6468 devteam 4096 Dec 13 02:53 /srv/practice/shared
```

| 계정 | 진입 | 쓰기 | 읽기 |
|---|:---:|:---:|:---:|
| `devuser` (devteam) | ✅ | ✅ | ✅ |
| `guestuser` | ❌ | ❌ | ❌ |

> 💬 guestuser는 770 중 0에 해당하는 기타 사용자라서 막혔다.

---

## ⭐ 계정별 접근 범위 (보너스)

| 계정 | 폴더 | 목록 읽기 | 파일 만들기 | 진입 |
|---|---|:---:|:---:|:---:|
| 🧑‍💻 vomefall6468 | `/srv/practice` | ✅ | ✅ | ✅ |
| 🧑‍💻 vomefall6468 | `/srv/practice/shared` | ✅ | ✅ | ✅ |
| 👩‍💼 devuser | `/srv/practice` | ✅ | ❌ | ✅ |
| 👩‍💼 devuser | `/srv/practice/shared` | ✅ | ✅ | ✅ |
| 👤 guestuser | `/srv/practice` | ✅ | ❌ | ✅ |
| 👤 guestuser | `/srv/practice/shared` | ❌ | ❌ | ❌ |

> 💬 **내 정리**
> - `/srv/practice`(755): 소유자는 전부 접근-편집 가능했다. devuser와 guestuser는 둘 다 **기타 칸**이라서 접근-읽기만 가능했다.
> - `/srv/practice/shared`(770): 소유자는 전부 가능했다. devuser는 devteam **그룹 칸**이라서 읽기-편집 가능했다. guestuser는 **기타 칸(0)** 이라서 접근도 편집도 불가능했다.

거부 메시지 원문은 [bonus.md](docs/bonus.md)에 있습니다.

---

## 🧩 시행착오에서 배운 것

<details>
<summary><b>펼쳐 보기</b></summary>

<br/>

| 실수 | 나온 메시지 | 배운 점 |
|---|---|---|
| `ls -l text.txt` (test를 text로 오타) | `No such file or directory` | 권한 문제가 아니라 **경로 문제**일 수도 있다. 메시지를 끝까지 읽기 |
| `touch spring /bonus...` (띄어쓰기) | `/`에 만들려다 `Permission denied` + `spring` 파일 생성 | 띄어쓰기 하나로 **인자가 두 개**가 된다 |
| `nnamei` | `Command 'nnamei' not found, did you mean: namei` | 셸이 비슷한 명령을 추천해 준다 |
| 윈도우에서 받은 파일을 그대로 복사 | `*.md:Zone.Identifier` 파일이 커밋됨 | `git rm`으로 지우고 다시 push |

</details>

---

## 🎓 배운 점

- **최소 권한 원칙**: 내 작업 관리는 내가 하지만, 내가 할 수 없는 작업만 관리자 모드(`sudo`)로 진행한다.
- 파일 삭제는 **파일이 아니라 폴더**의 w 권한이 결정한다.
- 권한 검사는 소유자 → 그룹 → 기타 중 **처음 맞는 칸 하나**에서 끝난다.
- 같은 오류 메시지라도 **확인 명령어**(`ls -l`, `ls -ld`, `namei -l`)로 원인을 구분할 수 있다.

---

## 📁 저장소 구조

```
.
├── docs/
│   ├── checklist.md          # 산출물 1: 계정과 권한 점검 체크리스트
│   ├── failure-recovery.md   # 산출물 2: 권한 실패 3종 재현과 복구 기록
│   └── bonus.md              # 보너스: 계정별 접근 범위 표
└── README.md
```

<div align="center">

<br/>

명령어와 출력은 모두 실제 실습 환경에서 직접 실행한 결과입니다.

</div>
