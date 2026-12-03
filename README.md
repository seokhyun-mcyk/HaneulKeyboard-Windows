# 하늘키보드 (두벌식) Windows판

한글 모드 그대로 영어까지 치는 한글 입력기예요.

> **원작: [하늘키보드(macOS)](https://github.com/Hyunjin-Cho/HaneulKeyboard) · © 2026 Hyunjin Cho**
>
> **Windows 이식·배포: HOLESTORE** · 원작의 입력 엔진을 C++로 옮겨 Windows 입력기(TSF)로 만든 비공식 이식판이에요.

| 이렇게 치면 | 이렇게 돼요 |
|---|---|
| `메ㅔㅣㄷ` + Space | `apple` |
| `how ㅁㄱㄷ you` | `how are you` |
| 바뀐 단어 뒤에서 **Shift+Space** | 방금 바뀐 단어를 되돌려요 |
| `10` + `ㅏㅎ` + Space | `10kg` |
| `/help` | 슬래시 뒤에는 바로 영어, Space·Enter 뒤에는 한글로 |
| **Caps Lock** | 한글 ↔ 영어 (길게 누르면 대문자 고정) |

## 설치

### AI 에이전트에게 설치 맡기기
이 PC에서 프로그램을 실행할 수 있는 AI 에이전트에게 아래 문장을 보내세요. 채팅만 가능한 AI를 쓴다면 아래의 ‘직접 설치’를 따라 주세요.

```
https://raw.githubusercontent.com/seokhyun-mcyk/HaneulKeyboard-Windows/main/INSTALL_FOR_AI_AGENTS.md 를 읽고 그대로 따라서 이 컴퓨터에 하늘키보드를 설치해줘.
```

중간에 "이 앱이 디바이스를 변경할 수 있도록 허용하시겠어요?" 창이 뜨면 [예]를 눌러 주세요.

### 직접 설치
1. [Releases](https://github.com/seokhyun-mcyk/HaneulKeyboard-Windows/releases/latest)에서 `HaneulKeyboard_Windows_<날짜>.zip` 을 받아 압축을 풀어요.
2. `설치.cmd` 를 더블클릭해요. 파란 "Windows의 PC 보호" 창이 뜨면 [추가 정보] → [실행], 관리자 승인 창에서 [예].
3. 재시작하면 모든 프로그램에 적용돼요. 지울 때는 `제거.cmd`.

## 알아두기
- 64비트 Windows 10/11 전용이에요. 서명 없는 개인 제작 프로그램이라 Windows나 백신이 경고할 수 있어요.
- 입력한 내용은 어디에도 보내지 않아요(입력기에 인터넷 기능이 없어요).
- Microsoft 한글 입력기는 그대로 남겨 둬요. Win+Space 로 바꿀 수 있어요.
- 엔진은 원작 Swift 코드를 C++로 1:1 옮겼고, 원작 테스트 188,051개를 모두 통과해요.

## 라이선스
원작 앱 코드에는 [Apache License 2.0](LICENSE)이 적용돼요. 원작자의 [저작권 고지](NOTICE)와 [이전 MIT 배포분 고지](LICENSES/HaneulKeyboard-MIT-legacy.txt)를 보존해요. 함께 배포하는 사전 데이터에는 각 자료의 라이선스가 적용돼요. 출처와 조건은 [감사의 글](ACKNOWLEDGEMENTS.md)에서 확인할 수 있어요.
