---
title: Order example
---
```mermaid
erDiagram
  users ||--|| user_profiles : ""
  users ||--o{ rooms : ""
  rooms ||--|| room_profiles : ""
  rooms ||--|| hashtags : ""
  room_profiles }|--|| cities : ""
  users ||--o{ chats : ""
  users }|--|| genders : ""

  users {
    BIGINT id PK
    VARCHAR email
    VARCHAR password
    TIMESTAMP create_at
    TIMESTAMP update_at
    TIMESTAMP delete_at
    TIMESTAMP email_verified_at
    VARCHAR remember_token
  }
  rooms {
    BIGINT id PK
    BIGINT admin_id FK
    TIMESTAMP created_at
    TIMESTAMP updated_at
    TIMESTAMP deleted_at
  }
  chats {
    BIGINT id PK
    BIGINT user_id FK
    BIGINT room_id FK
    TIMESTAMP create_at
    VARCHAR message
  }
  user_profiles {
    BIGINT id PK
    BIGINT user_id FK
    VARCHAR user_name
    INT gender_id
    TIMESTAMP birthday
    TIMESTAMP created_at
    TIMESTAMP updated_at
    TIMESTAMP deleted_at
    VARCHAR user_image
    VARCHAR user_info
  }
  room_profiles {
    BIGINT id PK
    BIGINT room_id FK
    VARCHAR room_name
    TIMESTAMP start_date
    TIMESTAMP end_date
    INT city
    VARCHAR address
    INT total_fee
    INT limit_people
    VARCHAR room_info
    INT create_at
    INT update_at
    TIMESTAMP deleted_at
    VARCHAR room_image
  }
  cities {
    INT id PK
    VARCHAR city
  }
  genders {
    INT id PK
    VARCHAR gender
  }
  hashtags {
    BIGINT		id PK
    VARCHAR		hashtag_content
  }
```
