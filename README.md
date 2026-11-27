                                                      
       db                                88           
      d88b                               ""    ,d     
     d8'`8b                                    88     
    d8'  `8b   8b       d8  8b,dPPYba,   88  MM88MMM  
   d8YaaaaY8b  `8b     d8'  88P'   `"8a  88    88     
  d8""""""""8b  `8b   d8'   88       88  88    88     
 d8'        `8b  `8b,d8'    88       88  88    88,    
d8'          `8b   "8"      88       88  88    "Y888

<!-- ARCH-DIAGRAM:START -->

## Architecture

> Auto-generated architecture diagram. See [`docs/context-map.md`](docs/context-map.md) for the full context map (core application, containers/cloud, and database connections).

```mermaid
flowchart TD
  User([User / Client])
  App["geminipoc"]
  AI["Vertex AI / Gemini<br/>(LLM / Agent Engine)"]
  DB0[("PostgreSQL / AlloyDB")]
  DB1[("MySQL / MariaDB")]
  DB2[("Cassandra")]
  DB3[("Firestore (NoSQL)")]
  SVC0["Firebase / Firestore"]
  Img["Container image<br/>(Docker)"]
  TF["Terraform<br/>(infra)"]
  Deploy["Google Cloud Run"]
  User --> App
  App --> AI
  App --> DB0
  App --> DB1
  App --> DB2
  App --> DB3
  App --> SVC0
  App -.deploy.-> Img
  Img -.deploy.-> TF
  TF -.deploy.-> Deploy
```

<!-- ARCH-DIAGRAM:END -->
