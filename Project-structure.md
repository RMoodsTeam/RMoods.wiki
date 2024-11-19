XMoods has three distinct modules. They reside in a single repository, but any kind of coupling between them that isn't explicitly documented and absolutely needed is forbidden.
## Frontend
Defines the web interface of RMoods. 
### Technologies
* React Router
* Mantine UI
* React Query
## Backend
API that generates reports for the user.
### Technologies
* Rust
* axum
* MySQL
## NLP
AI models for analysing text.
### Technologies
* Python
* HuggingFace