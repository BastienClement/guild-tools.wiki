{project root}/conf/application.conf

```
application.secret="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
application.langs="en"
application.global=Global

db.default.driver=com.mysql.jdbc.Driver
db.default.url="jdbc:mysql://localhost/xxxxxxxxxxxxxxx"
db.default.user="xxxxxxxxxxxxxxx"
db.default.password="xxxxxxxxxxxxxxx"

#logger.root=ERROR
#logger.play=INFO
#logger.application=DEBUG

default-pool {
	fork-join-executor {
		parallelism-factor = 20.0
		parallelism-min = 100
		parallelism-max = 200
	}
}

assets.defaultCache="no-cache"
bnet.apiKey="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
```