# EasyCheat

macOS용 Spotlight 스타일 AI 패널입니다. **F4를 두 번** 누르면 Spotlight 자리에 검색창이 뜨고, ChatGPT · Gemini · Claude에 바로 물어볼 수 있습니다.

AI를 쓰지 않는 것처럼 AI를 사용할 수 있습니다.

**[최신 버전 받기](https://github.com/lackoy/EasyCheat-Releases/releases/latest)** · macOS 13 이상 · Apple Silicon

## 기능

- **F4 두 번으로 열고 닫기**: Spotlight와 같은 위치, 같은 모양, 같은 움직임
- **ChatGPT · Gemini · Claude**: 쓰던 웹 계정으로 로그인하거나 API 키로 연결 (AI마다 따로 선택)
- **답변은 검색창 아래로**: 답이 나오는 대로 창이 아래로 늘어나며 보여 줌
- **도구 버튼**: 이전 답변, 새 대화, AI 전환, 답변 복사
- **Liquid Glass 디자인**: macOS 26의 유리 질감과 물방울처럼 떨어지는 버튼
- **자동 업데이트**: 새 버전이 나오면 앱이 알아서 받아 설치
- **메뉴 막대 앱**: Dock에 아이콘이 없고, 메뉴 막대에서 설정을 엽니다

## 사용법

1. [Releases](https://github.com/lackoy/EasyCheat-Releases/releases/latest)에서 `EasyCheat-<버전>.dmg`를 받아 `EasyCheat`를 `Applications`로 옮깁니다.
2. 처음 열 때 "확인되지 않은 개발자" 경고가 뜨면, **시스템 설정 › 개인정보 보호 및 보안**에서 **그래도 열기**를 누릅니다.
3. **입력 모니터링** 허용 창이 뜨면 EasyCheat를 켭니다. F4 두 번을 알아채는 데만 씁니다.
4. 메뉴 막대 아이콘 › **설정…** 에서 쓸 AI에 로그인하거나 API 키를 넣습니다.
5. 어디서든 **F4를 두 번** 누르고, 질문을 입력한 뒤 ↩를 누릅니다.

| 기능 | 키 |
|---|---|
| 열기 | F4 두 번 |
| 닫기 | F4 두 번 / esc |
| 새 대화 | ⌘N |
| 이전 / 다음 답변 | ⌘↑ / ⌘↓ |
| 답변 복사 | ⌘⇧C |
| AI 전환 | ⌘1 ⌘2 ⌘3 |
| 투명도 | ⌥↑ / ⌥↓ |

## 보안

- **대화와 계정은 내 Mac과 AI 회사 사이에서만 오갑니다.** EasyCheat는 별도 서버가 없고, 대화·계정·사용 기록을 어디에도 보내지 않습니다.
- **API 키는 macOS 키체인에** 저장됩니다. 파일이나 로그에는 남지 않습니다.
- **키 입력은 기록하지 않습니다.** F4가 눌렸는지만 보고, 다른 키는 그냥 넘기며 어디에도 저장하지 않습니다.
- **AI 사이트가 내 Mac을 건드릴 수 없게** 막았습니다. 복사와 링크 열기는 사용자가 직접 눌렀을 때만 동작합니다.
- **업데이트는 서명을 확인**한 뒤에만 설치되고, HTTPS로만 받습니다.

## 기술 스택

- **Tauri 2** (Rust) + macOS WebKit
- **AppKit 네이티브 연동**: Liquid Glass(`NSGlassEffectView`), Spotlight 위치·애니메이션, `CGEventTap` 키 감지
- **Sparkle 2**: EdDSA 서명 자동 업데이트
- **macOS 키체인**: API 키 보관
- 프레임워크 없는 JavaScript / CSS로 만든 패널
