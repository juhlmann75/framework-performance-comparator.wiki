Welcome to the framework-performance-comparator wiki!

## Naming convention for framework directories

`{framework name}-{permutation}...{permutation}-{language with version optional}`

permutations being optional (0...n)

* springboot-mvc-tomcat-java
* springboot-mvc-undertow-kotlin
* springboot-webflux-netty-java
* micronaut-java

## First API test

* Rest API
* Non-TLS (http)
* GET /test
 - return http 200 with body

```json
{
  "msg": "hello world"
}
```

