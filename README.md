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

</div>

<br/>

<div align="center">

### 여러 사람이 함께 쓰는 서버에서,<br/>필요 이상의 권한은 한 사람의 실수로<br/>모두의 작업을 날릴 수 있습니다.

**최소 권한 원칙**에 따라<br/>
계정과 폴더 권한을 직접 설계하고,<br/>
막혔을 때 **왜 막혔는지**<br/>
명령어로 찾아낸 과정을 기록했습니다.

</div>

<br/>

<table>
<tr>
<td width="33%" align="center" valign="top">
<h3>👥</h3>
<b>계정과 그룹 설계</b><br/><br/>
팀원 <code>devuser</code>, 외부인 <code>guestuser</code>,<br/>팀 그룹 <code>devteam</code>을 만들고<br/>소속을 <code>id</code>로 검증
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
| ⭐ | 보너스 | 3개 계정 × 2개 폴더 접근 범위 표 | ✅ |

---

## 💡 권한, 이렇게 읽어요

<img src="assets/permission-bits.svg" alt="drwxrwx--- 권한 구조: 종류, 소유자, 그룹, 기타" width="100%"/>

<br/>

<img src="assets/check-flow.svg" alt="권한 검사 순서: 소유자, 그룹, 기타 중 처음 맞는 칸 하나만 검사" width="100%"/>

> 💬 **직접 확인한 것**<br/>
> 나는 소유자라서 소유자 칸만 검사되고,<br/>
> 그룹 칸과 기타 칸에 r이 있어도 소용없었다.<br/>
> (`chmod 262`, `226`은 거부 · `464`, `446`은 읽힘)

<details>
<summary><b>📖 파일과 폴더에서 rwx가 뜻하는 것 (대응표)</b></summary>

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
> **폴더의 w 권한**이 결정한다.<br/>
>
> 첫 번째 시도의 write-protected 질문은<br/>
> 확인만 했을 뿐 삭제를 막지는 않았다.

---

## 🛠️ 실험 2 · 같은 오류, 다른 원인

<img src="assets/denied-causes.svg" alt="읽기 거부, 실행 거부, 진입 거부의 오류 메시지와 원인, 확인 명령, 복구 명령" width="100%"/>

`namei -l`로 경로를 따라가면 **어디서 막혔는지** 한눈에 보여요.

```console
$ namei -l /srv/practice/box/inside.txt
f: /srv/practice/box/inside.txt
drwxr-xr-x root         root         /
drwxr-xr-x root         root         srv
drwxr-xr-x vomefall6468 vomefall6468 practice
drw------- vomefall6468 vomefall6468 box            ← 여기만 x가 없다
                                     inside.txt - Permission denied
```

> 💬 **내 점검 절차**<br/>
> Permission denied가 나오면<br/>
> ① `ls -l`로 파일 권한을 보고,<br/>
> ② 문제없으면 `ls -ld`나 `namei -l`로 위쪽 폴더를 본다.

---

## ⚙️ 실험 3 · 프로세스도 주인이 있다

<table>
<tr>
<td width="55%" valign="top">

```console
$ sleep 300 &
$ sudo sleep 300 &
$ ps -eo user:20,pid,comm | grep sleep
vomefall6468            12289 sleep
root                    12302 sleep
$ kill 12302
-bash: kill: (12302) - Operation not permitted
$ sudo kill 12302
[2]+  Terminated              sudo sleep 300
```

</td>
<td width="45%" valign="top">

**같은 `sleep`, 다른 주인**

프로그램은<br/>실행한 계정의 권한으로 동작해요.<br/>
그래서 root가 띄운 프로세스는<br/>일반 계정으로 끌 수 없었어요.

> 💬 내 작업 관리는 내가 하지만,<br/>
> 내가 할 수 없는 작업은<br/>
> 관리자 모드(sudo)로 진행한다.

</td>
</tr>
</table>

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

거부 메시지 원문은 👉 [bonus.md](docs/bonus.md)

---

## 🧩 시행착오에서 배운 것

<details>
<summary><b>실수 노트 펼쳐 보기</b></summary>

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

```
.
├── docs/
│   ├── checklist.md          # 산출물 1 · 계정과 권한 점검 체크리스트
│   ├── failure-recovery.md   # 산출물 2 · 권한 실패 3종 재현과 복구 기록
│   └── bonus.md              # 보너스 · 계정별 접근 범위 표
├── assets/                   # README 그림 (SVG)
└── README.md
```

<br/>

<img src="assets/footer.svg" alt="필요한 만큼만, 필요한 사람에게. 최소 권한 원칙" width="100%"/>

<div align="center">
<sub>명령어와 출력은 모두<br/>실제 실습 환경(Ubuntu 26.04 · WSL2)에서 직접 실행한 결과입니다.</sub>
</div>
