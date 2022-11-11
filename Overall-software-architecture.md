```mermaid
erDiagram
    BACKEND ||--|| DATABASE : django-db-models
    BACKEND ||--|| FRONTEND : Rest-api
    BACKEND {
        framework Django
        host Linode
        depl docker
    }
    FRONTEND {
        framework Django_React
    }
    DATABASE {
        framework MySQL
        host linode
    }
```