# 피아노 연주회 OOC

캐릭터 채팅용 OOC 변환 페이지예요. 캐릭터에게 피아노 독주곡(오른손 선율, 왼손 코드, 반주 형태, 셈여림, 가사)을 OOC로 받아 붙여넣으면, 무대 위 그랜드 피아노 건반이 눌리며 연주돼요.

## 올리는 법 (GitHub Pages)
1. 이 폴더의 파일을 저장소에 그대로 올려요. `index.html`, `piano/`, `vendor/`가 같은 위치에 있어야 해요.
2. 저장소 Settings → Pages → Branch를 `main` / `(root)`로 정하고 저장해요.
3. 잠시 뒤 `https://아이디.github.io/저장소이름/`에서 열려요.

`index.html`을 컴퓨터에서 더블클릭해 열면 피아노 소리 파일을 못 불러올 수 있어요. GitHub Pages처럼 웹 주소로 열어 주세요.

## 사용한 것
- 피아노 소리: [tonejs-instruments](https://github.com/nbrosowsky/tonejs-instruments) 녹음 샘플 (MIT, Nicholaus P. Brosowsky)
- 영상 묶기: [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) 5.1.3 (MIT, Vanilagy)
- 글꼴: Pretendard, Nanum Myeongjo (웹에서 불러옴)
