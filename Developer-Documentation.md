### Design Decisions

Certain design decisions were made to ensure consistency among both, frontend and backend.

* The moduleId is the identifier of the Community DTO, while in the backend and database there is an additional ID.
* The email of a user is private and not visible to other users. It is only retrievable by the logged in user.
* Each user can only rate a community once.
* Contents of ICU Connect are only accessible for logged in users.

The specifics of the backend implementation including backend-specific design decisions can be found in the [ICU Connect Backend Wiki](https://github.com/The-Agile-Avengers/icu-connect-backend/wiki/Developer-Documentation#design-decisions). 