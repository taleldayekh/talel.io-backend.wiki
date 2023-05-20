```mermaid
erDiagram
    ACCOUNT ||--|| USER : Contains
    ACCOUNT {
        id INTEGER PK
        created_at TIMESTAMP
        updated_at TIMESTAMP
        email VARCHAR(255)
        password VARCHAR(134)
        verified BOOLEAN
    }

    USER ||--o{ PROJECT : Creates
    USER ||--o{ ARTICLE : Creates
    USER {
        id INTEGER PK
        account_id INTEGER FK
        created_at TIMESTAMP
        updated_at TIMESTAMP
        username VARCHAR(20)
        location VARCHAR(50)
        avatar_url VARCHAR(255)
    }

    PROJECT {
        id
        user_id
        created_at
        updated_at
        title
        body
        html
    }

    ARTICLE {
        id INTEGER PK
        user_id INTEGER FK
        created_at TIMESTAMP
        updated_at TIMESTAMP
        title VARCHAR(255)
        slug TEXT
        body TEXT
        html TEXT
        meta_description TEXT
        table_of_contents TEXT
        featured_image VARCHAR(255)
        url TEXT
    }
```
