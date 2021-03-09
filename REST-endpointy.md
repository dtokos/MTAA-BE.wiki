# REST endpointy

## Courses
_V tejto časti sú podporované operácie na prácu s predmetmi._

### Získať predmety
Nájde a vráti všetky dostupné predmety.

`GET` `/api/courses`

**Autentifikácia** : ÁNO  
**Autorizácia** : NIE  

#### Úspešná odpoveď

**Kód** : `200 OK`

#### Vzorová požiadavka
`GET /api/courses`

```json
{}
```

#### Vzorová odpoveď
`200 OK`

```json
{
    "courses": [
        {
            "id": 2,
            "title": "MTAA",
            "color": "system_blue",
            "created_at": "2021-04-16 23:56:04",
            "updated_at": "2021-04-17 20:50:14"
        },
        {
            "id": 5,
            "title": "PIS",
            "color": "system_green",
            "created_at": "2021-04-15 19:24:01",
            "updated_at": "2021-04-16 14:10:45"
        }
    ]
}
```





## Posts
_V tejto časti sú podporované operácie na prácu s príspevkami._

### Získať príspevky
Nájde a vráti všetky dostupné príspevky v predmete.

`GET` `/api/courses/{courseId}/posts`

**Autentifikácia** : ÁNO  
**Autorizácia** : NIE  

#### Úspešná odpoveď

**Kód** : `200 OK`

#### Vzorová požiadavka
`GET /api/courses/1/posts`

```json
{
    "name": "NewUsername",
    "email": "Email@Email.com",
    "password": "123456"
}
```

#### Vzorová odpoveď
`200 OK`

```json
{
    "posts": {
        "2": {
            "id": 2,
            "user_id": 17,
            "course_id": 1,
            "title": "Podklady k zadaniu",
            "content": "Lorem ipsum dolor sit amet...",
            "created_at": "2021-04-16 23:56:04",
            "updated_at": "2021-04-17 20:50:14"
        },
        "5": {
            "id": 5,
            "user_id": 12,
            "course_id": 1,
            "title": "Dvojica na zadanie",
            "content": "Nam semper elit at felis rhoncu...",
            "created_at": "2021-04-15 19:24:01",
            "updated_at": "2021-04-16 14:10:45"
        }
    },
    "users": {
        "17": {
            "id": 17,
            "name": "Foo Bar",
            "email": "foo.bar@example.com",
            "created_at": "2021-04-16 23:56:04",
            "updated_at": "2021-04-17 20:50:14"
        },
        "12": {
            "id": 12,
            "name": "Bar Foo",
            "email": "bar.foo@example.com",
            "created_at": "2021-03-22 03:27:56",
            "updated_at": "2021-03-27 12:12:27"
        }
    }
}
```

### Pridať príspevok
Vytvorí príspevok s dátami z requestu a vráti novo vyvtorený príspevok.

`POST` `/api/courses/{courseId}/posts`

**Autentifikácia** : ÁNO  
**Autorizácia** : ÁNO  

#### Úspešná odpoveď

**Kód** : `200 OK`

#### Vzorová požiadavka
`POST /api/courses/1/posts`

```json
{
    "user_id": 2,
    "course_id": 5,
    "title": "Pomooooooc",
    "content": "Lorem ipsum sit dolor amet..."
}
```

#### Vzorová odpoveď
`200 OK`

```json
{
    "posts": {
        "18": {
            "id": 18,
            "user_id": 2,
            "course_id": 5,
            "title": "Pomooooooc",
            "content": "Lorem ipsum sit dolor amet...",
            "created_at": "2021-04-16 23:56:04",
            "updated_at": "2021-04-17 20:50:14"
        }
    },
    "users": {
        "2": {
            "id": 2,
            "name": "Foo Bar",
            "email": "foo.bar@example.com",
            "created_at": "2021-04-16 23:56:04",
            "updated_at": "2021-04-17 20:50:14"
        }
    }
}
```

### Upraviť príspevok
Upraví existujúci príspevok s dátami z requestu a vráti novo upravený príspevok. Používateľ môže upravovať iba vlastné príspevky.

`PUT` `/api/courses/{courseId}/posts/{postId}`

**Autentifikácia** : ÁNO  
**Autorizácia** : ÁNO  

#### Úspešná odpoveď

**Kód** : `200 OK`

#### Vzorová požiadavka
`POST /api/courses/1/posts/18`

```json
{
    "title": "Super",
    "content": "Proin laoreet, velit vehicula posuere ultricies..."
}
```

#### Vzorová odpoveď
`200 OK`

```json
{
    "posts": {
        "18": {
            "id": 18,
            "user_id": 2,
            "course_id": 5,
            "title": "Super",
            "content": "Proin laoreet, velit vehicula posuere ultricies...",
            "created_at": "2021-04-16 23:56:04",
            "updated_at": "2021-04-22 19:48:53"
        }
    },
    "users": {
        "2": {
            "id": 2,
            "name": "Foo Bar",
            "email": "foo.bar@example.com",
            "created_at": "2021-04-16 23:56:04",
            "updated_at": "2021-04-17 20:50:14"
        }
    }
}
```

