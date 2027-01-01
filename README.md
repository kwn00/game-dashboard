# DEV ARCADE

FRIDAY DEPLOY · CODE FREEZE · HOTFIX RELOAD(beta) 픽셀 게임과 WEBHOOK · SCOPE CREEP · 오리가 했습니다 3D 게임 바로가기 대시보드. 빌드 없는 정적 사이트로 Vercel에 그대로 배포합니다.

- 썸네일 다시 생성: `node tools/make-thumbs.mjs`
- Vercel: 저장소 Import → Framework Preset `Other`, Build Command 비움, Output Directory `.`
- 3D 게임 썸네일(`thumbs/webhook.jpg`, `thumbs/scope-creep.jpg`)은 각 게임 저장소의 OG 이미지(1200×630) 사본
- `thumbs/the-duck-did-it.jpg`는 OG 이미지가 없어서 게임 첫 화면을 1200×630으로 찍은 것 (제목만 남기고 버튼은 숨김)
