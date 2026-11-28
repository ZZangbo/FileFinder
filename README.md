# FileFinder

FileFinder는 Mac 메뉴 막대에서 여는 문서 검색 앱입니다. 내 Dropbox에서는 파일 이름과 경로를, 직접 선택한 Mac 폴더에서는 문서 본문을 검색합니다.

## 어디에 있는 파일인지 기억나지 않을 때

- **Dropbox**에 연결하면 Mac에 동기화하지 않은 폴더 안의 파일도 이름이나 경로로 찾을 수 있습니다. 검색할 때 파일 본문을 내려받지 않습니다. 지원 범위는 연결한 개인 Dropbox의 파일 목록입니다.
- **이 Mac**에서 ‘내용’을 선택하고 문서에 나온 말을 입력하면 일치한 문구와 문단이나 페이지 위치를 볼 수 있습니다.
- **두 파일 비교**에서는 첫 파일을 기준으로 고정하고 다른 파일을 선택합니다. 두 파일에서 추가, 삭제, 변경된 줄과 원래 위치가 표시됩니다. 본문 전체를 읽을 수 있는 문서에 제공하며 서식이나 이미지의 변화는 비교하지 않습니다.

예를 들어 두 회의 자료에서 ‘검토일’을 찾은 뒤 본문을 비교하면, 첫 문단 둘째 줄의 날짜가 10월 8일에서 9일로 바뀐 것을 확인할 수 있습니다.

## 다운로드

**Apple Silicon(M 시리즈) Mac용 공개 베타**입니다. [FileFinder 0.1.1 다운로드](https://github.com/ZZangbo/FileFinder/releases/download/v0.1.1/FileFinder-0.1.1-arm64.dmg)

DMG를 열고 **FileFinder**를 **Applications(응용 프로그램)** 폴더로 드래그하세요. 응용 프로그램에서 처음 실행한 뒤 메뉴 막대의 FileFinder를 눌러 검색창을 엽니다.

macOS 13 이상을 대상으로 빌드했으며 macOS 27.2의 Mac Studio에서 확인했습니다. 설치 파일에는 Developer ID 서명과 Apple 공증 티켓이 포함되어 있습니다. [릴리스 설명과 SHA-256](https://github.com/ZZangbo/FileFinder/releases/tag/v0.1.1)

## HWP 형식 안내

본 제품은 한컴의 HWP 문서 파일(.hwp) 공개 문서를 참고하여 개발하였습니다.
