
## Database

### MongoDB

* heroku 에서 mongoose version 이 `5.10.18` 까지만 지원됨.
* Basic
    - https://docs.nestjs.com/techniques/mongodb
    - https://github.com/kpfromer/nestjs-typegoose
* Reference
    - https://nartc.me/blog/nestjs-typegoose


## Deployment

#### heroku

* GraphQL port
    - local : `7000`
    - heroku: 헤로쿠는 반드시 `PORT=80` 으로 해야함.