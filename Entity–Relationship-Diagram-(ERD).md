# 🧩 Entity–Relationship Diagram (ERD)

This ER diagram represents the database structure of the **ISP Graveyard Project** (KUWhy).  
It integrates NextAuth.js authentication with the platform’s user-generated content features — Blogs, Notes, Comments, and Notifications.

```mermaid
erDiagram
    User ||--o{ Account : "has"
    User ||--o{ Session : "creates"
    User ||--o{ Blog : "writes"
    User ||--o{ Note : "posts"
    User ||--o{ Comment : "makes"
    User ||--o{ Notifications : "receives/sends"

    Account {
        CHAR(36) id PK
        CHAR(36) userId FK
        VARCHAR provider
        VARCHAR providerAccountId
        TEXT refresh_token
    }

    Session {
        CHAR(36) id PK
        CHAR(36) userId FK
        VARCHAR sessionToken
        DATETIME expires
    }

    VerificationToken {
        VARCHAR identifier
        VARCHAR token
        DATETIME expires
    }

    users {
        CHAR(36) user_id PK
        VARCHAR user_name
        ENUM gender
        VARCHAR img
        ENUM role
        VARCHAR email
        VARCHAR password
    }

    Blog {
        INT blog_id PK
        VARCHAR blog_title
        VARCHAR message
        INT blog_up
        INT blog_down
        CHAR(36) user_id FK
    }

    Note {
        INT note_id PK
        VARCHAR message
        CHAR(36) user_id FK
    }

    Comment {
        INT comment_id PK
        CHAR(36) user_id FK
        INT blog_id FK
        INT note_id FK
        INT parent_comment_id FK
        VARCHAR message
    }

    Notifications {
        INT notification_id PK
        CHAR(36) recipient_id FK
        CHAR(36) sender_id FK
        INT note_id FK
        INT blog_id FK
        INT comment_id FK
        ENUM type
        BOOLEAN is_read
    }
