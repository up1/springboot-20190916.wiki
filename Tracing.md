## Distributed tracing with [Zipkin](https://zipkin.io/)

### pom.xml
```
<properties>
		<java.version>1.8</java.version>
		<spring-cloud.version>Greenwich.SR2</spring-cloud.version>
	</properties>

<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-sleuth-zipkin</artifactId>
</dependency>

<dependency>
    <groupId>javax.inject</groupId>
    <artifactId>javax.inject</artifactId>
    <version>1</version>
</dependency>


<dependencyManagement>
		<dependencies>
			<dependency>
				<groupId>org.springframework.cloud</groupId>
				<artifactId>spring-cloud-dependencies</artifactId>
				<version>${spring-cloud.version}</version>
				<type>pom</type>
				<scope>import</scope>
			</dependency>
		</dependencies>
	</dependencyManagement>

```

### File application.properties

```
spring.zipkin.baseUrl: http://localhost:9411
spring.sleuth.sampler.percentage: 1
```

### Create new class :: ZipKinTracingAspect.java 
```
import brave.ScopedSpan;
import brave.Tracer;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.reflect.MethodSignature;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

import javax.inject.Inject;

@Component
@Aspect
public class ZipKinTracingAspect {
    @Value("${spring.application.name}")
    private String appName;

    @Inject
    private Tracer tracer;

    private ScopedSpan startNewSpan(String serviceName, String methodSignature) {
        final StringBuilder spanNameBuilder = new StringBuilder("/").append(methodSignature);

        final ScopedSpan span = tracer.startScopedSpan(spanNameBuilder.toString());
        if(span != null) {
            span.tag("peer.service", serviceName);
        }

        return span;
    }

    private void addErrorDetailsToSpan(ScopedSpan span, Throwable throwable) {
        if (span == null) {
            return;
        }

        span.error(throwable);
    }

    private void closeSpan(ScopedSpan span) {
        if (span == null) {
            return;
        }

        span.finish();
    }

    @Around("execution(public * com.example.workshophelloservice..*(..))")
    public Object traceAllMethodCalls(ProceedingJoinPoint pJoinPoint) throws Throwable {
        final MethodSignature methodSignature = (MethodSignature)pJoinPoint.getSignature();

        // We add local-ops after service name to signify that these spans are for internal method calls
        final String serviceName = appName + "-" + "local-ops";

        final String targetMethodSignature = methodSignature.toShortString();
        final ScopedSpan span = startNewSpan(serviceName, targetMethodSignature);
        try {
            return pJoinPoint.proceed();
        } catch (Exception exception) {
            addErrorDetailsToSpan(span, exception);
            throw exception;
        } finally {
            closeSpan(span);
        }
    }
}
```

### Update file XXXApplication.java
```
@SpringBootApplication
@EnableAspectJAutoProxy(proxyTargetClass=true)
public class WorkshopHelloServiceApplication {
...
}
```

### Working with Docker
```
$docker container run -d -p 9411:9411 --name zipkin openzipkin/zipkin
$docker container run -d -p 9999:8080 --link zipkin:zipkin demo:1.0.0
```

## Working with Another services
* Service 2 = https://github.com/up1/springboot-20190917

### Service 1 -> Service 2 with REST Template

File application.properties
```
# Bad way
service2.url=http://localhost:8082 

# Better way
service2.url=${SERVICE2_URL} 
```

File Controller
```
@Autowired
RestTemplate restTemplate;

@Value("${service2.url}")
private String service2Url;

@Bean
public RestTemplate getRestTemplate() {
    return new RestTemplate();
}

@GetMapping("/call")
public String callAnotherService() {
    String result = restTemplate.getForObject(service2Url + "/target", String.class);
    return result;
}
```
