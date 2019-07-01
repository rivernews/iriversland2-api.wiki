# Roadmap

[Previous roadmap (private)](https://trello.com/b/cOuaf2Jt/iriversland-20) on Trello.

## Modern DevOps

- [ ] Dockerize Django and test in local ([Issue #3](https://github.com/rivernews/iriversland2-public/issues/3))
- [x] Secure a free DB on Heroku ([Issue](https://github.com/rivernews/iriversland2-public/issues/4))
    - Deploy docker to Heroku: Dockerize and test (deploy) in production server (heroku)
        - [ ] ~~Dealing with [Heroku non-permanent database credentials]~~(https://stackoverflow.com/questions/48124519/heroku-permanent-database-credentials)
    - [x] Have Django create schema & table in heroku db
    - [x] Dump data in AWS RDS to Heroku's DB.
- ** Goal: Deploy iriversland2 on GCP**
    - [x] **Point Django's DB to Heroku DB.**
    - [x] Angular-cli seems broken. Run `ng` and look at the error message.
        - Solved by uninstall and re-install `node-sass` package.
    - [ ] 🔥🔥🔥 Continue working on GCP & K8s.
- Next: Appl Tracky. Deploy on GCP w/ DB point to Heroku DB.

## Discussion

### Do we really need to use Heroku DB?

The reason to use Heroku DB is its free database. However, in order to use it, we need to shadow the heroku deployment process in order to create schema in it (*1). Then, we have to dump data from aws rds to heroku db. These are two main overhead. Another issue is in heroku db we can only have one db, unlike aws rds you can create many db in one db instance. This means for appl tracky, and other apps in the future, we have to all "shadow the heroku deployment process" first. The heroku deployment process might differ from a standard, which will be the overhead.

From above, we learn that in order to keep using heroku db, we at least have to optimize the shadowing part. Can we just create app in heroku portal, and connect to that database?
Yes we can! So we will use Heroku DB. Let's keep AWS RDS for a while in case the dump data has some gitches. We will keep them at least a month. After we are confident that all data are correct, we can delete the AWS RDS database for iriversland2.