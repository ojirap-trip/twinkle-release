# 트윙클 LAB

우마무스메의 경기 조건에 맞춰 주자와 스킬 조합을 비교하는 Windows용 비공식 시뮬레이션 도구입니다. 같은 코스에서 편성을 바꿔 여러 번 달리고, 승률과 스킬 효과가 어떻게 달라지는지 확인할 수 있습니다.

## 설치와 첫 실행

[**Windows 설치 파일 다운로드**](https://github.com/ojirap-trip/twinkle-release/releases/latest/download/TwinkleLab-Setup.exe) · [릴리스 목록과 체크섬](https://github.com/ojirap-trip/twinkle-release/releases)

1. Windows 10 또는 11의 64비트 PC에서 최신 정식 릴리스의 **TwinkleLab-Setup.exe**를 받습니다. GitHub 계정이나 별도 Python 설치는 필요하지 않습니다. .NET Framework 4.8 환경을 기준으로 합니다.
2. 설치 파일을 실행한 뒤 바탕 화면의 **트윙클 LAB 공개판**을 엽니다. 기본 브라우저에서 내 PC의 `127.0.0.1:8766` 화면이 열립니다.
3. 코스와 경기 조건을 선택하고 주자를 등록하거나 가상 편성을 만듭니다. 스킬을 바꾸면서 여러 경기의 결과를 비교해 보세요.
4. 공략은 직접 입력하거나 호환되는 파일을 가져올 수 있습니다. 공유할 때는 내보낼 항목과 본문, 출처 주소를 확인해 주세요.

## 업데이트와 보관함

- 실행할 때 GitHub에서 새 버전을 확인합니다. 브라우저만 닫으면 로컬 서버가 남아 있을 수 있습니다. 시작 메뉴의 **트윙클 LAB 공개판 종료**를 누른 후 다시 열면 업데이트를 확인합니다.
- 주자와 보관함은 이 PC의 `%LOCALAPPDATA%\TwinkleLabPublic\data`에 저장합니다. 화면 설정 중 일부는 브라우저 프로필에 저장됩니다. PC를 옮기거나 앱을 지우기 전에는 앱을 완전히 종료하고 필요한 자료를 백업하세요.
- 업데이트 요청에 주자, 캡처, 공략, 로그를 첨부하지 않습니다. 설치된 버전은 인터넷에 연결되지 않아도 사용할 수 있습니다.

## 출처와 권리

Cygames 및 카카오게임즈와 무관한 비공식 도구입니다. 모의 결과는 실제 경기의 승률을 보장하지 않습니다. 게임의 상표, 캐릭터, 일러스트 및 데이터 권리는 각 권리자에게 있습니다.

레이스 계산에는 [GlobalSim](https://github.com/daftuyda/GlobalSim) v77의 로컬 수정본을 사용합니다. Void (daftuyda)와 기여자들의 원 저작권 고지 및 AGPL-3.0-only 라이선스, 수정 엔진 소스와 빌드 명령을 앱에 동봉합니다. 앱의 GlobalSim 링크에서 확인할 수 있습니다.

이미지와 자료에는 UmamusumeDB, uma-jp-build-advisor, GameTora, BWIKI 등이 사용됩니다. OCR은 Tesseract.js를 사용합니다. 구성요소별 이용 조건과 출처는 설치본의 `app/public/legal/PUBLIC_NOTICES.txt`와 관련 고지를 확인하세요.
