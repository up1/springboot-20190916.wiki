Welcome to the springboot-20190916 wiki!
```
$git clone https://github.com/up1/springboot-20190916.git
$cd springboot-20190916

// Build with Apache Maven
$docker container run --rm -w /src \
 -v $(pwd):/src \
 openjdk:8u222-jdk-stretch ./mvnw package
$docker image pull openjdk:8u222-jre-stretch

// Build image
$docker image build -t demo:1.0.0 -f Dockerfile .

// Create container
$docker container run -d -p 9999:8080 demo:1.0.0
```
