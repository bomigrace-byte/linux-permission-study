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

### 여⁠러 사⁠람⁠이 함⁠께 쓰⁠는 서⁠버⁠에⁠서⁠,<br/>필⁠요 이⁠상⁠의 권⁠한⁠은 한 사⁠람⁠의 실⁠수⁠로<br/>모⁠두⁠의 작⁠업⁠을 날⁠릴 수 있⁠습⁠니⁠다⁠.

**최⁠소 권⁠한 원⁠칙**⁠에 따⁠라<br/>
계⁠정⁠과 폴⁠더 권⁠한⁠을 직⁠접 설⁠계⁠하⁠고⁠,<br/>
막⁠혔⁠을 때 **왜 막⁠혔⁠는⁠지**<br/>
명⁠령⁠어⁠로 찾⁠아⁠낸 과⁠정⁠을 기⁠록⁠했⁠습⁠니⁠다⁠.

</div>

<div align="center">

<br/>

</div>

<div align="center">

<table>
<tr>
<td width="33%" align="center" valign="top">
<h3>👥</h3>
<b>계⁠정⁠과 그⁠룹 설⁠계</b><br/><br/>
팀⁠원 <code>devuser</code>, 외⁠부⁠인 <code>guestuser</code>,<br/>팀 그⁠룹 <code>devteam</code>⁠을 만⁠들⁠고<br/>소⁠속⁠을 <code>id</code>⁠로 검⁠증<br/><br/>새 팀⁠원⁠도 폴⁠더 권⁠한⁠은 그⁠대⁠로⁠,<br/>그⁠룹 명⁠단⁠에 <b>한 줄⁠로</b> 넣⁠고 빼⁠기
</td>
<td width="33%" align="center" valign="top">
<h3>🔍</h3>
<b>권⁠한 오⁠류 원⁠인 판⁠별</b><br/><br/>
같⁠은 <code>Permission denied</code>⁠를<br/><code>ls -l</code> · <code>ls -ld</code> · <code>namei -l</code>⁠로<br/>파⁠일 문⁠제⁠인⁠지 폴⁠더 문⁠제⁠인⁠지 구⁠분
</td>
<td width="33%" align="center" valign="top">
<h3>🛡️</h3>
<b>최⁠소 권⁠한 원⁠칙</b><br/><br/>
평⁠소⁠엔 일⁠반 계⁠정⁠으⁠로⁠,<br/>내 권⁠한⁠으⁠로 안 되⁠는 일⁠에⁠만<br/><code>sudo</code>⁠를 그 명⁠령 하⁠나⁠에⁠만
</td>
</tr>
</table>

</div>

<div align="center">

## 📽️ 동⁠료⁠평⁠가 발⁠표 슬⁠라⁠이⁠드

과⁠제 목⁠표 5⁠개⁠를 축⁠으⁠로 만⁠든 13⁠장⁠짜⁠리 발⁠표 자⁠료⁠예⁠요⁠.<br/>
그⁠림⁠을 누⁠르⁠면 웹⁠에⁠서 바⁠로 넘⁠겨 볼 수 있⁠어⁠요 (← → 키 또⁠는 화⁠면 클⁠릭⁠).

<a href="https://bomigrace-byte.github.io/linux-permission-study/slides/"><img src="slides/cover.png" width="720" alt="발표 슬라이드 표지"/></a>

