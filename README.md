# ASAP 회의 플러그인 · 티로 회의록 연결

회의에서 정한 걸 AI에 맡길 때마다 회의록을 복사해 붙이고 배경을 다시 설명하죠. 이 플러그인을 설치하면 티로 회의록이 Claude Code에 바로 연결돼요. 티로 MCP 서버가 플러그인에 같이 들어 있어서, 티로 계정으로 로그인하면 바로 써요. 회의 전 준비부터 끝난 뒤 정리까지 이어서 맡길 수 있어요.

- `/asap-tiro:connect` 연결 확인. 로그인이 안 됐으면 순서를 안내하고, 되면 최근 노트 제목으로 확인해요.
- `/asap-tiro:prep` 회의 전 준비. 티로의 지난 회의록·위키로 브리핑과 "결정할 것부터" 안건을 짜고, 참석자 이름·용어를 티로 단어장에 미리 넣어 이번 회의가 더 정확히 받아 적혀요.
- `/asap-tiro:organize` 결정·할 일 정리. 회의마다 티로 노트 안에 "결정·할 일" 문서를 만들고, 담당·마감이 빠진 일을 따로 표시한 뒤 노트를 티로 폴더에 모아요.
- `/asap-tiro:draft` 회의에서 정한 대로 초안. 회의 노트 안에 티로가 초안 문서를 바로 만들게 하고, 회의에서 정한 방향·조건대로 다듬어요.
- `/asap-tiro:report` 주간·월간 보고서나 스탠드업 메모. 회의마다 티로 "보고서" 문서를 만들어 묶고, 각 회의의 티로 공유 링크를 붙여요.
- `/asap-tiro:mirror` 내 회의 습관 돌아보기. 티로 화자 추천으로 내 목소리를 확정하고, 말한 비율·결론을 미룬 순간·결정으로 끝났는지를 실제 대목과 함께 보여 줘요.
- `/asap-tiro:why` 왜 이렇게 정했는지 회의록과 위키에서 근거와 함께 찾아요.
- `/asap-tiro:apply` (개발자용) 회의에서 확정한 결정을 코드에 반영하고, 커밋 메시지에 이유를 남겨요.

티로 API·MCP는 모든 요금제에서 추가 요금 없이 써요. 위키는 프로 요금제부터 열려요.

## Claude에게 설치 맡기기

PC에서 Claude 앱의 Code 탭(또는 터미널 Claude Code)을 열고 아래 글을 붙여 넣어요. 명령을 실행해도 되는지 물으면 허용해 주세요.

```
ASAP이 만든 Claude Code 플러그인 asap-tiro를 내 컴퓨터에 설치해 줘. 공식 저장소는 https://github.com/aiasapkr/asap-tiro 야.
1. 터미널에서 아래 두 줄을 차례로 실행해 줘.
   claude plugin marketplace add aiasapkr/ASAP-Lab
   claude plugin install asap-tiro@asap-themes
2. 끝나면 "Claude 앱을 껐다 켠 뒤 새 세션에서 /asap-tiro:connect 를 입력해 보세요"라고 알려 줘.
- 위 주소 말고 다른 곳에서 받지 마. 관리자 권한(sudo)은 쓰지 마.
- claude 명령이 없다고 나오면 설치한 척하지 말고 나에게 알려 줘.
```

## 직접 설치하기

```
claude plugin marketplace add aiasapkr/ASAP-Lab
claude plugin install asap-tiro@asap-themes
```

앱을 종료했다가 다시 켜고(맥은 Cmd+Q) 새 세션에서 입력해요.

```
/asap-tiro:connect
```

Claude 앱이면 "연결" 버튼, 터미널이면 `/mcp`에서 **plugin:asap-tiro:tiro**를 골라 티로 계정으로 로그인해요. 권한 화면에서 읽기만 허용하면 결과는 대화창에만 나와요. 결정·초안·보고서를 티로 안에 남기려면 쓰기까지 허용해요. 티로에 쓰기 전에는 매번 먼저 물어요.

## 바로 쓰는 요청 문장

```
「주간 제품 회의」에서 정한 걸 이 프로젝트에 반영해 줘. 커밋 메시지엔 그렇게 정한 이유도 남겨 줘.
비밀번호 최소 길이를 왜 10자로 정했는지 회의록이랑 위키에서 찾아 줘.
지난주 회의에서 나한테 떨어진 할 일만 모아 줘.
내일 주간 회의 준비해 줘. 결정할 것부터 안건 짜 줘.
지난주 회의들로 주간 보고서 써 줘.
오늘 회의 결정 사항만 정리해서 「팀 회의」 폴더에 모아 줘.
주간 회의에서 정한 대로 카드뉴스 초안 써 줘. 표지 문구랑 장별 제목만.
```

## 플러그인 없이 연결하기

티로 개발자 문서의 Claude Code 설정과 같아요.

```
claude mcp add --transport http tiro https://mcp.tiro.ooo/mcp
```

Claude 앱·Codex·Cursor 설정은 [티로 개발자 문서](https://docs.tiro.ooo/ko/developers/mcp/setup)에 있어요.
