# Mongo DB

## 소개

- MongoDB는 C++로 작성된 오픈소스 문서지향(Document-Oriented) 적 Cross-platform 데이터베이스

## NoSQL(Not Only SQL)

- 기존의 RDBMS의 한계를 극복하기 위해 만들어진 새로운 형태의 데이터저장소
- 관계형 DB가 아니므로, RDMS처럼 고정된 스키마 및 JOIN 이 존재하지 않음

## Document
- 한 개이상의 key-value pair 으로 이뤄져 있음

## Collection
- MongoDB Document의 그룹


## 장점
- Schema-less (Schema가 없음. 같은 Collection 안에 있을지라도 다른 Schema를 가지고 있을 수 있음)
- 각 객체의 구조가 뚜렷함
- 복잡한 JOIN 이 없음
- Deep Query ability (문서지향적 Query Language )를 사용하여 SQL 만큼 강력한 Query 성능을 제공
- 어플리케이션에서 사용되는 객체를 데이터베이스에 추가 할 때 Conversion / Mapping이 불필요

## 설치
[공식 홈페이지의 다운로드 페이지](https://www.mongodb.com/try?jmp=homepage#community)

```
cd C:\Program Files\MongoDB\Server\3.2\bin
mkdir c:\data\db
mongod
```

데이터베이스 디렉토리 변경
```
mongod --dbpath "c:\custom_folder"
```

## Data Modeling

### schema 디자인 할 때 고려사항

- 사용자 요구 (User Requirement) 에 따라 schema를 디자인
- 객체들을 함께사용하게 된다면 한 Document에 합쳐서 사용 (예: 게시물-덧글 과의 관계)
- 그렇지 않으면 따로 사용 (그리고 join 을 사용하지 않는걸 확실히 해둠)
- 읽을때 join 하는게 아니라 데이터를 작성 할 때 join

![](https://i.imgur.com/OnYeYbw.png)


## DATABASE 생성
```use DATABASE_NAME``` 명령어를 통하여 DATABASE 생성
```db```: 현재 사용 중인 데이터베이스 확인
```show dbs```: 데이터베이스 리스트 확인

## DATABASE 제거
```use DATABASE_NAME ```으로 삭제하고자 하는 데이터베이스 선택 후 ```db.dropDatabase() ``` 으로 데이터베이스 제거

## Collection 생성
```db.createCollection(name, [options]) ``` 명령어를 이용하여 collection 생성

## Collection 제거
```db.COLLECTION_NAME.drop()``` 메소드 사용

## Document 추가
```db.COLLECTION_NAME.insert(document)``` 메소드 사용

## Document 제거
```db.COLLECTION_NAME.remove(criteria, justOne)``` 메소드 사용

## Document 조회
```db.COLLECTION_NAME.find(query, projection)``` 메소드 사용

## 비교(Comparison) 연산자
- $eq(equals): 주어진 값과 일치하는 값
- $gt(greater than): 주어진 값보다 큰 값
- $gte(greather than or equals): 주어진 값보다 크거나 같은 값
- $lt(less than): 주어진 값보다 작은 값
- $lte(less than or equals): 주어진 값보다 작거나 같은 값
- $ne(not equal): 주어진 값과 일치하지 않는 값
- $in: 주어진 배열 안에 속하는 값
- $nin: 주어빈 배열 안에 속하지 않는 값

### 레퍼런스
https://velopert.com/436