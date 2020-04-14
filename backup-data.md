experience

```
mutation CreateExperience($input: CreateExperienceInput!) {
  createExperience(input: $input) {
    id
    title
    subtitle
    content
    period
  }
}
```

```
{
  "input": {
    "title": "프로그래밍 블로그 운영",
    "subtitle": "구독자 288명 / 월 평균 방문자 10,000명",
    "content": "단순히 기억을 기록하는 곳을 넘어, 다양한 개발자 이웃들과 소통하는 공간입니다.",
		"period": "2017.11 ~ "
  }
}
```

```
{
  "input": {
    "title": "멋쟁이 사자처럼",
    "subtitle": "웹 프로그래밍 스터디",
    "content": "웹 개발 동아리를 통해 RubyOnRails를 바탕으로 웹 프레임워크 및 MVC 패턴, 웹 동작 방식 등을 익힐 수 있었습니다.",
    "period": "2018.03 ~ 2018.12"
  }
}
```

```
{
  "input": {
    "title": "성균 튜터링",
    "subtitle": "시스템 프로그래밍 과목 튜터 활동",
    "content": "시스템 프로그램 전공 과목의 튜터로서, 튜티 3명을 가르쳤던 경험이 있습니다. 저 역시 해당 과목에 대한 깊은 이해를 할 수 있었던 기회였습니다.",
    "period": "2018.09 ~ 2018.12"
  }
}
```

```
{
  "input": {
    "title": "산학 협력 프로젝트",
    "subtitle": "알티캐스트 사",
    "content": "알티캐스트 기업에서 안드로이드 TV용 어플리케이션 개발에 참여하였습니다.저는 SQLite와 어플리케이션을 연결하는 DBHelper 개발을 수행하였습니다.",
    "period": "2018.07 ~ 2018.08"
  }
}
```

```
{
  "input": {
    "title": "삼성SDS 알고리즘 특강",
    "subtitle": "2주 간의 알고리즘 전략 공부",
    "content": "삼성 SDS 알고리즘 특강(심화반)을 수료하였습니다.",
    "period": "2019.01 ~ 2019.01"
  }
}
```

```
{
  "input": {
    "title": "LMS 개발 참여",
    "subtitle": "Flipped class에서 사용할 학생 관리 시스템",
    "content": "자대 교수님께서 학생 관리에 사용하실 웹 서버 제작에 참여하였습니다.저는 학생들의 숙제 수행 시간을 추적하는 서비스를 개발하였습니다.",
    "period": "2019.07 ~ 2019.08"
  }
}
```


```
{
  "input": {
    "title": "현장 실습",
    "subtitle": "사이버테크프렌즈",
    "content": "사이버테크프렌즈 사에서 Smart Factory 내의 Edge Computing 도입을 위한 EdgeX Foundry 연구 및 개발을 수행하였습니다.",
    "period": "2019.06 ~ 2019.09"
  }
}
```

```
{
  "input": {
    "title": "NPC",
    "subtitle": "교내 알고리즘 동아리",
    "content": "교내 알고리즘 동아리인 NPC에서 활동하였습니다. 매주 목요일, 새로운 알고리즘 기법을 익힌 후 문제 풀이에 적용하였습니다. 이를 통해 다양한 알고리즘 기법을 익혔습니다",
    "period": "2018.09 ~ 2018.12"
  }
}
```


## Projects  

```
mutation CreateProject($input: CreateProjectInput!) {
  createProject(input: $input) {
    id
    decoration
    period
    title
    tech
    introduction
    content {
      id
      title
      content
    }
    git_url
    detail_url
  }
}
```


