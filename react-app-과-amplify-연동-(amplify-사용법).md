
#### amplify란?  

  * aws에서 제공하는, javascript 라이브러리로서 client 코드에서 aws 클라우드 서비스에 접근할 수 있는 기능을 제공.  
  * 웹 콘솔에서 먼저 스키마를 작성하는 것보다, aws amplify를 통해 로컬 작업 후 클라우드로 프로비저닝하는 것이 편한다.  

#### 1. npm을 통한 aws-amplify-cli 설치  
```
npm install -g @aws-amplify/cli
```

#### 1.1. aws account 등록  
[영상 링크](https://s3.us-east-2.amazonaws.com/amplify-get-started-video/amplifyclisetup.mp4)  
  * aws configure을 통하여, aws 계정 인증 후 사용자를 생성 및 등록  

```
aws configure
```



#### 2. amplify 초기화를 통한 해당 프로젝트에 등록  
```
amplify init
```

#### 3. 클라이언트 프로젝트에서 사용할 API 선택  
이 때, REST를 사용할지, GraphQL을 사용할지 선택할 수 있다.  
이후 여러 설정을 할 수 있다.  
```
amplify app api

Please select from one of the below mentioned services: GraphQL
Choose an authorization type for the API: API Key
Do you have an annotated GraphQL schema? N
Do you want a guided schema creation? Y
What best describes your project: One-to-many relationship (e.g., “Blogs” with “Posts” and “Comments”)
Do you want to edit the schema now? Y
```

#### 4. 로컬에 생성한 "graphQL 스키마" 를 aws 클라우드 서비스로 업로드한다.  

```
amplify push
```

#### 5. 이후 aws appsync 웹 콘솔에 접속 시 관리할 수 있다.  



[aws amplify](https://pusher.com/tutorials/serverless-react-native-aws-amplify)  
