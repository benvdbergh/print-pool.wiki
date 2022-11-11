## Hosting environment & interfaces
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

## Back-end: Django application
Apps: 
  - API
  - 

## Database models
User:
```mermaid
classDiagram
User : 

```

Printer: 

## Front-end:
### Views
Main view : map with nearby creaters (small overview of available machinery and projects)
Creator profile : detailed tool description, projects, reviews 
