## 1. 회원가입

### Cognito Hosted UI URL 사용

* **Request**

  * **HTTP Method** : `GET`
  * **URL** : `<Cognito Hosted UI URL>`
  * **Headers** : -
  * **Body** : -
* **Response (200)**

  ```json
  -
  ```

---

## 2. 로그인

### Cognito Hosted UI URL 사용

* **Request**

  * **HTTP Method** : `GET`
  * **URL** : `<Cognito Hosted UI URL>`
  * **Headers** : -
  * **Body** : -
* **Response (200)**

  ```json
  -
  ```

---

## 3. 내 프로필 조회

* **Request**

  * **HTTP Method** : `GET`
  * **URL** : `api/users/me`
  * **Headers** :

    * `Authorization: Bearer <access_token>`
    * `Accept: application/json`
  * **Body** : -
* **Response (200)**

  ```json
  {
    "id": 1,
    "email": "user@example.com",
    "nickname": "사용자",
    "cognitoSub": "abc123-xxxx-yyyy-zzzz-987654321",
    "emailVerified": true,
    "role": "USER",
    "rank": "BEGINER",
    "profileImageUrl": "/images/default-profile.png",
    "createdAt": "2025-08-01T12:34:56Z",
    "updateAt": "2025-08-03T12:40:56Z"
  }
  ```

> **role** ENUM: `USER` / `ADMIN` (기본값: `USER`)
> **rank** ENUM: `BEGINER`(입문자), `INTERMEDIATE`(중급자), `MASTER`(상급자) (기본값: `BEGINER`)

---

## 4. 나의 참여 매칭 목록 조회

* **Request**

  * **HTTP Method** : `GET`
  * **URL** : `api/matches/me`
  * **Headers** :

    * `Authorization: Bearer <access_token>`
    * `Accept: application/json`
  * **Body** : -
* **Response (200)**

  ```json
  [
    {
      "id": 101,
      "location": "서울 OO풋살장 A코트",
      "matchTime": "2025-08-15T19:00:00Z",
      "maxPlayers": 10,
      "currentPlayers": 7,
      "joinedAt": "2025-08-10T10:00:00Z"
    },
    {
      "id": 102,
      "location": "부산 XX풋살파크 B코트",
      "matchTime": "2025-08-16T08:00:00Z",
      "maxPlayers": 8,
      "currentPlayers": 5,
      "joinedAt": "2025-08-12T09:30:00Z"
    }
  ]
  ```

---

## 5. 매칭 개설

* **Request**

  * **HTTP Method** : `POST`
  * **URL** : `api/matches`
  * **Headers** :

    * `Authorization: Bearer <access_token>`
    * `Content-Type: application/json`
    * `Accept: application/json`
  * **Body 예시**

    ```json
    {
      "location": "서울 OO풋살장 A코트",
      "matchTime": "2025-08-15T19:00:00Z",
      "maxPlayers": 10
    }
    ```
* **Response (200)**

  ```json
  {
    "id": 201,
    "location": "서울 OO풋살장 A코트",
    "matchTime": "2025-08-15T19:00:00Z",
    "maxPlayers": 10,
    "currentPlayers": 1,
    "createdBy": 1,
    "createdAt": "2025-08-10T12:34:56Z"
  }
  ```

---

## 6. 매칭 목록 조회

* **Request**

  * **HTTP Method** : `GET`
  * **URL** : `api/matches`
  * **Headers** :

    * `Authorization: Bearer <access_token>`
    * `Accept: application/json`
  * **Body** : -
* **Response (200)**

  ```json
  [
    {
      "id": 101,
      "location": "서울 OO풋살장 A코트",
      "matchTime": "2025-08-15T19:00:00Z",
      "maxPlayers": 10,
      "currentPlayers": 7,
      "createdBy": 99,
      "createdAt": "2025-08-01T12:34:56Z"
    },
    {
      "id": 102,
      "location": "부산 XX풋살파크 B코트",
      "matchTime": "2025-08-16T08:00:00Z",
      "maxPlayers": 8,
      "currentPlayers": 5,
      "createdBy": 100,
      "createdAt": "2025-08-02T09:15:00Z"
    }
  ]
  ```

---

## 7. 매칭 참여

* **Request**

  * **HTTP Method** : `POST`
  * **URL** : `api/matches/{matchId}/participants`
  * **Headers** :

    * `Authorization: Bearer <access_token>`
    * `Content-Type: application/json`
    * `Accept: application/json`
  * **Body** : -
* **Response (200)**

  ```json
  {
    "id": 101,
    "userId": 1,
    "joinedAt": "2025-08-10T12:34:56Z"
  }
  ```

---

## 8. 매칭 삭제

* **Request**

  * **HTTP Method** : `DELETE`
  * **URL** : `api/matches/{matchId}`
  * **Headers** :

    * `Authorization: Bearer <access_token>`
    * `Accept: application/json`
  * **Body** : -
* **Response (200)** : -

---

## 9. 매칭 취소

* **Request**

  * **HTTP Method** : `DELETE`
  * **URL** : `api/matches/{matchId}/participants`
  * **Headers** :

    * `Authorization: Bearer <access_token>`
    * `Accept: application/json`
  * **Body** : -
* **Response (200)** : -
