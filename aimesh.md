--------------aimesh-------------------
여기저기 찾아다닌 글들에서는 공유기 하나만 아래 작업 해도 메쉬 사용가능하다고 써있는데
저의 경우는 공유기 하나만 해보니 라우터로도 노드로도 안되더라구요
두 개 다 하니 노드 찾을 수 있었습니다
 
 
라우터 설정으로 갑니다
(유선/무선 상관없고 인터넷 연결 상태도 별로 관계 없는 것 같습니다)
 
[관리], [시스템], [Enable SSH], [예], [적용]
 
 
putty 와 winSCP를 엽니다(winSCP 왼쪽 창은 다운받은 파일들이 들어있는 폴더로 맞춰둡니다)
 
putty에

cat /dev/mtd0 > backup_cfe.bin

를 입력합니다
 
winSCP에서 오른쪽을 새로고침해서 방금 4번에서 올린 backup_cfe.bin 파일이 있는지 확인합니다
 
그 backup_cfe.bin 파일을 왼쪽으로 옮깁니다
 
 
https://cfeditor.pipeline.sh/

에 들어가서 왼쪽 Original CFE 아래의 버튼을 눌러 방금 받은 파일을 업로드하고,
Source CFE 아래를 1.0.2.0 US AiMesh으로 맞춘후
오른쪽의 Target CFE 아래에 있는 버튼을 눌러 다운로드 합니다
 
다운받은 파일과 mtd-write 파일을
winSCP를 통해 기기로 넣어 줍니다(오른쪽으로 보냅니다)
 
 
 
putty에서 다음을 차례로 입력합니다

chmod u+x mtd-write

./mtd-write new_1.0.2.0_am.bin boot

mtd-erase2 nvram

reboot

 
 
 
하고 나면 잠시후 putty winSCP 둘 다 연결이 끊어지고
한 5분쯤 지나면 다시 연결이 됩니다
 
두 번째 공유기에서 1~10을 한번더 합니다
(인터넷에 파일 업로드하는거 새로 해야 합니다 아까 만든 파일 쓰면 안됩니다)
 
인터넷 달린 공유기를 라우터(메인), 안달린 공유기를 노드(서브)
노드를 켜서 노드 모드로 들어가고 라우터에서 검색합니다...끝!!
 
 
 
출처1 : https://www.clien.net/service/board/lecture/11678246
파일변환 출처 : https://cfeditor.pipeline.sh/
출처2 : http://www.ppomppu.co.kr/zboard/view.php?id=nas&no=29608
 
글 써주신 클리앙의 macdeutsche님 감사합니다