## Metric with [Prometheus](https://prometheus.io/) and [Grafana](https://grafana.com)
* **Prometheus** = Time-series database to keep metric data of service
* **Grafana** = Visualization of data

## Step to implement in Spring Boot

**1. Add dependency in file pom.xml**
```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
    <version>1.2.1</version>
</dependency>
```

**2. Enable all url of Actuator in file application.properties**
```
management.endpoints.web.exposure.include=*
```

**3. Try to access /actuator/prometheus of service**

**4. Download and install Prometheus**
* https://prometheus.io/download/
* Start with command `prometheus` or `prometheus.exe`
* Open url=http://localhost:9090
* Configuration in file `prometheus.yml`
* Restart Prometheus

**5. Visualize data from Prometheus with Grafana**
* [Download grafana](https://grafana.com/grafana/download)
* Start Grafana `bin\grafana-server`
* Open url=http://localhost:3000
* Add datasource = Prometheus
* Create dashboard ...
* Have fun !!!

### Create your metric
```
@Autowired
private MeterRegistry meterRegistry;

@GetMapping("/hi/{name}")
public String hi(@PathVariable String name) {

    // Metric name = tracking.user
    Counter counter = meterRegistry.counter("tracking.user", "username", name);
    counter.increment();

    return "Hi, " + name;
}
```

