# PIECE GAME 서버 상태

PIECE GAME 서버가 켜져 있는지, 지금 접속 주소가 무엇인지 보여 주는 고정 페이지예요.

- 페이지: https://donkey-haw.github.io/piece-game-status/
- `index.html` — 상태 페이지(`main` 브랜치, GitHub Pages로 공개)
- `status` 브랜치의 `status.json` — 게임 서버를 켠 PC의 `tunnel.py`가 주소가 바뀔 때마다 갱신해요
  (`{"url": "...", "online": true, "updated": 1700000000}`)

페이지는 `status.json`의 주소로 `/api/health`를 직접 물어서 켜짐·접속 중인 학생 수를 보여 줘요.
초대 코드와 방 코드는 이 저장소에 올라오지 않아요.
