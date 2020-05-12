Welcome to the ac68u_TM-AC1900 wiki!

-------------ssh 되는 1703버전으로 바꾸기---------------
 
공유기가 인터넷에 연결된 상태여야 합니다
 
먼저 아수스 정펌 올리셨던 분들이라면 많이 보셨을
TM-AC1900_3.0.0.4_376_1703.trx를
files12345.zip파일로 압축해서 비어있는 usb에 넣고 usb를 공유기에 끼워줍니다
이때, usb는 fat32포맷으로 되어있어야 하며, 이름이 없어야 합니다
 
그 후 [크롬]으로 192.168.29.1로 접속하여 공유기 [설정]창으로 들어가서 [네트워크 도구]로 갑니다
 
[네트워크 도구]창에서 빈곳에 우클릭하면 맨 밑에 [검사]가 뜨는데 눌러주면 소스수정하는 페이지가 뜰겁니다
 
소스수정하는 페이지에서 [Console] 탭으로 갑니다
 
 
 
[Console]창에서 명령어가 제대로 실행되는지 확인하기 위해
 
validForm = function(){document.form.SystemCmd.value = "ping\necho hello world";return true;}
넣고 엔터 친 다음 공유기 네트워크 도구창에 있는 네트워크 진단 실행을 눌러줍니다
그러면 hello world 라고 출력이 뜬다면 명령어가 실행이 되는겁니다
 
모든 명령어는 실행하면 네트워크 진단 실행 버튼이 잠시 비활성화되는데
기다렸다가 다시 활성화 된 다음에 다음 명령어를 실행하셔야합니다
 
 
 
그러면 이제
validForm = function(){document.form.SystemCmd.value = "ping\nmount -t tmpfs tmpfs userRpm";return true;}
넣고 엔터 후 네트워크 진단 실행클릭
정상적이면 빈칸이 나옵니다
 
validForm = function(){document.form.SystemCmd.value = "ping\nmount";return true;}
넣고 엔터 후 네트워크 진단 실행클릭
정상적이면 뭔가 길게 나옴
 
validForm = function(){document.form.SystemCmd.value = "ping\ncp -a . userRpm";return true;}
넣고 엔터 후 네트워크 진단 실행클릭
cp: recursion detected, omitting directory "./userRpm"이면 정상 진행 중, 오래걸림(15초?)
 
validForm = function(){document.form.SystemCmd.value = "ping\nmount --move userRpm .";return true;}
넣고 엔터 후 네트워크 진단 실행클릭
빈칸 나옴
 
validForm = function(){document.form.SystemCmd.value = "ping\nmount";return true;}
넣고 엔터 후 네트워크 진단 실행클릭
뭔가 길게 나옴(아까 긴거랑 비슷)
 
validForm = function(){document.form.SystemCmd.value = "ping\nservice restart_httpd";return true;}
넣고 엔터 후 네트워크 진단 실행클릭
Done. 나옴
 
validForm = function(){document.form.SystemCmd.value = "ping\nwget -A txt -r -nH -nd --no-check-certificate tmac1900.weebly.com";return true;}
넣고 엔터 후 네트워크 진단 실행클릭
뭔가 ok도 있고 글자가 많이 나옴
 
만약 명령어가 실패한다면 처음 명령어부터 다시 해보시길 바랍니다
처음 명령어부터 다시 해도 안되면 공유기 초기화 후 해보시기 바랍니다
초기화 : 공유기설정-관리-복원/저장/설정업로드-공장초기값-복구
 
 
 
validForm = function(){document.form.SystemCmd.value = "ping\n. u.txt "+encodeURIComponent('find /tmp/mnt -name files12345.zip').replace(/%/g,'..');return true;}
넣고 엔터 후 네트워크 진단 실행클릭
usb에 넣었던 zip파일의 경로가 나옴, 결과 중 sda1은 usb메모리 이름 없을 때이고, 이름이 있으면 다르게 나옴
 
validForm = function(){document.form.SystemCmd.value = "ping\n. u.txt "+encodeURIComponent('unzip -o /tmp/mnt/sda1/files12345.zip').replace(/%/g,'..');return true;}
넣고 엔터 후 네트워크 진단 실행클릭, 아까 경로가 다르게 나온 경우는 문장의 경로 수정
archive 어쩌고 나오면 성공
 
validForm = function(){document.form.SystemCmd.value = "ping\nmtd-write2 TM-AC1900_3.0.0.4_376_1703.trx linux";return true;}
넣고 엔터 후 네트워크 진단 실행클릭
네트워크 버튼 돌아오고 20초쯤? 있다가 linux: CRC OK 뜸
 
 
 
그상태서 잠시 기달리시고 NVRAM 초기화를 합니다
공유기를 끄고 WPS버튼을 누른 상태로 전원 온 하면 한 20초 후에 전원 불빛이 깜빡입니다
그러면 누르고 있던 WPS버튼을 떼주시면 됩니다
 
초기화가 다 되고 공유기가 다시 부팅되고 192.168.29.1 접속하시면 1703으로 다운 그레이드 된 모습을 보실 수 있을 겁니다
그 후에는 정펌 올리는 방법 검색해서 찾아보시고 올리시면 됩니다