Welcome to the testres-db wiki!

**Покрытие кода отдельными тестами в разных языках**

- Python: https://nedbatchelder.com/blog/201810/who_tests_what_is_here.html, Использование в [Smother](https://pypi.org/project/smother/)
- Go: TODO
- C: TODO
- Rust:
    - [tarpaulin](https://github.com/xd009642/tarpaulin/issues/325): `cargo tarpaulin -- test_name`
    - [grcov](https://github.com/mozilla/grcov/issues/377)
    - [cov](https://github.com/kennytm/cov/issues/27)

**Сервисы для хранения**

- Code Coverage Generalized Format (нужно поле, в котором будет указан Test ID)
  - - https://docs.sonarqube.org/latest/analysis/coverage/
  - [формат SonarQube](https://docs.sonarqube.org/latest/analysis/generic-test/) включает в себя названия тестов
  - https://docs.codeclimate.com/docs/configuring-test-coverage
  - https://docs.codecov.io/reference#section-codecov-json-report-format
  - https://llvm.org/docs/CoverageMappingFormat.html
- SQL схема https://github.com/nedbat/coveragepy/blob/da37af9a65b144ce6b1f26430bcbc9786e055f8b/coverage/sqldata.py#L21-L52 
  - `genhtml a.info -b b.info`
- https://github.com/drone/go-scm
- OpenClover: http://openclover.org/doc/manual/4.2.0/general--what-is-distributed-per-test-coverage.html
- SonarQube: TODO
- [Codecov](https://codecov.io/): ?
- [Coveralls](https://coveralls.io/): ?