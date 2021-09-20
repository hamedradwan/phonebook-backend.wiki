Sal API is organized around [REST](http://en.wikipedia.org/wiki/Representational_State_Transfer). Our API has predictable resource-oriented URLs, accepts [JSON-encoded](http://www.json.org/) request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs. It also uses [JWT](https://jwt.io/) for authentication

**Base URL**
```
https://phonebook-be.herokuapp.com/api
```

## Authentication

Phonebook API uses [JWT](https://jwt.io/) Bearer token to authenticate requests. You can use either `/register` or `/login` endpoint to get a valid token.

## Endpoints

Check out [this link](https://documenter.getpostman.com/view/11350135/U16qK42c) for Postman API endpoints documentation.
