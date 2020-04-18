mutation CreateArt($input: CreateArtInput!) {
  createArt(input: $input) {
    id
    deco
    period
    title
    tech
    introduction
    subtitle
    content
    git_url
    detail_url
  }
}

===============================================================
{
  "input": {
    "deco": "재미로 만든",
    "title": "poker game",
    "period": "2017.11",
		"tech":["Python"],
    "introduction": "저의 첫 프로젝트입니다. 파이썬을 한달 동안 배운 후 2주간 구현하였습니다.",
    "git_url": "https://github.com/horoyoii/poker"
  }
}


===============================================================

{
  "input": {
    "deco": "재미로 만든",
    "title": "리듬 게임",
    "period": "2018.01",
		"tech":["C", "FMOD"],
    "introduction": "C언어를 한달 간 배운 후 만든 CLI 상에서 동작하는 리듬게임입니다.",
    "subtitle": ["Contribute 요청"],
  	"content":["깃허브에 코드를 업로드한 후 세종대학교 오픈소스실습 팀으로부터 contribute요청을 받을 수 있었습니다."],
    "git_url": "https://github.com/horoyoii/RhythmGame"
  }
}

===================================================================
{
  "input": {
    "deco": "같이 만든",
    "title": "Break Secretary",
    "period": "2019.01 ~ 2019.03",
    "tech":["Android", "BLE Beacon", "Firebase"],
    "introduction": "공공 도서관 등 자리가 한정된 공간에서 개인 소유물만 놓아두고 실점유를 하지 않는 경우를 방지하기 위한 어플리케이션입니다. 각각의 자리에 설치된 BLE 비콘으로부터의 신호를 받아 거리를 측정하여 사용자의 현재 상태(실제로 사용중이거나 이탈한 경우 등)를 판단합니다. 이후 제한된 이탈시간 동안 돌아오지 않는다면 자동으로 자리가 반납되는 등 공공장소에서 자리의 실제 점유를 장려하기 위한 어플리케이션입니다.",
    "subtitle" : ["BLE beacon과 Android 연동", "컴포넌트 간의 데이터 동기화"],
    "content" : ["저는 beacon과의 통신을 담당하는 부분을 맡아, AltBeacon Android Library를 사용하여 Foreground service 부분을 개발하였습니다."], ["Firebase 서버와 모바일 앱의 컴포넌트인 Fragment, service 등에서 데이터를 동기화하기 위하여 디자인 패턴을 공부하여여 적용할 수 있었습니다."],
    "git_url": "https://github.com/horoyoii/BreakSecretary",
  }
}

====================================================================
{
  "input": {
    "deco": "필요해서 만든",
    "title": "Resume ver2",
    "period": "2019.09",
    "tech":["React", "GraphQL", "aws-AppSync", "aws-DynamoDB", "aws-CloudWatch", "aws-lambda"],
    "introduction": "graphQL을 활용해보고자 만들게 된 serverless resume 웹 페이지입니다.",
    "subtitle" : ["GitHub Pages를 통한 static contents 배포", "일일 방문자 수 초기화", "aws amplify 라이브러리를 통한 데이터 요청"],
    "content" : ["", "CloudWatch와 Lambda를 통하여 자정마다 일일 방문자 수를 초기화하였습니다.", "aws amplify library를 통해 appSync에서부터 데이터를 쿼리합니다."],
    "git_url": "https://github.com/horoyoii/resume/tree/master"
  }
}


====================================================================
{
  "input": {
    "deco": "필요해서 만든",
    "title": "디렉토리 추적 파일 업로드 시스템",
    "period": "2019.11",
    "tech":["C++", "Inofity"],
    "introduction": "하드디스크를 혼자 교체하다가 데이터를 전부 날린 적이 있습니다. 이를 계기로, 파일을 자동으로 서버에 업로드시켜주는 프로그램을 만들어보고 싶어 개발하게 되었습니다.",
    "subtitle" : ["Polling에서 Pushing으로", "MIME type 파서와 Base64 encoding 오픈소스 사용"],
    "content" : ["이전 개발의 경우 디렉토리를 일정 주기로 스캔하였습니다. 이를 개선하고자 Inotify 서브 시스템을 활용하여 파일 변경 감지에 대한 event를 어플리케이션에서 notify받는 구조로 설계하였습니다.", "Binary 데이터를 전송하기 위하여 MIME Type parser와 Base64 encoding을 위한 오픈소스를 활용하였습니다."],
    "git_url": "https://github.com/horoyoii/Auto-File-HTTP-Sender"
  }
}

