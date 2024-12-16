XMoods has three distinct modules. They reside in a single repository, but any kind of coupling between them that isn't explicitly documented and absolutely needed is forbidden.
## Frontend
Defines the web interface of RMoods. 
### Technologies
* [TypeScript](https://www.typescriptlang.org/)
* [React](https://react.dev/)
* [React Router](https://reactrouter.com/)
* [Mantine UI](https://mantine.dev/)
* [TanStack Query](https://tanstack.com/query/latest)
## Backend
API that generates reports for the user.
### Technologies
* [Rust](https://www.rust-lang.org/)
* [axum](https://github.com/tokio-rs/axum)
* [PostgreSQL](https://www.postgresql.org/)
## NLP
AI models for analysing text.
### Technologies
* Python
* HuggingFace