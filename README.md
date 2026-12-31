# Mechvibes 한국어판

키보드를 칠 때마다 기계식 키보드 소리를 들려주는 [Mechvibes](https://github.com/hainguyents13/mechvibes)를 한국 사용자에 맞게 고친 버전입니다.

> **비공식 버전입니다.** 원작자는 [Hải Nguyễn](https://github.com/hainguyents13)이며, 이 저장소는 원작자와 관계없이 운영됩니다. 한국어판의 문제는 원본이 아니라 [이 저장소의 이슈](https://github.com/6stary/mechvibes-ko/issues)에 남겨 주세요.

[English README (원본)](README.en.md)

## 원본과 다른 점

| | 원본 | 한국어판 |
|---|---|---|
| 화면 언어 | 영어, 중국어, 스페인어, 튀르키예어 | **한국어** 추가. 한국어 Windows에서는 자동으로 한국어로 시작 |
| 한/영 키, 한자 키 | 소리가 나지 않음 | **소리가 남** (Windows, Linux) |
| 한글 표시 | 기본 글꼴 | 맑은 고딕 등 한글 글꼴 우선, 단어 단위 줄바꿈 |
| 업데이트 | 원본 저장소 | 이 저장소 |

## 설치

[Releases](https://github.com/6stary/mechvibes-ko/releases)에 올라온 설치 파일을 받으세요. 아직 릴리스가 없다면 [Actions](https://github.com/6stary/mechvibes-ko/actions)의 최근 성공한 빌드에서 `windows-release`를 받을 수 있습니다(GitHub 로그인 필요).

- 설치 파일에 서명이 없어 Windows SmartScreen 경고가 나올 수 있습니다.
- 원본 Mechvibes 3과 같은 앱으로 인식되므로, 설치하면 **원본을 대체하고 기존 설정과 사운드 팩을 이어서 씁니다.** 둘을 함께 설치할 수는 없습니다.

## 사용법

1. **홈**에서 키보드와 마우스 사운드 팩을 고릅니다.
2. `Ctrl+Alt+M`으로 언제든 소리를 켜고 끕니다.
3. **배경음**에서 빗소리, 카페 소리 등을 함께 틀 수 있습니다.
4. 사운드 팩은 [Mechvibes 라이브러리](https://mechvibes.com/sound-packs)에서 더 받을 수 있습니다.

언어는 **설정 > 일반 > 언어**에서 바꿉니다.

## 한/영 키 소리

기본 사운드 팩에는 한/영 키와 한자 키 전용 소리가 없습니다. 그래서 같은 자리에 있는 **오른쪽 Alt**와 **오른쪽 Ctrl** 소리를 씁니다. 사운드 팩을 직접 만든다면 `AltRight`와 `ControlRight`에 소리를 지정하세요.

macOS에서는 한/영 전용 키를 아직 지원하지 않습니다.

## 개인정보

원본과 같습니다. 앱을 시작할 때 운영체제 종류와 버전, 앱 버전, 시스템 언어를 원작자의 서버(mechvibes.com)로 한 번 보냅니다. **입력한 키는 보내지 않습니다.** 설치 화면이나 **설정 > 개인정보 보호**에서 끌 수 있습니다.

## 직접 빌드하기

준비물과 명령은 [원본 README](README.en.md#building-from-source)를 참고하세요. Windows 설치 파일은 다음 명령으로 만듭니다.

```powershell
.\scripts\build-windows-installer.ps1
```

## 만든 사람과 라이선스

- 원작: [Hải Nguyễn](https://github.com/hainguyents13)과 [기여자들](https://github.com/hainguyents13/mechvibes/graphs/contributors)
- 한국어 번역: [boranseason](https://github.com/boranseasonnew) ([원본 PR](https://github.com/hainguyents13/mechvibes/pull/247))
- 코드는 [MIT](LICENSE), 기본 사운드 팩은 [CC BY 4.0](soundpacks/LICENSE)입니다. 나머지는 [CREDITS.md](CREDITS.md)에 있습니다.
