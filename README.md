# PIECE GAME 서버 상태

PIECE GAME 서버를 쓰는 선생님들이 보는 고정 페이지예요. 지금 수업해도 괜찮은지(원활·붐빔·매우 붐빔), 접속 주소, 접속 중인 학생 수, 시간대별 붐빔과 보통 한가한 시간을 보여 줘요.

- 페이지: https://donkey-haw.github.io/piece-game-status/
- `index.html` — 상태 페이지(`main` 브랜치, GitHub Pages로 공개)
- `status` 브랜치의 `status.json` — 게임 서버를 켠 PC의 `tunnel.py`가 주소가 바뀔 때마다 갱신해요
  (`{"url": "...", "online": true, "updated": 1700000000}`)

페이지는 `status.json`의 주소로 `/api/health`를 직접 물어요. 서버가 판단한 붐빔 정도에, 페이지가 직접 잰 응답 속도·실패를 더해 신호등을 정해요(기술 숫자는 화면에 보여 주지 않음). 점검할 때는 `?test=http://서버주소`를 붙여 열 수 있어요.
초대 코드와 방 코드는 이 저장소에 올라오지 않아요.
