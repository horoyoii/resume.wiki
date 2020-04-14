
#### 1. 웹 콘솔에서 "리소스 생성"  
![image](https://user-images.githubusercontent.com/34915108/79189018-9da23b00-7e5b-11ea-87d8-daee4c1c9e49.png)  

#### 2. 새 유형 정의에서 추가할 리소스 정의  
![image](https://user-images.githubusercontent.com/34915108/79189042-af83de00-7e5b-11ea-890b-8f1c9bec0a6c.png)  
 

#### 3. 로컬 디렉토리에서 amplify codegen 실행  
  
 * 클라우드에서 변견된 리소스 정보를 **자동으로 fetch**하여, graphQL의 코드를 로컬에 생성한다.
```
amplify codegen
```

![image](https://user-images.githubusercontent.com/34915108/79189170-07bae000-7e5c-11ea-9271-f84944a26ce8.png)  

  * 이를 통해, [로컬 디렉토리 / graphql 폴더] 밑에 queries, mutation, subscription 파일이 생성된다.  

 
