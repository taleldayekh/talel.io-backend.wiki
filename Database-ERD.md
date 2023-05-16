# Database Entity Relationship Diagram

```mermaid
erDiagram
    ACCOUNT ||--|| USER : Contains
    ACCOUNT {
        id SERIAL PK
        created_at TIMESTAMP
        updated_at TIMESTAMP
        email VARCHAR(255)
        password VARCHAR(255)
        verified BOOLEAN
    }

    USER ||--o{ PROJECT : Creates
    USER ||--o{ ARTICLE : Creates
    USER {
        id SERIAL PK
        account_id INTEGER FK
        created_at TIMESTAMP
        updated_at TIMESTAMP
        username VARCHAR(255)
        location VARCHAR(255)
        avatar_url VARCHAR(255)
    }

    PROJECT {
        id SERIAL PK
        user_id INTEGER FK
        created_at TIMESTAMP
        updated_at TIMESTAMP
        title VARCHAR(255)
        body TEXT
        html TEXT
    }

    ARTICLE {
        id SERIAL PK
        user_id INTEGER FK
        created_at TIMESTAMP
        updated_at TIMESTAMP
        title VARCHAR(255)
        slug VARCHAR(255)
        body TEXT
        meta_description TEXT
        html TEXT
        table_of_contents TEXT
        featured_image VARCHAR(255)
        url VARCHAR(255)
    }
```
