### Overview

`Routine Runner` use external classpath for dynamically adding new modules to extending functionality. In case when module don’t have dependencies you simply download it and put in specified directory. But almost always module depend on some other modules (logging libraries, db drivers, etc) and their number often reaches tens of artifacts.

This tutorial describes how install module with its dependencies using Maven plugins.

_**Note:**_ For all operations use **Maven2**. With later version operability is not guaranteed.

### Installation process

Installation can be divided into steps:
- add custom repositories to Maven (optional);
- install module with script.

#### Add custom repositories to Maven

By default Maven search artifacts in `Maven Central` repository. If your module stored in other repository (JCenter, Bintray, etc) you need add repository to Maven settings. If repository provide public access without authentication you can skip this step and add repository as command line parameter.

Repositories configuration store in `settings.xml`. There are two locations where a settings.xml file may live:
- The Maven install: `$M2_HOME/conf/settings.xml`;
- A user’s install: `${user.home}/.m2/settings.xml`.

Set authentication parameters for repository you can only in setting.xml file in section `servers`:
```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                      http://maven.apache.org/xsd/settings-1.0.0.xsd">
  <servers>
    <server>
        <id>{repository id}</id>
        <username>{username}</username>
        <password>{password}</password>
    </server>
  </servers>
  <profiles>
    <profile>
      <activation>
        <activeByDefault>true</activeByDefault>
      </activation>
      <repositories>
        <repository>
          <id>{repository id}</id>
          <name>example repository</name>
          <url>{repository url to artifacts}</url>
          <layout>default</layout>
        </repository>
      </repositories>
    </profile>
  </profiles>
</settings>
```
This example add credentials for repository and add it to maven known repository list.

If repository provide public access you define only information about repository location:
```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                      http://maven.apache.org/xsd/settings-1.0.0.xsd">
  <profiles>
    <profile>
      <activation>
        <activeByDefault>true</activeByDefault>
      </activation>
      <repositories>
        <repository>
          <id>jcenter</id>
          <name>Jcenter repo</name>
          <url>http://jcenter.bintray.com</url>
          <layout>default</layout>
        </repository>
      </repositories>
    </profile>
  </profiles>
</settings>
```

Last operation is optional. You can provide repository URL as command parameter. But for regular use this variant is more practical.

#### Install module with mod-install script

After adding repositories to maven list we can install needed modules. Fro installation use [mod-install](https://github.com/ametiste-oss/ametiste-routine-framework/blob/master/ametiste-routine-runner/bin/mod-install) script (must have `+x` rights). 

Script download pom file for target mod and copy it and mod dependencies to bundles directory. To install `tasklog` mod you need execute next command:

```bash
./mod-install -g org.ametiste.routine -m ametiste-routine-mod-tasklog -v 0.2.0 -b /opt/routine-runner/bundles
```

where:
- `-g` - module group (default value is `org.ametiste.routine`);
- `-m` - module name;
- `-v` - module version;
- `-b` - bundles directory for install.

Default repository in script is `http://dl.bintray.com/ametiste-oss/maven`. So if install core mods you no need add any repos in maven settings. If install mods from custom repository you need add it to maven or extend script with new parameter (see [here](#Add custom repositories to Maven)).

##### Restrictions

Script install mod without transitive dependencies. So if module depends on other you need install it separately.

For example if you need install `backlog` you need install `mod-tasklog` and `mod-backlog`:
```bash
./mod-install -g org.ametiste.routine -m ametiste-routine-mod-tasklog -v 0.2.0 -b /opt/routine-runner/bundles
./mod-install -g org.ametiste.routine -m ametiste-routine-mod-backlog -v 0.2.0 -b /opt/routine-runner/bundles
```