## Welcome to the excars-back wiki!

### API

- [REST API](https://excars-stage.herokuapp.com/docs) in OpenAPI specification.
- [Real Time API](https://github.com/excars/excars-back/wiki/Real-time-API)

### Integration

- Staging: [https://excars-stage.herokuapp.com](https://excars-stage.herokuapp.com)
- Production: [https://excars.herokuapp.com](https://excars.herokuapp.com)

Staging is basically always the latest master.
Production is the latest tag.

API expects [Google ID token](https://developers.google.com/identity/sign-in/web/backend-auth#send-the-id-token-to-your-server) in Authorization header. You also need to know correct Client ID in order to implement Google Oauth within excars application.

### Developing

To submit new code to the project you'll need to:
- Clone the repo `git clone https://github.com/excars/excars-back.git`
- Install pre-commit hooks: `pre-commit install`
- Make changes
- Run tests `docker-compose run --rm app pytest`
- Open Pull Request