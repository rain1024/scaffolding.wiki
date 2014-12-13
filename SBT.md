According to this document http://www.scala-sbt.org/0.13/tutorial/Directories.html

### SBT Stack

* Testing tool: `scalatest`
* Documentation: `scaladoc`

### Project Structure for SBT

```
.
├── build.sbt
├── src
│   └── main
│       ├── java
│       └── scala
│           └── Main.scala
└── test
    ├── java
    └── scala

```

### Actions

#### (1/3) Run project

```
> sbt run
```

#### (2/3) Test project

```
> sbt test
```

#### (3/3) Generate Documentation

```
> sbt doc
```