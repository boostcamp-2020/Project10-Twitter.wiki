## BE

### multer 사용하지 못한 이유
- 이미지를 저장하기 위해 express 에서 multer 미들웨어를 사용하여 이미지 파일을 변환하고 저장해줘서, req.file에 담아서 보내준다.
- 그러나 현재 apollo-server을 사용하고 있어 부분적으로 미들웨어를 적용하지 못한다.
- 따라서 multer을 사용하지 않고 이미지 업로드 하는 방법을 찾아 보았다.
### 이미지 파일 서버로 전송하기
- 이미지 파일을 보내려면 form-data를 사용해야 한다.
- graphql을 사용하여 form-data를 보내는 방법
key: operations 

`{"query":"mutation ($file: Upload!)  {\n  single_upload (file: $file) {img_url}\n}"}`

key: map

`{"0": ["variables.file"]}`

key: 0

`img 파일 업로드 하기`

![캡처](https://user-images.githubusercontent.com/46195613/100815497-6f737900-3487-11eb-9b15-14108461fb5f.PNG)

- map 객체의 key값과 img 파일의 key값을 동일하게 해줘야 한다.

### 이미지 파일 저장하기
- form-data를 사용하여 요청을 보내면 file 객체가 전송된다
   - file객체의 값을 받아올때 await 구문을 사용하는데, vscode 상에서는 영향을 미치지 않는다고 알려주지만 이 부분을 뺏을 때, 동작하지 않았다.

      ` const { createReadStream, filename } = await file;`
- file 객체 속에는 createReadStream, filename, mimetype, encoding 이 넘어온다.
- creatReadStream을 실행하면 안에 file에 대한 정보가 나온다.
- createWriteStream을 사용하여 파일을 생성해주고 finish이벤트가 발생하면 resolve 해준다.
- pipe와 개념과 stream에 대해서는 정확히 이해하지 못했다

`````js
const stream = createReadStream();
  const newFilename = new Date().getTime().toString() + filename;

  await new Promise((resolve, reject) => {
    stream
      .pipe(createWriteStream(`uploads/${newFilename}`))
      .on('error', reject)
      .on('finish', resolve);
  });
`````

## FE

### position 속성으로 컴포넌트 정렬하기

- div와 div 사이에 이미지 정렬하기
## BE

### multer 사용하지 못한 이유
- 이미지를 저장하기 위해 express 에서 multer 미들웨어를 사용하여 이미지 파일을 변환하고 저장해줘서, req.file에 담아서 보내준다.
- 그러나 현재 apollo-server을 사용하고 있어 부분적으로 미들웨어를 적용하지 못한다.
- 따라서 multer을 사용하지 않고 이미지 업로드 하는 방법을 찾아 보았다.
### 이미지 파일 서버로 전송하기
- 이미지 파일을 보내려면 form-data를 사용해야 한다.
- graphql을 사용하여 form-data를 보내는 방법
key: operations 

`{"query":"mutation ($file: Upload!)  {\n  single_upload (file: $file) {img_url}\n}"}`

key: map

`{"0": ["variables.file"]}`

key: 0

`img 파일 업로드 하기`

![캡처](https://user-images.githubusercontent.com/46195613/100815497-6f737900-3487-11eb-9b15-14108461fb5f.PNG)

- map 객체의 key값과 img 파일의 key값을 동일하게 해줘야 한다.

### 이미지 파일 저장하기
- form-data를 사용하여 요청을 보내면 file 객체가 전송된다
   - file객체의 값을 받아올때 await 구문을 사용하는데, vscode 상에서는 영향을 미치지 않는다고 알려주지만 이 부분을 뺏을 때, 동작하지 않았다.

      ` const { createReadStream, filename } = await file;`
- file 객체 속에는 createReadStream, filename, mimetype, encoding 이 넘어온다.
- creatReadStream을 실행하면 안에 file에 대한 정보가 나온다.
- createWriteStream을 사용하여 파일을 생성해주고 finish이벤트가 발생하면 resolve 해준다.
- pipe와 개념과 stream에 대해서는 정확히 이해하지 못했다

`````js
const stream = createReadStream();
  const newFilename = new Date().getTime().toString() + filename;

  await new Promise((resolve, reject) => {
    stream
      .pipe(createWriteStream(`uploads/${newFilename}`))
      .on('error', reject)
      .on('finish', resolve);
  });
`````

## FE

### position 속성으로 Box 컴포넌트 정렬하기

### 1차 해결방안
![image](https://user-images.githubusercontent.com/37282087/100948493-516f4c80-354b-11eb-8904-c0e227c9d247.png)
userDetailComponent를 위와 같은 영역으로 나눠서 이미지 정렬
- DetailContainer
  - ```position: relative;``` 속성 설정
- UserMainContainer
  - ```position: absolute;``` 속성 설정하여 relative 안에서 위치를 잡음
  - ```top: 20vh;``` 속성 설정하여 top 위치를 설정
- TopContainer
  - ```align-items: flex-end; justify-content: space-between;``` 속성을 설정하여 button과 img 위치 설정

### tab menu와 겹치는 현상 발생

### 2차 해결방안
 
- TopContainer
  - ```position: relative;``` 속성 설정
  - button
    - margin-left를 주어 버튼의 위치 설정
- UserImgContainer
  - ```position: absolute;``` 속성 설정하여 relative 안에서 위치를 잡음
  - ``` bottom: 0;``` 속성 설정하여 bottom 위치를 설정
- TopContainer
  


