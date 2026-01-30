# rate-limited-allow-list-journey-tests

rate-limted-allow-list journey tests.

## Services

Start Mongo Docker container as follows:

```bash
docker run --rm -d -p 27017:27017 --name mongo percona/percona-server-mongodb:7.0
```

Start `RATE_LIMITED_ALLOW_LIST_ALL` services as follows:

```bash
sm2 --start RATE_LIMITED_ALLOW_LIST_ALL
```

## Tests

Run tests as follows:

* Argument `<browser>` must be `chrome`, `edge`, or `firefox`.
* Argument `<environment>` must be `local` or `qa`.

```bash
sbt clean -Dbrowser="<browser>" -Denvironment="<environment>" test testReport
```

## License

This code is open source software licensed under the [Apache 2.0 License]("http://www.apache.org/licenses/LICENSE-2.0.html").
