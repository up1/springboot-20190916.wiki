## Centralize loggin with [ELK stack](https://www.elastic.co/)
* Elasticsearch
* [Logstash](https://www.elastic.co/products/logstash)
* Kibana

## Working with Spring Boot

**1. Add dependencies of Logback**
File pom.xml
```
<dependency>
    <groupId>net.logstash.logback</groupId>
    <artifactId>logstash-logback-encoder</artifactId>
    <version>5.1</version>
</dependency>
<dependency>
    <groupId>ch.qos.logback</groupId>
    <artifactId>logback-classic</artifactId>
    <version>1.2.3</version>
</dependency>
<dependency>
    <groupId>ch.qos.logback</groupId>
    <artifactId>logback-core</artifactId>
    <version>1.2.3</version>
</dependency>
```

**2. working with Aoolication log with [Logback](https://logback.qos.ch/)**
* Create file /src/main/java/resources/logback.xml
* Send logs to Logstash with port 5044

```
<?xml version="1.0" encoding="UTF-8"?>
<configuration debug="false">
    <include resource="org/springframework/boot/logging/logback/base.xml"/>
    <appender name="logstash" class="net.logstash.logback.appender.LogstashTcpSocketAppender">
        <destination>logstash:5044</destination>
        <encoder class="net.logstash.logback.encoder.LoggingEventCompositeJsonEncoder">
            <providers>
                <mdc/>
                <context/>
                <version/>
                <logLevel/>
                <loggerName/>
                <message/>
                <pattern>
                    <pattern>
                        {
                        "service_name": "hello-service"
                        }
                    </pattern>
                </pattern>
                <threadName/>
                <stackTrace/>
            </providers>
        </encoder>
    </appender>
    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="logstash"/>
    </root>
    <logger name="org.springframework" level="INFO"/>
    <logger name="com.example.workshophelloservice" level="INFO"/>
</configuration>
```

**3. In application :: Write log**
```
private static final Logger log = LoggerFactory.getLogger(MyControlller.class);

@GetMapping("/hi")
public String hi() {
   ...
   log.info("Start to say hi");
   ...
}
```

**4. Start Logstash with configuration**
* [Download Logstash](https://www.elastic.co/products/logstash)
* Documentation of [Elasticsearch output](https://www.elastic.co/guide/en/logstash/current/plugins-outputs-elasticsearch.html)

Create file `sample.conf`
```
input {
  tcp {
    port => 5044
  }
}

filter {
  json {
    source => "message"
  }
}

output {
  elasticsearch {
    hosts => ["elasticsearch"]
    manage_template => false
    index => "logging-%{+YYYY.MM.dd}"
    user => "elastic"
    password => "PKcAvNI23h4CFcpDzv1EhESG"
  }
}
```

Start logstash
```
$logstash -f sample.conf
```

**5. Run Spring boot application**
```
$mvnw spring-boot:run
```

**6. Check data in Elasticsearch + Kibana**
* Elasticsearch URL = https://f7c53d2b1e15455f91151143e90b4352.ap-southeast-1.aws.found.io:9243
* Kibana URL = https://14b6a8d0af4e44c3a09e9996cc4824ec.ap-southeast-1.aws.found.io:9243
* Username=elastic
* Password=PKcAvNI23h4CFcpDzv1EhESG
