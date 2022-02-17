# Option 1:  Quickly launch  with Docker compose

[coming soon](#)

# Option 2:  Run public image

- Step 0: Does not forgot the [database inicialization](https://github.com/software-architect-tools/configurator/wiki/Database-initialization) before the startup of application

- Step 1: Using your own database configuration, execute:

```
docker run -d \
--name labelify \
-e LABELIFY_DATABASE_HOST=localhost \
-e LABELIFY_DATABASE_USER=root \
-e LABELIFY_DATABASE_PASSWORD=secret \
-e LABELIFY_DATABASE_NAME=nodeboot \
-e TOKEN_SECRET=changeme \
-i -t jrichardsz/labelify:1.0.0
```

> note the use of a public docker image: **jrichardsz/labelify:1.0.0** 

---

# Option 3: Build and run your own image

- Just clone the repository and execute:

```sh
docker build --rm -t labelify:1.0.0 .
```
- Run you local image exact as **# Option 2** step but instead `jrichardsz/labelify:1.0.0` use `labelify:1.0.0`

