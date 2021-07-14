유투브 영상 control bar 에서 영상 시청 현황 bar 를 seek bar이라고 한다. 

seek bar를 구현하기 위해 영상 시작 시간, 끝시간을 알아야? 한다. (range를 설정하기 위해)
시작 시간을 0으로 설정하면 되고, 영상의 끝시간을 알기 위해선 youtube API 를 사용하면 된다.

필자는 Youtube Data API: videos 부분의 구글 공식 문서를 통해 끝시간을 찾아내었다.
https://developers.google.com/youtube/v3/docs/videos

contentDetails.duration는 영상 총 시간을 아래와 같은 형식으로 표현하여 string 문자열 값을 반환해준다. 
-> "For example, a value of PT15M33S indicates that the video is 15 minutes and 33 seconds long."
string 값을 적절히 정규식으로 처리하여 총 시간을 초 단위로 계산하면 된다.


reference:
https://stackoverflow.com/questions/15596753/how-do-i-get-video-durations-with-youtube-api-version-3