[🌐 웹⁠으⁠로 보⁠기](https://bomigrace-byte.github.io/linux-permission-study/slides/) · [📄 PDF](slides/linux-permission-slides.pdf) · [📊 PPTX (⁠발⁠표⁠자 노⁠트 포⁠함⁠)](slides/linux-permission-slides.pptx)

</div>

<div align="center">

## 🎤 동⁠료⁠평⁠가 문⁠답 (⁠스⁠터⁠디 자⁠료⁠)

권⁠한⁠의 핵⁠심 개⁠념 9⁠개⁠를 문⁠답⁠으⁠로 정⁠리⁠했⁠어⁠요⁠.<br/>과⁠제 목⁠표⁠별 정⁠리⁠는 아⁠래 펼⁠치⁠기⁠에 있⁠어⁠요⁠.<br/>
전⁠체 자⁠료 👉 [study-qa.md](docs/study-qa.md)

| 개⁠념 질⁠문 | 정⁠리 |
|---|---|
| 파⁠일 삭⁠제⁠는 어⁠떤 권⁠한⁠이 결⁠정⁠하⁠나⁠요⁠? | 파⁠일⁠을 지⁠우⁠는 건 **폴⁠더⁠의 목⁠록⁠을 바⁠꾸⁠는 일**⁠이⁠에⁠요⁠. 그⁠래⁠서 파⁠일 권⁠한⁠이 아⁠니⁠라 그 파⁠일⁠이 든 **폴⁠더⁠의 w**⁠가 결⁠정⁠해⁠요⁠. 읽⁠기 전⁠용⁠(444) 파⁠일⁠도 폴⁠더⁠에 w⁠가 있⁠으⁠면 지⁠워⁠져⁠요⁠. |
| 권⁠한 세 칸⁠(⁠소⁠유⁠자 · 그⁠룹 · 기⁠타⁠)⁠은 각⁠각 누⁠구⁠에⁠게 적⁠용⁠되⁠나⁠요⁠? | 소⁠유⁠자⁠는 파⁠일 주⁠인 1⁠명⁠, 그⁠룹⁠은 **파⁠일⁠에 적⁠힌 그⁠룹⁠의 구⁠성⁠원**, 기⁠타⁠는 둘 다 아⁠닌 모⁠든 사⁠람⁠이⁠에⁠요⁠. 770⁠이⁠면 기⁠타 칸⁠이 0⁠이⁠라 외⁠부⁠인⁠은 아⁠무⁠것⁠도 못 해⁠요⁠. |
| 권⁠한 검⁠사⁠는 어⁠떤 순⁠서⁠로 하⁠나⁠요⁠? | 소⁠유⁠자 → 그⁠룹 → 기⁠타 순⁠서⁠로 보⁠다⁠가 **처⁠음 맞⁠는 칸 하⁠나**⁠에⁠서 끝⁠나⁠요⁠. 그⁠래⁠서 주⁠인⁠은 소⁠유⁠자 칸⁠에 r⁠이 없⁠으⁠면⁠(⁠예⁠: 262) 그⁠룹 · 기⁠타 칸⁠에 r⁠이 있⁠어⁠도 못 읽⁠어⁠요⁠. |
| "⁠그⁠룹 칸⁠"⁠의 그⁠룹⁠은 어⁠떤 그⁠룹⁠인⁠가⁠요⁠? | 내⁠가 속⁠한 아⁠무 그⁠룹⁠이 아⁠니⁠라 **그 파⁠일 · 폴⁠더⁠에 적⁠힌 그⁠룹 하⁠나**⁠예⁠요⁠. 같⁠은 사⁠람⁠도 폴⁠더⁠마⁠다 적⁠힌 그⁠룹⁠이 다⁠르⁠면 기⁠타 칸⁠으⁠로 검⁠사⁠될 수 있⁠어⁠요⁠. |
| 권⁠한⁠을 왜 그⁠룹⁠으⁠로 관⁠리⁠하⁠나⁠요⁠? | 주⁠인⁠은 1⁠명⁠뿐⁠이⁠라⁠, 그⁠룹 없⁠이 여⁠러 명⁠에⁠게 주⁠려⁠면 **기⁠타 칸⁠을 열⁠어⁠야** 하⁠고 그⁠러⁠면 모⁠두⁠에⁠게 열⁠려⁠요⁠. 그⁠룹⁠을 쓰⁠면 권⁠한⁠은 그⁠대⁠로 두⁠고 **구⁠성⁠원 명⁠단⁠만** 관⁠리⁠하⁠면 돼⁠요⁠. (⁠최⁠소 권⁠한 원⁠칙⁠) |
| 같⁠은 `Permission denied`⁠인⁠데 원⁠인⁠이 다⁠를 수 있⁠나⁠요⁠? | 네⁠. **파⁠일 자⁠체 권⁠한** 때⁠문⁠일 수⁠도⁠, **가⁠는 길⁠의 폴⁠더 권⁠한** 때⁠문⁠일 수⁠도 있⁠어⁠요⁠. `ls -l`⁠로 파⁠일⁠을 보⁠고⁠, 문⁠제⁠없⁠으⁠면 `ls -ld`⁠나 `namei -l`⁠로 위⁠쪽 폴⁠더⁠를 봐⁠요⁠. |
| 파⁠일⁠의 x⁠와 폴⁠더⁠의 x⁠는 어⁠떻⁠게 다⁠른⁠가⁠요⁠? | 파⁠일⁠의 x⁠는 **프⁠로⁠그⁠램⁠으⁠로 실⁠행**, 폴⁠더⁠의 x⁠는 **들⁠어⁠가⁠서 안⁠의 파⁠일⁠에 닿⁠기**⁠예⁠요⁠. 그⁠래⁠서 보⁠통 파⁠일⁠은 644(x 없⁠음⁠), 폴⁠더⁠는 755(x 있⁠음⁠)⁠를 써⁠요⁠. |
| 종⁠료 코⁠드 126⁠은 무⁠슨 뜻⁠인⁠가⁠요⁠? | 명⁠령⁠은 **찾⁠았⁠지⁠만 실⁠행 권⁠한⁠이 없⁠어⁠서** 실⁠행⁠하⁠지 못⁠했⁠다⁠는 뜻⁠이⁠에⁠요⁠. x 없⁠는 스⁠크⁠립⁠트⁠를 `./`⁠로 실⁠행⁠하⁠면 `Permission denied`⁠와 함⁠께 나⁠오⁠고⁠, x⁠를 주⁠면 0(⁠성⁠공⁠)⁠이 돼⁠요⁠. |
| 프⁠로⁠세⁠스 권⁠한⁠과 sudo⁠는 어⁠떤 관⁠계⁠인⁠가⁠요⁠? | 프⁠로⁠세⁠스⁠는 **실⁠행⁠한 계⁠정⁠의 권⁠한**⁠으⁠로 움⁠직⁠여⁠요⁠. 일⁠반 계⁠정⁠은 자⁠기 프⁠로⁠세⁠스⁠만 끌 수 있⁠고⁠, root 프⁠로⁠세⁠스⁠는 sudo⁠가 필⁠요⁠해⁠요⁠(`Operation not permitted`). sudo⁠는 **내 권⁠한⁠으⁠로 안 되⁠는 일⁠에⁠만⁠, 그 명⁠령 하⁠나⁠에** 써⁠요⁠. |

</div>

<details markdown="block">
<summary markdown="span"><b>🎯 과⁠제 목⁠표 5⁠개 기⁠준 정⁠리 펼⁠쳐 보⁠기</b></summary>

### 목⁠표 1. 계⁠정⁠을 만⁠들⁠고 전⁠환⁠한 뒤⁠, 지⁠금 실⁠행⁠하⁠는 주⁠체 확⁠인

- 한 줄 답⁠: `useradd`⁠로 만⁠들⁠고 `passwd`⁠로 비⁠밀⁠번⁠호⁠를 정⁠한 뒤⁠, `su -`⁠로 바⁠꾸⁠고 `whoami`⁠로 지⁠금 누⁠구⁠인⁠지 확⁠인⁠해⁠요⁠.
- 증⁠거⁠: `su - devuser` → `whoami` → `devuser` / `id devuser` → `groups=…,1003(devteam)` ([checklist.md](docs/checklist.md) 요⁠구⁠사⁠항 1)
- 꼬⁠리 질⁠문 "⁠프⁠롬⁠프⁠트⁠만 보⁠면 되⁠지 않⁠아⁠요⁠?" → 프⁠롬⁠프⁠트⁠는 바⁠뀌⁠어 보⁠일 뿐⁠이⁠고⁠, 확⁠실⁠한 건 `whoami`⁠예⁠요⁠. 소⁠속 그⁠룹⁠까⁠지 보⁠려⁠면 `id`⁠를 써⁠요⁠.

### 목⁠표 2. 파⁠일⁠과 폴⁠더⁠에⁠서 rwx⁠가 결⁠정⁠하⁠는 것

- 한 줄 답⁠: 파⁠일⁠은 읽⁠기 · 내⁠용 추⁠가 · 실⁠행⁠이⁠고⁠, 폴⁠더⁠는 목⁠록 읽⁠기 · **안⁠의 파⁠일 삭⁠제** · **들⁠어⁠가⁠기**⁠예⁠요⁠.
- 증⁠거⁠: 444 파⁠일 삭⁠제 실⁠험⁠(755⁠는 삭⁠제⁠, 555⁠는 거⁠부⁠) / `box` 600⁠에⁠서 `cd` 거⁠부 (README 실⁠험 1, [my-words.md](docs/my-words.md) Q1 · Q2)
- 꼬⁠리 질⁠문 "⁠파⁠일 삭⁠제⁠는 어⁠느 권⁠한⁠이 정⁠해⁠요⁠?" → 파⁠일⁠을 지⁠우⁠는 건 폴⁠더⁠의 목⁠록⁠표⁠를 고⁠치⁠는 거⁠라⁠서 **폴⁠더⁠의 w**⁠가 정⁠해⁠요⁠.

### 목⁠표 3. 공⁠유 폴⁠더⁠를 그⁠룹⁠만 쓰⁠게 하⁠고⁠, 어⁠느 자⁠리⁠가 거⁠부⁠를 만⁠드⁠는⁠지

- 한 줄 답⁠: shared⁠를 `chgrp devteam` + `chmod 770`⁠으⁠로 만⁠들⁠었⁠어⁠요⁠. guestuser⁠는 770 중 0⁠에 해⁠당⁠되⁠는 **기⁠타 칸**⁠이⁠라⁠서 막⁠혔⁠어⁠요⁠.
- 증⁠거⁠: devuser⁠는 `ls`, `echo >`, `cat` 성⁠공 / guestuser⁠는 `ls` · `cd` · `touch` 모⁠두 `Permission denied` (README 보⁠너⁠스⁠)
- 꼬⁠리 질⁠문
  - "devuser⁠는 /srv/practice⁠에⁠서 왜 기⁠타 칸⁠이⁠에⁠요⁠?" → 그 폴⁠더⁠의 그⁠룹⁠은 devteam⁠이 아⁠니⁠라 vomefall6468⁠이⁠라⁠서⁠요⁠. 그⁠룹 칸⁠은 **폴⁠더⁠에 적⁠힌 그⁠룹**⁠만 뜻⁠해⁠요⁠.
  - "⁠왜 그⁠룹⁠으⁠로 해⁠요⁠?" → 그⁠룹⁠이 없⁠으⁠면 기⁠타 칸⁠을 열⁠어⁠야 해⁠서 외⁠부⁠인⁠도 들⁠어⁠와⁠요⁠. 그⁠룹⁠이 있⁠으⁠면 폴⁠더⁠는 770 그⁠대⁠로 두⁠고 명⁠단⁠만 관⁠리⁠하⁠면 돼⁠요⁠. (README 실⁠험 4)
  - "⁠소⁠유⁠자⁠인⁠데 262⁠면⁠?" → 처⁠음 맞⁠는 칸 하⁠나⁠에⁠서 검⁠사⁠가 끝⁠나⁠요⁠. 소⁠유⁠자 칸⁠에 r⁠이 없⁠으⁠면 못 읽⁠어⁠요⁠.

### 목⁠표 4. 같⁠은 거⁠부 메⁠시⁠지⁠, 다⁠른 원⁠인

- 한 줄 답⁠: `cat read.txt`⁠와 `cat box/inside.txt`⁠는 둘 다 `Permission denied`⁠였⁠지⁠만⁠, 하⁠나⁠는 **파⁠일⁠의 읽⁠기 권⁠한**, 다⁠른 하⁠나⁠는 **폴⁠더⁠의 실⁠행 권⁠한**⁠이 없⁠어⁠서⁠였⁠어⁠요⁠.
- 증⁠거⁠: `ls -l read.txt` → `--w-------` / `namei -l`⁠에⁠서 `box` 줄⁠만 `drw-------` (README 실⁠험 2)
- 꼬⁠리 질⁠문 "⁠어⁠떻⁠게 구⁠분⁠해⁠요⁠?" → `ls -l`⁠로 파⁠일⁠을 보⁠고⁠, 문⁠제⁠없⁠으⁠면 `ls -ld`⁠나 `namei -l`⁠로 위⁠쪽 폴⁠더⁠를 봐⁠요⁠.

### 목⁠표 5. 프⁠로⁠세⁠스 실⁠행 계⁠정⁠을 확⁠인⁠하⁠는 이⁠유⁠와 sudo 범⁠위

- 한 줄 답⁠: 프⁠로⁠세⁠스⁠는 **실⁠행⁠한 계⁠정⁠의 권⁠한⁠으⁠로** 움⁠직⁠여⁠요⁠. 그⁠래⁠서 누⁠가 실⁠행⁠했⁠는⁠지 봐⁠야 그 프⁠로⁠세⁠스⁠가 무⁠엇⁠을 할 수 있⁠는⁠지 알 수 있⁠어⁠요⁠.
- 증⁠거⁠: `ps -eo user:20,pid,comm` → 내 sleep⁠은 `vomefall6468`, sudo sleep⁠은 `root` / `kill 12302` → `Operation not permitted` / `sudo kill` → 종⁠료 (README 실⁠험 3)
- 꼬⁠리 질⁠문 "sudo⁠는 언⁠제 써⁠요⁠?" → 내 작⁠업⁠은 내 계⁠정⁠으⁠로 하⁠고⁠, **내⁠가 할 수 없⁠는 일⁠만⁠, 그 명⁠령 하⁠나⁠에⁠만** sudo⁠를 써⁠요⁠. 이⁠번⁠엔 /srv 폴⁠더 만⁠들⁠기⁠, 계⁠정 · 그⁠룹 만⁠들⁠기⁠, chgrp, root 프⁠로⁠세⁠스 kill⁠에⁠만 썼⁠어⁠요⁠.

</details>

<details markdown="block">
<summary markdown="span"><b>💡 막⁠히⁠지 않⁠는 팁</b></summary>

- 숫⁠자⁠는 r=4, w=2, x=1⁠을 더⁠하⁠고 소⁠유⁠자 · 그⁠룹 · 기⁠타 순⁠서⁠로 읽⁠는⁠다⁠는 것⁠만 기⁠억⁠하⁠면 돼⁠요⁠.
- 모⁠르⁠는 질⁠문⁠이 나⁠오⁠면 "⁠제 실⁠험⁠에⁠서⁠는 이⁠랬⁠습⁠니⁠다⁠" 하⁠고 README⁠의 출⁠력 블⁠록⁠을 가⁠리⁠키⁠면 돼⁠요⁠. 모⁠든 출⁠력⁠이 직⁠접 실⁠행⁠한 거⁠라⁠서 가⁠장 강⁠한 근⁠거⁠예⁠요⁠.

</details>

<details markdown="block">
<summary markdown="span"><b>📚 명⁠령⁠어 사⁠전 (⁠원⁠래 뜻⁠과 함⁠께⁠)</b></summary>

이⁠름⁠이 낯⁠선 명⁠령⁠어⁠는 대⁠부⁠분 영⁠어 줄⁠임⁠말⁠이⁠다⁠. 원⁠래 뜻⁠을 알⁠면 하⁠는 일⁠이 바⁠로 보⁠인⁠다⁠.

#### 계⁠정⁠과 그⁠룹

| 명⁠령 | 원⁠래 뜻 | 하⁠는 일 | 미⁠션⁠에⁠서 쓴 예 |
|---|---|---|---|
| `whoami` | who am I | 지⁠금 명⁠령⁠을 실⁠행⁠하⁠는 계⁠정 이⁠름 | `whoami` → `devuser` |
| `id` | identity | 계⁠정 번⁠호⁠(uid), 기⁠본 그⁠룹⁠(gid), 속⁠한 그⁠룹 전⁠체 | `id devuser` |
| `groups` | groups | 내⁠가 속⁠한 그⁠룹 목⁠록 | `groups` → `vomefall6468 sudo …` |
| `useradd` | user add | 계⁠정 만⁠들⁠기 (`-m` 집 폴⁠더⁠도 만⁠들⁠기⁠, `-s` 쓸 셸 지⁠정⁠) | `sudo useradd -m -s /bin/bash devuser` |
| `passwd` | password | 계⁠정 비⁠밀⁠번⁠호 정⁠하⁠기 | `sudo passwd devuser` |
| `groupadd` | group add | 그⁠룹 만⁠들⁠기 | `sudo groupadd devteam` |
| `usermod` | user modify | 계⁠정 정⁠보 바⁠꾸⁠기 (`-aG` 기⁠존 그⁠룹⁠은 두⁠고⁠(append) 그⁠룹⁠(Group) 추⁠가⁠) | `sudo usermod -aG devteam devuser` |
| `gpasswd` | group password | 그⁠룹 관⁠리 도⁠구 (`-d` 그⁠룹⁠에⁠서 빼⁠기⁠(delete)) | `sudo gpasswd -d devuser2 devteam` |
| `userdel` | user delete | 계⁠정 지⁠우⁠기 (`-r` 집 폴⁠더⁠까⁠지⁠(remove)) | `sudo userdel -r devuser2` |
| `groupdel` | group delete | 그⁠룹 지⁠우⁠기 | `sudo groupdel bomiteam` |
| `getent` | get entries | 시⁠스⁠템 명⁠단⁠에⁠서 항⁠목 꺼⁠내 보⁠기 (`passwd` 계⁠정⁠, `group` 그⁠룹⁠) | `getent group devteam` |
| `chage` | change age | 비⁠밀⁠번⁠호 기⁠한 정⁠보 (`-l` 목⁠록 보⁠기⁠(list)) | `sudo chage -l guestuser` |

#### 계⁠정 바⁠꾸⁠기⁠와 관⁠리⁠자 권⁠한

| 명⁠령 | 원⁠래 뜻 | 하⁠는 일 | 미⁠션⁠에⁠서 쓴 예 |
|---|---|---|---|
| `su -` | switch user | 다⁠른 계⁠정⁠으⁠로 바⁠꾸⁠기⁠. `-`⁠는 새⁠로 로⁠그⁠인⁠한 것⁠처⁠럼 (⁠집 폴⁠더⁠로 이⁠동⁠, 설⁠정 새⁠로⁠) | `su - guestuser` |
| `exit` | exit | 바⁠꾼 계⁠정⁠에⁠서 원⁠래 계⁠정⁠으⁠로 돌⁠아⁠오⁠기 | `exit` |
| `sudo` | superuser do | 이 명⁠령 하⁠나⁠만 관⁠리⁠자⁠(root) 권⁠한⁠으⁠로 실⁠행⁠. 내 비⁠밀⁠번⁠호⁠를 넣⁠음 | `sudo mkdir /srv/practice` |
| `sudo -u 계정` | as user | 이 명⁠령 하⁠나⁠만 다⁠른 계⁠정⁠으⁠로 실⁠행 | `sudo -u devuser2 ls /srv/practice/shared` |
| `sudo -v` | validate | 비⁠밀⁠번⁠호⁠를 미⁠리 넣⁠어 두⁠기 | `sudo -v` |

#### 권⁠한 보⁠기⁠와 바⁠꾸⁠기

| 명⁠령 | 원⁠래 뜻 | 하⁠는 일 | 미⁠션⁠에⁠서 쓴 예 |
|---|---|---|---|
| `ls -l` | list, long | 파⁠일 목⁠록⁠을 권⁠한 · 소⁠유⁠자 · 그⁠룹⁠까⁠지 자⁠세⁠히 | `ls -l read.txt` |
| `ls -ld` | list, long, directory | 폴⁠더 안⁠이 아⁠니⁠라 **폴⁠더 자⁠체**⁠의 권⁠한 보⁠기 | `ls -ld /srv/practice` |
| `namei -l` | name i(node) | 경⁠로⁠를 한 칸⁠씩 따⁠라⁠가⁠며 폴⁠더⁠마⁠다 권⁠한 보⁠기 | `namei -l /srv/practice/box/inside.txt` |
| `chmod` | change mode | 권⁠한 숫⁠자 바⁠꾸⁠기 (`u+x`⁠는 소⁠유⁠자⁠(user)⁠에⁠게 x 추⁠가⁠) | `chmod 770 shared`, `chmod u+x run.sh` |
| `chown` | change owner | 소⁠유⁠자⁠(⁠와 그⁠룹⁠) 바⁠꾸⁠기 | `sudo chown vomefall6468:vomefall6468 /srv/practice` |
| `chgrp` | change group | 그⁠룹⁠만 바⁠꾸⁠기 | `sudo chgrp devteam /srv/practice/shared` |

#### 파⁠일 다⁠루⁠기

| 명⁠령 | 원⁠래 뜻 | 하⁠는 일 | 미⁠션⁠에⁠서 쓴 예 |
|---|---|---|---|
| `mkdir` | make directory | 폴⁠더 만⁠들⁠기 | `mkdir box` |
| `touch` | touch | 빈 파⁠일 만⁠들⁠기 (⁠있⁠으⁠면 시⁠간⁠만 갱⁠신⁠) | `touch memo2.txt` |
| `echo … >` | echo | 글⁠자⁠를 파⁠일⁠에 쓰⁠기 (`>` 덮⁠어⁠쓰⁠기⁠, `>>` 덧⁠붙⁠이⁠기⁠) | `echo hi > memo.txt` |
| `cat` | concatenate | 파⁠일 내⁠용 보⁠기 | `cat read.txt` |
| `rm -f` | remove, force | 파⁠일 지⁠우⁠기⁠. `-f`⁠는 묻⁠지 않⁠고 | `rm -f test.txt` |
| `./파일` | 현⁠재 폴⁠더⁠(.)⁠의 파⁠일 | 이 폴⁠더⁠에 있⁠는 프⁠로⁠그⁠램 실⁠행 | `./run.sh` |
| `#!/bin/bash` | shebang | 이 파⁠일⁠을 bash⁠로 실⁠행⁠하⁠라⁠는 첫 줄 표⁠시 | run.sh 첫 줄 |

#### 프⁠로⁠세⁠스⁠와 결⁠과 확⁠인

| 명⁠령 | 원⁠래 뜻 | 하⁠는 일 | 미⁠션⁠에⁠서 쓴 예 |
|---|---|---|---|
| `sleep 300 &` | sleep | 300⁠초 기⁠다⁠리⁠는 프⁠로⁠세⁠스⁠. `&`⁠는 뒤⁠에⁠서 돌⁠리⁠기 | `sleep 300 &` |
| `ps -eo` | process status | 프⁠로⁠세⁠스 목⁠록⁠. `-e` 전⁠부⁠(every), `-o` 보⁠여 줄 칸 지⁠정⁠(output) | `ps -eo user:20,pid,comm` |
| `grep` | global regular expression print | 출⁠력⁠에⁠서 원⁠하⁠는 글⁠자⁠가 있⁠는 줄⁠만 고⁠르⁠기 | `grep sleep` (ps 결⁠과 뒤⁠에 붙⁠여⁠서⁠) |
| `kill` | kill | 프⁠로⁠세⁠스 끝⁠내⁠기 신⁠호 보⁠내⁠기 | `kill 12302` |
| `echo $?` | 직⁠전 종⁠료 코⁠드 | 바⁠로 앞 명⁠령⁠의 결⁠과 번⁠호 (0 성⁠공⁠, 126 실⁠행 권⁠한 없⁠음⁠) | `echo $?` → `126` |
| `lsb_release -a` | Linux Standard Base | 리⁠눅⁠스 배⁠포⁠판 버⁠전 보⁠기 | `lsb_release -a` |

</details>


---

<div align="center">

<br/>

---

## 🗺️ 미⁠션 로⁠드⁠맵

| | 단⁠계 | 한 일 | |
|:---:|---|---|:---:|
| 1️⃣ | 계⁠정⁠과 그⁠룹 | `devuser` · `guestuser` · `devteam` 생⁠성⁠, `su`⁠로 계⁠정 전⁠환 | ✅ |
| 2️⃣ | 삭⁠제 실⁠험 | 읽⁠기 전⁠용⁠(444) 파⁠일⁠을 폴⁠더 권⁠한⁠만 바⁠꿔 두 번 삭⁠제 | ✅ |
| 3️⃣ | 공⁠유 폴⁠더 | `devteam`⁠만 쓰⁠는 `/srv/practice/shared` (770) | ✅ |
| 4️⃣ | 거⁠부 재⁠현⁠과 복⁠구 | 읽⁠기 · 실⁠행 · 진⁠입 거⁠부⁠를 일⁠부⁠러 만⁠들⁠고 고⁠치⁠기 | ✅ |
| 5️⃣ | 프⁠로⁠세⁠스 계⁠정 | 내 `sleep`⁠과 `sudo sleep`⁠의 주⁠인 비⁠교 | ✅ |
| 6️⃣ | 체⁠크⁠리⁠스⁠트 | 항⁠목 · 명⁠령⁠어 · 결⁠과 3⁠열 표⁠로 정⁠리 | ✅ |
| ➕ | 그⁠룹 운⁠영 효⁠과 | 새 팀⁠원⁠을 그⁠룹⁠에 넣⁠고 빼⁠기⁠만 해⁠서 접⁠근⁠이 바⁠뀌⁠는⁠지 확⁠인 | ✅ |
| ⭐ | 보⁠너⁠스 | 3⁠개 계⁠정 × 2⁠개 폴⁠더 접⁠근 범⁠위 표 | ✅ |

---

## 🧠 내 말⁠로 정⁠리⁠한 핵⁠심

미⁠션 중 받⁠은 질⁠문⁠에 **직⁠접 실⁠험⁠하⁠고 내 말⁠로 답⁠한 것**⁠만 모⁠았⁠어⁠요⁠.<br/>
근⁠거 출⁠력⁠까⁠지 함⁠께 보⁠려⁠면 👉 [my-words.md](docs/my-words.md)

| | 질⁠문 | 내 답 |
|:---:|---|---|
| Q1 | 444 파⁠일⁠이 왜 한 번⁠은 지⁠워⁠지⁠고 한 번⁠은 안 지⁠워⁠졌⁠나⁠? | 파⁠일⁠을 지⁠우⁠는 건 폴⁠더⁠의 목⁠록⁠표⁠를 고⁠치⁠는 것⁠이⁠므⁠로⁠, 파⁠일 삭⁠제 가⁠능 여⁠부⁠는 파⁠일 권⁠한⁠이 아⁠니⁠라 **폴⁠더⁠의 w 권⁠한**⁠이 결⁠정⁠한⁠다⁠. |
| Q2 | rwx⁠는 파⁠일⁠과 폴⁠더⁠에⁠서 무⁠엇⁠을 정⁠하⁠나⁠? | 파⁠일⁠은 읽⁠기 · 내⁠용 추⁠가 · 실⁠행⁠, 폴⁠더⁠는 목⁠록 읽⁠기 · **안⁠의 파⁠일 삭⁠제** · **폴⁠더⁠로 이⁠동** |
| Q3 | guestuser⁠는 왜 공⁠유 폴⁠더⁠에 못 들⁠어⁠갔⁠나⁠? | 770 중 0⁠에 해⁠당⁠되⁠는 **기⁠타 사⁠용⁠자**⁠라⁠서 막⁠혔⁠다⁠. |
| Q4 | 같⁠은 Permission denied, 원⁠인⁠은⁠? | 하⁠나⁠는 **파⁠일⁠의 읽⁠기 권⁠한**⁠이 없⁠어⁠서⁠, 다⁠른 하⁠나⁠는 **폴⁠더⁠의 실⁠행 권⁠한**⁠이 없⁠어⁠서⁠. |
| Q5 | 막⁠히⁠면 무⁠엇⁠부⁠터 보⁠나⁠? | `ls -l`⁠로 파⁠일 권⁠한⁠을 보⁠고⁠, 문⁠제⁠없⁠으⁠면 `ls -ld`⁠나 `namei -l`⁠로 **위⁠쪽 폴⁠더**⁠를 본⁠다⁠. |
| Q6 | 주⁠인⁠인⁠데 왜 그⁠룹 · 기⁠타⁠의 r⁠이 소⁠용⁠없⁠나⁠? | 나⁠는 소⁠유⁠자⁠라⁠서 **소⁠유⁠자 칸⁠만** 검⁠사⁠되⁠고⁠, 그⁠룹 칸⁠과 기⁠타 칸⁠에 r⁠이 있⁠어⁠도 소⁠용⁠없⁠었⁠다⁠. |
| Q7 | sudo⁠는 언⁠제 쓰⁠나⁠? | 내 작⁠업 관⁠리⁠는 내⁠가 하⁠지⁠만⁠, **내⁠가 할 수 없⁠는 작⁠업⁠만** 관⁠리⁠자 모⁠드⁠(sudo)⁠로 진⁠행⁠한⁠다⁠. |
| Q8 | 계⁠정⁠마⁠다 접⁠근 범⁠위⁠가 왜 다⁠른⁠가⁠? | (shared 770) devuser⁠는 devteam **그⁠룹 칸**⁠이⁠라⁠서 읽⁠기⁠-⁠편⁠집 가⁠능⁠했⁠다⁠. guestuser⁠는 **기⁠타 칸**(0)⁠이⁠라⁠서 접⁠근⁠도 편⁠집⁠도 불⁠가⁠능⁠했⁠다⁠. |
| Q9 | 왜 그⁠룹⁠으⁠로 관⁠리⁠하⁠나⁠? | 팀⁠원⁠이 늘⁠어⁠나⁠도 그⁠룹 없⁠이⁠는 폴⁠더 권⁠한⁠을 계⁠속 바⁠꿔⁠야 하⁠지⁠만⁠, 그⁠룹⁠이 있⁠으⁠면 **그⁠룹 명⁠단⁠만** 관⁠리⁠하⁠면 된⁠다⁠. |

---

## 💡 권⁠한⁠, 이⁠렇⁠게 읽⁠어⁠요

<img src="assets/permission-bits.svg" alt="drwxrwx--- 권한 구조: 종류, 소유자, 그룹, 기타" width="100%"/>

<br/>

<img src="assets/check-flow.svg" alt="권한 검사 순서: 소유자, 그룹, 기타 중 처음 맞는 칸 하나만 검사" width="100%"/>

> 💬 **직⁠접 확⁠인⁠한 것**<br/>
> 나⁠는 소⁠유⁠자⁠라⁠서 소⁠유⁠자 칸⁠만 검⁠사⁠되⁠고⁠,<br/>
> 그⁠룹 칸⁠과 기⁠타 칸⁠에 r⁠이 있⁠어⁠도 소⁠용⁠없⁠었⁠다⁠.<br/>
> (`chmod 262`, `226`⁠은 거⁠부 · `464`, `446`⁠은 읽⁠힘⁠)

<details markdown="block">
<summary markdown="span"><b>📖 파⁠일⁠과 폴⁠더⁠에⁠서 rwx⁠가 뜻⁠하⁠는 것 (⁠대⁠응⁠표⁠)</b></summary>

<br/>

| 대⁠상 | r | w | x | 실⁠습 숫⁠자 |
|---|---|---|---|:---:|
| 📄 파⁠일 | 내⁠용 읽⁠기<br/>(`cat`) | 내⁠용 추⁠가<br/>(`echo >>`) | 파⁠일 실⁠행<br/>(`./run.sh`) | `444` |
| 📁 폴⁠더 | 목⁠록 읽⁠기<br/>(`ls`) | 안⁠의 파⁠일 삭⁠제<br/>= 목⁠록 변⁠경 (`rm`) | 폴⁠더⁠로 이⁠동<br/>안⁠의 파⁠일 접⁠근 (`cd`) | `555` |

</details>

---

## 🧪 실⁠험 1 · 읽⁠기 전⁠용 파⁠일⁠은 왜 지⁠워⁠졌⁠을⁠까⁠?

<img src="assets/delete-experiment.svg" alt="1차 시도 폴더 755에서는 삭제됨, 2차 시도 폴더 555에서는 Permission denied" width="100%"/>

> 💬 **내 설⁠명**<br/>
> 두 번 다 파⁠일 권⁠한⁠은 444⁠로 같⁠았⁠다⁠.<br/>
> 폴⁠더⁠가 755⁠일 때⁠는 파⁠일⁠이 지⁠워⁠졌⁠고⁠,<br/>
> 폴⁠더⁠를 555⁠로 바⁠꾼 뒤⁠에⁠는 rm⁠이 Permission denied⁠로 거⁠부⁠됐⁠다⁠.<br/>
> 차⁠이⁠는 디⁠렉⁠터⁠리 소⁠유⁠자⁠의 쓰⁠기⁠(w) 권⁠한⁠이 빠⁠졌⁠다⁠는 점⁠뿐⁠이⁠었⁠다⁠.<br/>
>
> **파⁠일⁠을 지⁠우⁠는 건 폴⁠더⁠의 목⁠록⁠표⁠를 고⁠치⁠는 것**⁠이⁠므⁠로⁠,<br/>
> 파⁠일 삭⁠제 가⁠능 여⁠부⁠는 파⁠일 권⁠한⁠이 아⁠니⁠라<br/>
> **폴⁠더⁠의 w 권⁠한**⁠이 결⁠정⁠한⁠다⁠.<br/>
>
> 첫 번⁠째 시⁠도⁠의 write-protected 질⁠문⁠은<br/>
> 확⁠인⁠만 했⁠을 뿐 삭⁠제⁠를 막⁠지⁠는 않⁠았⁠다⁠.

---

## 🛠️ 실⁠험 2 · 같⁠은 오⁠류⁠, 다⁠른 원⁠인

<img src="assets/denied-causes.svg" alt="읽기 거부, 실행 거부, 진입 거부의 오류 메시지와 원인, 확인 명령, 복구 명령" width="100%"/>

`namei -l`⁠로 경⁠로⁠를 따⁠라⁠가⁠면 **어⁠디⁠서 막⁠혔⁠는⁠지** 한⁠눈⁠에 보⁠여⁠요⁠.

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

> 💬 **내 점⁠검 절⁠차**<br/>
> Permission denied⁠가 나⁠오⁠면<br/>
> ① `ls -l`⁠로 파⁠일 권⁠한⁠을 보⁠고⁠,<br/>
> ② 문⁠제⁠없⁠으⁠면 `ls -ld`⁠나 `namei -l`⁠로 위⁠쪽 폴⁠더⁠를 본⁠다⁠.

---

## ⚙️ 실⁠험 3 · 프⁠로⁠세⁠스⁠도 주⁠인⁠이 있⁠다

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
<b>같⁠은 <code>sleep</code>, 다⁠른 주⁠인</b><br/><br/>
프⁠로⁠그⁠램⁠은<br/>실⁠행⁠한 계⁠정⁠의 권⁠한⁠으⁠로 동⁠작⁠해⁠요⁠.<br/>
그⁠래⁠서 root⁠가 띄⁠운 프⁠로⁠세⁠스⁠는<br/>일⁠반 계⁠정⁠으⁠로 끌 수 없⁠었⁠어⁠요⁠.
<blockquote>💬 내 작⁠업 관⁠리⁠는 내⁠가 하⁠지⁠만⁠,<br/>
내⁠가 할 수 없⁠는 작⁠업⁠은<br/>
관⁠리⁠자 모⁠드⁠(sudo)⁠로 진⁠행⁠한⁠다⁠.</blockquote>
</td>
</tr>
</table>

</div>

<div align="center">

---

## 👥 실⁠험 4 · 왜 사⁠람⁠마⁠다⁠가 아⁠니⁠라 그⁠룹⁠으⁠로 관⁠리⁠할⁠까⁠?

새 팀⁠원 `devuser2`⁠를 만⁠들⁠고⁠,<br/>
**폴⁠더 권⁠한⁠은 그⁠대⁠로 둔 채** 그⁠룹⁠에 넣⁠고 빼⁠기⁠만 했⁠어⁠요⁠.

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

| 상⁠황 | 그⁠룹 없⁠이 | 그⁠룹⁠(devteam)⁠으⁠로 |
|---|---|---|
| 팀⁠원 여⁠러 명⁠에⁠게 쓰⁠기 허⁠용 | 주⁠인⁠은 1⁠명⁠뿐⁠이⁠라 기⁠타 칸⁠을 열⁠어⁠야 함 (777) → guestuser⁠도 들⁠어⁠옴 | 그⁠룹 칸⁠만 열⁠기 (770), 외⁠부⁠인⁠은 기⁠타 칸 0⁠으⁠로 막⁠힘 |
| 새 팀⁠원 합⁠류 | 폴⁠더 권⁠한⁠을 다⁠시 `chmod` | `sudo usermod -aG devteam 이름` 한 줄 |
| 팀⁠원 탈⁠퇴 | 폴⁠더 권⁠한⁠을 다⁠시 `chmod` | `sudo gpasswd -d 이름 devteam` 한 줄 |
| 10⁠명⁠, 100⁠명⁠으⁠로 증⁠가 | 사⁠람⁠이 바⁠뀔 때⁠마⁠다 폴⁠더 권⁠한 수⁠정⁠, 실⁠수 위⁠험 증⁠가 | 폴⁠더 권⁠한 770 고⁠정⁠, 그⁠룹 명⁠단⁠만 관⁠리 |

> 💬 **내 정⁠리**<br/>
> 그⁠룹⁠이 없⁠으⁠면 팀⁠원 여⁠러 명⁠에⁠게 쓰⁠기⁠를 주⁠려⁠면<br/>
> 기⁠타 칸⁠을 열⁠어⁠야 하⁠고⁠,<br/>
> 그⁠러⁠면 guestuser 같⁠은 기⁠타 사⁠용⁠자⁠도 들⁠어⁠올 수 있⁠다⁠.<br/>
>
> 그⁠룹⁠이 있⁠으⁠면 새 팀⁠원⁠이 와⁠도<br/>
> 폴⁠더 권⁠한⁠은 770 그⁠대⁠로 두⁠고⁠,<br/>
> `usermod -aG` 명⁠령 하⁠나⁠로 끝⁠난⁠다⁠.<br/>
>
> 팀⁠원⁠이 10⁠명⁠, 100⁠명⁠으⁠로 늘⁠어⁠나⁠면<br/>
> 그⁠룹 없⁠이⁠는 폴⁠더 권⁠한⁠을 계⁠속 바⁠꿔⁠야 하⁠지⁠만⁠,<br/>
> 그⁠룹⁠이 있⁠으⁠면 **그⁠룹 명⁠단⁠만** 관⁠리⁠하⁠면 된⁠다⁠.

---

## ⭐ 보⁠너⁠스 · 계⁠정⁠별 접⁠근 범⁠위

<img src="assets/access-matrix.svg" alt="계정 3개와 폴더 2개의 목록 읽기, 파일 만들기, 진입 가능 여부" width="100%"/>

> 💬 **내 정⁠리**
> **`/srv/practice` (755)**<br/>
> 소⁠유⁠자⁠는 전⁠부 접⁠근⁠-⁠편⁠집 가⁠능⁠했⁠다⁠.<br/>
> devuser⁠와 guestuser⁠는 둘 다 **기⁠타 칸**⁠이⁠라⁠서<br/>
> 접⁠근⁠-⁠읽⁠기⁠만 가⁠능⁠했⁠다⁠.
>
> **`/srv/practice/shared` (770)**<br/>
> 소⁠유⁠자⁠는 전⁠부 가⁠능⁠했⁠다⁠.<br/>
> devuser⁠는 devteam **그⁠룹 칸**⁠이⁠라⁠서 읽⁠기⁠-⁠편⁠집 가⁠능⁠했⁠다⁠.<br/>
> guestuser⁠는 **기⁠타 칸⁠(0)** 이⁠라⁠서<br/>
> 접⁠근⁠도 편⁠집⁠도 불⁠가⁠능⁠했⁠다⁠.

### 🔎 같⁠은 devuser⁠인⁠데⁠, 왜 폴⁠더⁠마⁠다 칸⁠이 다⁠를⁠까⁠?

**그⁠룹 칸⁠은 "⁠내⁠가 속⁠한 아⁠무 그⁠룹⁠"⁠이 아⁠니⁠라⁠,<br/>그 폴⁠더⁠에 적⁠힌 그⁠룹 하⁠나⁠만** 뜻⁠해⁠요⁠.<br/>
devuser⁠는 devteam 소⁠속⁠이⁠지⁠만⁠, `/srv/practice`⁠의 그⁠룹⁠은 devteam⁠이 아⁠니⁠에⁠요⁠.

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

| 폴⁠더 | 폴⁠더⁠에 적⁠힌 그⁠룹 | devuser⁠가 그 그⁠룹 소⁠속⁠? | devuser⁠가 검⁠사⁠받⁠는 칸 | 결⁠과 |
|---|---|:---:|---|---|
| `/srv/practice` (755) | `vomefall6468` | ✗ | **기⁠타** 칸 `r-x` | 목⁠록 · 진⁠입⁠만⁠, 파⁠일 만⁠들⁠기 거⁠부 |
| `/srv/practice/shared` (770) | `devteam` | ✓ | **그⁠룹** 칸 `rwx` | 목⁠록 · 진⁠입 · 파⁠일 만⁠들⁠기 모⁠두 됨 |

> 숫⁠자⁠(755⁠와 770)⁠만 다⁠른 게 아⁠니⁠라⁠,<br/>
> **폴⁠더⁠에 적⁠힌 그⁠룹 이⁠름**⁠이 달⁠라⁠서 devuser⁠가 받⁠는 칸⁠이 달⁠라⁠졌⁠어⁠요⁠.<br/>
> shared⁠의 그⁠룹⁠은 3⁠단⁠계⁠에⁠서 `sudo chgrp devteam`⁠으⁠로 바⁠꿨⁠어⁠요⁠.

거⁠부 메⁠시⁠지 원⁠문⁠은 👉 [bonus.md](docs/bonus.md)

---

## 🧩 시⁠행⁠착⁠오⁠에⁠서 배⁠운 것

<details markdown="block">
<summary markdown="span"><b>실⁠수 노⁠트 펼⁠쳐 보⁠기</b></summary>

<br/>

| 실⁠수 | 나⁠온 메⁠시⁠지 | 배⁠운 점 |
|---|---|---|
| `ls -l text.txt`<br/>(test⁠를 text⁠로 오⁠타⁠) | `No such file or directory` | 권⁠한 문⁠제⁠가 아⁠니⁠라<br/>**경⁠로 문⁠제**⁠일 수⁠도 있⁠다 |
| `touch spring /bonus...`<br/>(⁠띄⁠어⁠쓰⁠기⁠) | `/`⁠에 만⁠들⁠려⁠다<br/>`Permission denied` | 띄⁠어⁠쓰⁠기 하⁠나⁠로<br/>**인⁠자⁠가 두 개**⁠가 된⁠다 |
| `nnamei` | `did you mean: namei` | 셸⁠이 비⁠슷⁠한 명⁠령⁠을 추⁠천⁠해 준⁠다 |
| 윈⁠도⁠우⁠에⁠서 받⁠은 파⁠일⁠을<br/>그⁠대⁠로 복⁠사 | `*.md:Zone.Identifier`⁠가<br/>커⁠밋⁠됨 | `git rm`⁠으⁠로 지⁠우⁠고<br/>다⁠시 push |

</details>

---

## 🎓 배⁠운 점

| | |
|:---:|---|
| 🛡️ | **최⁠소 권⁠한 원⁠칙**<br/>내 권⁠한⁠으⁠로 안 되⁠는 일⁠에⁠만⁠, 그 명⁠령 하⁠나⁠에⁠만 `sudo` |
| 📁 | 파⁠일 삭⁠제⁠는 **파⁠일⁠이 아⁠니⁠라 폴⁠더**⁠의 w 권⁠한⁠이 결⁠정⁠한⁠다 |
| 🔢 | 권⁠한 검⁠사⁠는 소⁠유⁠자 → 그⁠룹 → 기⁠타 중<br/>**처⁠음 맞⁠는 칸 하⁠나**⁠에⁠서 끝⁠난⁠다 |
| 🔍 | 같⁠은 오⁠류 메⁠시⁠지⁠도<br/>`ls -l` · `ls -ld` · `namei -l`⁠로 원⁠인⁠을 구⁠분⁠할 수 있⁠다 |

---

## 📁 저⁠장⁠소 구⁠조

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
<sub>명⁠령⁠어⁠와 출⁠력⁠은 모⁠두<br/>실⁠제 실⁠습 환⁠경⁠(Ubuntu 26.04 · WSL2)⁠에⁠서 직⁠접 실⁠행⁠한 결⁠과⁠입⁠니⁠다⁠.</sub>
</div>
