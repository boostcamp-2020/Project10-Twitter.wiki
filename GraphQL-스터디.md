# graphql

## Aliases

원하는 이름으로 변경해서 받기 가능

=> DB as같은 개념

```
{
  empireHero: hero(episode: EMPIRE) {
    name
  }
  jediHero: hero(episode: JEDI) {
    name
  }
}
```

=> 결과

```
{
  "data": {
    "empireHero": {
      "name": "Luke Skywalker"
    },
    "jediHero": {
      "name": "R2-D2"
    }
  }
}
```



## Fragment

공통된 부분을 fragment로 만들고 쉽게 사용할 수 있다.

```graphql
{
  leftComparison: hero(episode: EMPIRE) {
    ...comparisonFields
  }
  rightComparison: hero(episode: JEDI) {
    ...comparisonFields
  }
}

fragment comparisonFields on Character {
  name
  appearsIn
  friends {
    name
  }
}
```

 => 결과

```
{
  "data": {
    "leftComparison": {
      "name": "Luke Skywalker",
      "appearsIn": [
        "NEWHOPE",
        "EMPIRE",
        "JEDI"
      ],
      "friends": [
        {
          "name": "Han Solo"
        },
        {
          "name": "Leia Organa"
        },
        {
          "name": "C-3PO"
        },
        {
          "name": "R2-D2"
        }
      ]
    },
    "rightComparison": {
      "name": "R2-D2",
      "appearsIn": [
        "NEWHOPE",
        "EMPIRE",
        "JEDI"
      ],
      "friends": [
        {
          "name": "Luke Skywalker"
        },
        {
          "name": "Han Solo"
        },
        {
          "name": "Leia Organa"
        }
      ]
    }
  }
}
```

## Operation name

원하는 함수를 만드는 식으로, 쿼리 키워드를 사용해 원하는 타입을 정해서 원할때마다 간편하게 사용 

```
query HeroNameAndFriends {
  hero {
    name
    friends {
      name
    }
  }
}
```

=> 결과

```
{
  "data": {
    "hero": {
      "name": "R2-D2",
      "friends": [
        {
          "name": "Luke Skywalker"
        },
        {
          "name": "Han Solo"
        },
        {
          "name": "Leia Organa"
        }
      ]
    }
  }
}
```

## Variables

static한 정적 값들을 $변수이름을 이용해 대체가능

$변수이름: 타입 형태로 선언하고

변수이름스트링: 변수 실제값 으로 사용하는데 변수이름스트링: $변수이름 으로 사용된다

```
query HeroNameAndFriends($episode: Episode) {
  hero(episode: $episode) {
    name
    friends {
      name
    }
  }
}

변수 
{
  "episode": "JEDI"
}
```

=> 결과

```
{
  "data": {
    "hero": {
      "name": "R2-D2",
      "friends": [
        {
          "name": "Luke Skywalker"
        },
        {
          "name": "Han Solo"
        },
        {
          "name": "Leia Organa"
        }
      ]
    }
  }
}
```

디폴트 값도 설정 가능

```
query HeroNameAndFriends($episode: Episode = JEDI) {
  hero(episode: $episode) {
    name
    friends {
      name
    }
  }
}
```

## Directives

상호작용 하는 형태로도 쿼리 작성 가능하다.

상호작용의 종류는 

@include(if: Boolean) : 인자가 true 면 값을 포함한다.

@skip(if : Boolean) : 인자가 true 면 값을 넘긴다.

```
query Hero($episode: Episode, $withFriends: Boolean!) {
  hero(episode: $episode) {
    name
    friends @include(if: $withFriends) {
      name
    }
  }
}

변수
{
  "episode": "JEDI",
  "withFriends": false
}

```

=> 결과

```
{
  "data": {
    "hero": {
      "name": "R2-D2"
    }
  }
}
```

## Mutations

조회와 비슷한 쿼리를 사용하지만, 수정,삭제 삭제할때 사용한다.

조회와 유사하게, 일종의 쿼리문을 생성해서 필요한 변수와 함꼐 넣어준다.

```
mutation CreateReviewForEpisode($ep: Episode!, $review: ReviewInput!) {
  createReview(episode: $ep, review: $review) {
    stars
    commentary
  }
}

변수
{
  "ep": "JEDI",
  "review": {
    "stars": 5,
    "commentary": "This is a great movie!"
  }
}

```

=> 결과

```
{
  "data": {
    "createReview": {
      "stars": 5,
      "commentary": "This is a great movie!"
    }
  }
}
```

# Schemas and Types

### Type system

타입은 항상 루트에서 시작해서 안으로 내려간다.

객체 타입 

```
type Character {
  name: String!
  appearsIn: [Episode!]!
}
```

! 표는 non-nullable 이므로 null이 불가능함

### Interfaces

기존 방식대로 interface 생성 가능

```
interface Character {
  id: ID!
  name: String!
  friends: [Character]
  appearsIn: [Episode]!
}

=>

type Human implements Character {
  id: ID!
  name: String!
  friends: [Character]
  appearsIn: [Episode]!
  starships: [Starship]
  totalCredits: Int
}
```

### Union types

유니온 타입 제공

```
union SearchResult = Human | Droid | Starship
```