====================================================================

{
  "input": {
    "deco": "재미로 만든",
    "title": "MQTT Broker",
    "period": "2020.01",
    "tech":["C++", "epoll", "MQTT"],
    "introduction": "mqtt broker 오픈소스와 클라우드 서비스를 사용한 후 직접 만들어보고자 시작하게 되었습니다. connection은 epoll을 사용하여 처리하였으며, QoS 0까지 지원하는 수준으로 개발하였습니다.",
    "subtitle" : ["Wild card라는 변수", "bit 단위의 조작"],
    "content" : ["Topic tree를 구성하던 중 wild card가 포함된 토픽 문자열을 처리하고자, Trie 구조를 응용하였습니다.", "MQTT 프로토콜은 2Byte라는 경량화된 헤더를 사용합니다. 이를 제어하고 조작하는 과정에서 디버깅을 위하여 Wireshark를 사용하였습니다."],
    "git_url": "https://github.com/horoyoii/MQTT_Broker"
  }
}


====================================================================
{
  "input": {
    "deco": "필요해서 만든",
    "title": "ToDo List",
    "period": "2019.10",
    "tech":["aws-lambda", "aws-dynamodb", "aws-api-gateway", "react"],
    "introduction": "aws lambda를 활용하여 백엔드를 구성하였고, react를 통하여 프론트를 만들었습니다.",
    "git_url": "https://github.com/horoyoii/remind_me_later",
    "detail_url" : "http://advanced-notes-deploy.s3-website.ap-northeast-2.amazonaws.com/"
  }
}


====================================================================
{
  "input": {
    "deco": "같이 만든",
    "title": "학생 관리 시스템",
    "period": "2019.07 ~ 2019.08",
    "tech":["Django", "Google Apps Script", "MySQL"],
    "introduction": "자대 교수님께서 사용하시는 학생 관리 웹 서버 개발에 참여하였습니다. 학생들의 과제 수행 시간을 측정하는 기능을 개발하였습니다.",
    "subtitle" : ["Google Apps Script를 통핸 event function 실행"],
    "content" : ["Google Apps Script는 event와 연결되어 실행되는 FaaS로서, 학생이 survey form을 제출하는 event와 연동하여 이 제출 시점을 백엔드 서버로 전송하게 구현하였습니다."]
  }
}


===================================================================
{
  "input": {
    "deco": "재미로 만든",
    "title": "간단한 로드 밸런서",
    "period": "2020.04 ~ 진행 중",
		"tech":["JAVA 11", "Gradle", "Slf4j + logback"],
    "introduction": "L4 수준의 로드 밸런서로, 동작 방식을 이해하고자 만들고 있습니다.",
    "git_url": "https://github.com/horoyoii/simple-load-balancer"
  }
}

=======================================================================
{
  "input": {
    "deco": "필요해서 만든",
    "title": "스마트 폰으로 노트북 종료시키는 시스템",
    "period": "2019.08",
		"tech":["Go", "gin-gonic", "Android", "EC2"],
    "introduction": "도서관에서 공부하다 노트북을 켜고 자리를 오래 비우는 경우가 종종 있어, 스마트 폰으로 노트북을 종료시키는 어플을 만들었습니다.",
    "subtitle" : ["Long polling을 통한 server push"],
    "content" : ["학교망 내에서 노트북을 사용했기에, aws의 중개 서버로부터 노트북의 데몬 프로세스가 Long polling으로 종료 명령을 받게 구성하였습니다."],
    "git_url": "https://github.com/horoyoii/shutdown"
  }
}


==============================
