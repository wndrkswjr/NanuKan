# 나누칸 (NanuKan)

**나눈 칸도, 나누기 전의 큰 칸도 설정을 바꾸지 않고 바로 쓰는 윈도우 화면 분할 프로그램**

[English](#english)

![창을 끌면 칸이 나타나는 모습](images/overlay.png)

## 무엇이 다른가요?

4칸 중 한 칸을 다시 좌우로 나누면, 보통은 원래의 큰 칸이 사라집니다. 나누칸에서는 큰 칸과 작은 칸이 함께 남습니다.

| 창을 놓는 곳 | 결과 |
|---|---|
| 작은 칸 | 나눈 칸 크기 |
| **노란 바** | 나누기 전의 큰 칸 크기 |
| **초록색 "전체"** | 모니터 전체 (최대화) |

## 기능

- 모니터마다 따로, 원하는 만큼 칸 나누기
- Shift로 여러 칸을 골라 합치기, 경계선 끌어서 크기 조절, 되돌리기
- 창을 끄는 동안 어느 모니터인지 번호로 표시
- 한국어, 영어, 중국어(간체·번체), 일본어, 러시아어, 스페인어, 포르투갈어, 독일어, 프랑스어
- 설치 없이 실행, 광고 없음, 인터넷 연결 없음

![설정 화면](images/settings.png)

## 사용 방법

1. [Releases](../../releases/latest)에서 `NanuKan.exe`를 받아 실행합니다.
2. 칸을 클릭하고 오른쪽 버튼으로 나눕니다.
3. 창의 제목 표시줄을 잡고 화면 가장자리로 끌거나, Shift를 누른 채 끕니다.
4. 원하는 칸 위에서 놓습니다.

| 끄는 중에 누르는 키 | 동작 |
|---|---|
| Shift | 가장자리까지 가지 않아도 칸 표시 |
| Ctrl | 지나간 칸을 합쳐서 크게 배치 |
| Alt 또는 Esc | 칸에 맞추지 않음 |

설정 창을 닫아도 시계 옆 트레이에서 계속 동작합니다.

## 알아 두세요

- **"Windows의 PC 보호" 창이 뜰 수 있습니다.** 서명이 없는 개인 제작 프로그램이라 그렇습니다. **추가 정보 → 실행**을 누르면 됩니다. 걱정되시면 Releases에 적힌 SHA-256과 VirusTotal 결과를 확인해 주세요.
- 실행 중에는 윈도우 기본 화면 분할(가장자리로 끌기)이 꺼지고, 종료하면 다시 켜집니다.
- 관리자 권한으로 실행된 창은 나누칸도 관리자 권한으로 실행해야 옮길 수 있습니다.
- 필요 환경: Windows 10(1803 이후) 또는 Windows 11
- 지우려면 자동 실행을 끄고 프로그램을 완전히 종료한 뒤 `NanuKan.exe`를 삭제하세요.

## 문의와 오류 제보

[Issues](../../issues)에 남겨 주세요. 오류라면 윈도우 버전, 모니터 수와 해상도, `%APPDATA%\NanuKan\error.log` 내용을 함께 적어 주시면 도움이 됩니다.

[개인정보 처리방침](PRIVACY.md) · [이용 조건](LICENSE.txt)

---

## English

**Split your screen into zones, and keep using the original large zone after you split it.**

When you split one quarter of your screen again, most tools lose the original quarter. NanuKan keeps both.

| Drop a window on | Result |
|---|---|
| A small zone | Fills that zone |
| **The yellow bar** | Fills the original zone, as it was before splitting |
| **The green "Full" box** | Maximizes on that monitor |

- Separate layout for each monitor, split as finely as you need
- Merge zones, drag borders, undo
- Monitor numbers shown while dragging
- 10 languages, no installation, no ads, no internet connection

**How to use:** download `NanuKan.exe` from [Releases](../../releases/latest), run it, then drag a window to the screen edge or hold Shift while dragging.

**Good to know:** the app is not code-signed, so Windows may show "Windows protected your PC". Choose **More info → Run anyway**. While NanuKan is running, Windows' own snapping by dragging to the edge is turned off; it comes back when you quit.

Requires Windows 10 (1803 or later) or Windows 11. [Privacy policy](PRIVACY.md) · [Terms](LICENSE.txt)
