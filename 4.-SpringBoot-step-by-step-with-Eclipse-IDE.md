### Summary
1. + Mybatis & JUnit
2. + JPA & JUnit
3. + Redis 

### Basic Environment 
* Eclipse IDE for Enterprise Java Developers. Version: 2020-03 (4.15.0) Build id: 20200313-1211
* Apache Maven 3.0.5 (Red Hat 3.0.5-17)
* Maven home: /opt/maven
* Java version: 1.8.0_242, vendor: Oracle Corporation
* Java home: /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.242.b08-0.el7_7.x86_64/jre
* Default locale: en_US, platform encoding: UTF-8
* OS: CentOS 7. OS name: "linux", version: "3.10.0-327.el7.x86_64", arch: "amd64", family: "unix"

Method A. Steps to create a spring boot project using spring initializr:
* go to https://start.spring.io/, create a starter project and download it to local machine  
* project: maven project    language: java    SpringBoot: 2.2.6    dependencies: web
* mv downloaded zip file to eclipse workspace, unzip, import existing maven project into Eclipse
* start programming eg. create a controller

Method B. Steps to create a spring boot project using Spring Tools4
* Eclipse -> help -> Eclipse Marketplace, search for Spring Tools, install "Spring Tools 4 (aka Spring Tool Suite 4) 4.6.1.RELEASE. restart as instructed
* Eclipse -> File -> New -> Other, select Spring Boot -> Spring Starter Project -> Next
* choose type (maven), Java Version (8), packaging(jar), Language(Java), Group, artifact,  -> Next 

### configuration -- resources: application.yml, application.yaml, application.properties
  .yml grammar: [YAML Ain't Markup Language](https://yaml.org/spec/1.2/spec.html)

### Install MySQL on CentOS 7 [Link to MySQL Installation Page](https://github.com/zhiguangg/SpringBoot-Bybatis-JUnit-or-JPA-JUnit-Redis/wiki/Install-MySQL-CentOS-7)
### Integrate Mybatis --  Version 2.1.1 
### Integrate JUnit --
### Redis -- [Link to Redis Installation Page](https://github.com/zhiguangg/SpringBoot-Bybatis-JUnit-or-JPA-JUnit-Redis/wiki/How-to-Install-and-Configure-Redis-on-CentOS-7)