## Mongo DB 

몽고디비는 MongoDB는 NoSQL로 분류되는 크로스 플랫폼 도큐먼트 지향 데이터 베이스 시스템이다.

## No sql

Not Only SQL 의 약자로,  SQL만을 사용하지 않는 데이터 베이스이다. 관계형 데이터 베이스를 사용하지 않는다는 것이 아닌 여러 유형의 데이터베이스를 사용하는 것을 의미 한다.

### 특징

- 분산 저장을 한다

  - 수평적 확장이 관계형 데이터 베이스에 비해서 쉽다.

  - 관계형 데이터베이스에서도 샤딩(sharding) 이라는 기법을 이용해서 가능하나, 어플리케이션 레벨에서 모든 샤딩을 제어 해야한다.

  - 샤딩(sharding) 이라는 샤드 키를 기준으로 하나의 테이블을 수평 분할 하여 서로 다른 클러스터에 분산 저장하고 질의가 가능한 기법을 말한다

    

    ![properties](https://woowabros.github.io/img/2020-07-06/thiiing-db-modular-sharding.png)

  - NoSQL 집합-지향 (aggregate-oriented) 도멜을 사용하여 연관된 데이터들이 함께 분산되므로, 관계형 모델처럼 복잡한 제어가 필요하지 않게 된다.

- 데이터 일치

  - 관계형 데이터 베이스의 관계형 튜플 안의 값은 단순해야 하고, 중첩된 레코드나 리스트 등을 포함할 수 없는 반면, 메모리 내 데이터 구조에서는 객체, 리스트 등의 복잡한 구조 사용이 가능하다. 그로 인해 메모리 내 데이터 구조를 RDBMS 에 저장하려면 관계형 표현으로 변환을 해야하는데, ORM 으로 해결할 수 있지만 데이터 구조간에 데이터 불일치가 존재한다.
  - NoSQL은 하나의 Aggregation으로 취급되어 저장되버리기 때문에 ORM이 필요가 없다

- 스키마 없이 동작
  - 데이터 구조를 미리 정의할 필요가 없고 시간이 지나더라도 언제든지 바꿀수 있다. 

## 몽고 디비 특징

동적 스키마형 문서인 BSON(Binary JSON) 형태로 저장하는 NoSQL DBMS의 한 종류이다.   

집합-지향(Aggregate-oriented) 모델이다.

## 집합-지향 (Aggregate-oriented) 모델

- Key-value

  - 키 값(Key-value) 저장소는 가장 단순한 형태의 NoSQL으로, 수평적 확장이 용이하다. 또한 아주 간단한 API만을 제공하기 때문에 배우는 것이 어렵지 않다. 하지만 값의 내용을 사용한 쿼리가 불가능하다는 단점이 있다. 

    ![img](https://t1.daumcdn.net/cfile/tistory/9964AF485AD1A84014)

- Document

  -  데이터는 키와 도큐먼트(Document)의 형태로 저장된다. 키-값 모델과 다른 점이라면 Value가 계층적인 형태인 도큐먼트로 저장된다는 것이다. 객체지향에서의 객체와 유사하며, 이들은 하나의 단위로 취급되어 저장된다. 다시 말해 하나의 객체를 여러 개의 테이블에 나눠 저장할 필요가 없어진다는 뜻이다. 또한 Document 모델에서는 도큐먼트 내의 item을 이용한 쿼리가 가능하다. 
  - mongo db가 도큐먼트 모델을 사용한다.

- Column-family

  - 기존 document 모델이  키-값 쌍 중 값을 이용해 필드를 결정했다면, 특이하게도 이 모델은 키에서 필드를 결정한다. 키는 Row(키 값)와 Column-family, Column-name을 가진다. 연관된 데이터들은 같은 Column-family 안에 속해 있으며, 각자의 Column-name을 가진다. 관계형 모델로 설명하자면 어트리뷰트가 계층적인 구조를 가지고 있는 셈이다. 이렇게 저장된 데이터는 하나의 커다란 테이블로 표현이 가능하며, 질의는 Row, Column-family, Column-name을 통해 수행된다.

  ![img](https://t1.daumcdn.net/cfile/tistory/99B86E425AD1CCD331)

  

  ![img](https://t1.daumcdn.net/cfile/tistory/996BEB505AD1B5F52B)

## Mongo DB aggregate

Mongo DB의 Aggregation Framework는 데이터 처리 파이프라인의 개념을 모델로 한다
문서는 여러 단계의 파이프라인을 거쳐 변화하고 하나의 문서의 형태로 집계할 수 있다

**파이프라인(pipeline)** 이란, 이전 단계의 연산결과를 다음 단계연산에 이용하는 것을 의미한다.

![svg](https://jaehun2841.github.io/2019/02/24/2019-02-24-mongodb-2/aggregation-pipeline.svg)

- Shard를 통하여 BigData를 저장하고, Aggragation Framework을 통하여 BigData를 처리
- documents를 grouping, filtering 등 다양한 연산을 적용하여 계산된 결과를 반환

### 성능 최적화

#### `$project` or `$unset` or `$addFields` or `$set`) + `$match` Sequence Optimization

```
{ $addFields: {
    maxTime: { $max: "$times" },
    minTime: { $min: "$times" }
} },
{ $project: {
    _id: 1, name: 1, times: 1, maxTime: 1, minTime: 1,
    avgTime: { $avg: ["$maxTime", "$minTime"] }
} },
{ $match: {
    name: "Joe Schmoe",
    maxTime: { $lt: 20 },
    minTime: { $gt: 5 },
    avgTime: { $gt: 7 }
} }
```

모든 값에 필드를 더하고, 프로젝션을 하고 찾기

```
{ $match: { name: "Joe Schmoe" } },
{ $addFields: {
    maxTime: { $max: "$times" },
    minTime: { $min: "$times" }
} },
{ $match: { maxTime: { $lt: 20 }, minTime: { $gt: 5 } } },
{ $project: {
    _id: 1, name: 1, times: 1, maxTime: 1, minTime: 1,
    avgTime: { $avg: ["$maxTime", "$minTime"] }
} },
{ $match: { avgTime: { $gt: 7 } } }
```

이름으로 찾은 후, 필드를 더하고, 그필드에 맞는 값을 찾고, 다시 평균을 구하고 평균으로 찾기

#### `$sort` + `$match` Sequence Optimization

```
{ $sort: { age : -1 } },
{ $match: { status: 'A' } }
```

소팅 하고 찾기

```
{ $match: { status: 'A' } },
{ $sort: { age : -1 } }
```

#### `$project`/`$unset` + `$skip` Sequence Optimization

```
{ $sort: { age : -1 } },
{ $project: { status: 1, name: 1 } },
{ $skip: 5 }
```

스킵하고 프로젝션

```
{ $sort: { age : -1 } },
{ $skip: 5 },
{ $project: { status: 1, name: 1 } }
```