### Zmazať príspevok
Zmaže existujúci príspevok a vráti zmazaný príspevok. Používateľ môže mazať iba vlastné príspevky.

`DELETE` `/api/courses/{courseId}/posts/{postId}`

**Autentifikácia** : ÁNO  
**Autorizácia** : ÁNO  

#### Úspešná odpoveď

**Kód** : `200 OK`

#### Vzorová požiadavka
`DELETE /api/courses/1/posts/18`

```json
{}
```

#### Vzorová odpoveď
`200 OK`

```json
{
    "posts": {
        "18": {
            "id": 18,
            "user_id": 2,
            "course_id": 5,
            "title": "Super",
            "content": "Proin laoreet, velit vehicula posuere ultricies...",
            "created_at": "2021-04-16 23:56:04",
            "updated_at": "2021-04-22 19:48:53"
        }
    },
    "users": {
        "2": {
            "id": 2,
            "name": "Foo Bar",
            "email": "foo.bar@example.com",
            "created_at": "2021-04-16 23:56:04",
            "updated_at": "2021-04-17 20:50:14"
        }
    }
}
```





## Users
_V tejto časti sú podporované operácie na prácu s používateľom._

### Upraviť používateľa
Upraví dáta používeľa s dátami z requestu a vráti novo upraveného používateľa.

`PUT` `/api/users/{userId}`  

**Autentifikácia** : ÁNO  
**Autorizácia** : ÁNO  

#### Úspešná odpoveď

**Kód** : `200 OK`

#### Vzorová požiadavka
`PUT /api/users/456`

```json
{
    "name": "NewUsername",
    "email": "Email@Email.com",
    "password": "123456"
}
```

#### Vzorová odpoveď
`200 OK`

```json
{
    "id": 456,
    "email": "Email@Email.com",
    "password": "123456",
    "created_at": "2021-04-16 23:56:04",
    "updated_at": "2021-04-17 20:50:14"
}
```

## Autentifikácia
_V tejto časti sú podporované pre prihlasovanie a odhlasovanie používateľa._

### Prihlásenie používateľa
Pošle dáta o používateľovi a vráti autorizačný token.

`POST` `/api/auth/login`  

**Autentifikácia** : ÁNO  
**Autorizácia** : ÁNO 

#### Úspešná odpoveď

**Kód** : `200 OK`

#### Vzorová požiadavka
`POST /api/auth/login`

```json
{
    "name": "johnycash",
    "email": "user@example.com",
    "password": "password"
}
```

#### Vzorová odpoveď
`200 OK`

```json
{
    "id": "46512681831382",
    "name": "johnycash",
    "email": "user@example.com",
    "token": "38568012f4d1e8ee1841d283a47aa3ba78e124ea58354b5fc60f4dab8a63347d05cf5552484dafda3bfa4c5db84e580b1cb37bcf8e65b39f7f8549a443e6f78a2c7be3f31b3d845e24776c835e498e8e883bb40c46bd15af4f40ca94e823acedcdd4e9659e74b34a07a85c4586cd2ed914b6dce015874783ef768fda78183a4208930954a377f66eb56c8b92cexampl4s437a19317ca6ce7f3233d5a01aca35dbad93468b833f2cf71010809006a937670adce711ca8be46638e8",
    "created_at": "2021-04-16 23:56:04",
    "updated_at": "2021-04-17 20:50:14"
}
```


### Odhlásenie používateľa
Pošle dáta o používateľovi a vráti autorizačný token.

`POST` `/api/auth/login`  

**Autentifikácia** : ÁNO  
**Autorizácia** : ÁNO 

#### Úspešná odpoveď

**Kód** : `200 OK`

#### Vzorová požiadavka
`POST /api/auth/logout`

```
POST <webservice>/Logout HTTP/1.1
Host: client.mydomain.com
Accept: application/xml
Authtoken: QSDK 38568012f4d1e8ee1841d283a47aa3ba78e124ea58354b5fc6
0f4dab8a63347d05cf5552484dafda3bfa4c5db84e580b1cb37bcf8e65b39f7f
8549a443e6f78a2c7be3f31b3d845e24776c835e498e8e883bb40c46bd15af4f
40ca94e823acedcdd4e9659e74b34a07a85c4586cd2ed914b6dce015874783ef7
68fda78183a4208930954a377f66eb56c8b92cexampl4s437a19317ca6ce7f323
3d5a01aca35dbad93468b833f2cf71010809006a937670adce711ca8be46638e8
```

#### Vzorová odpoveď
`200 OK`

```json
{
    "message": "Používateľ bol odhlásený"
}
```

`401 Unauthorized`

```json
{
    "message": "Bol poskytnutý nesprávny autorizačný token"
}
```
