## Gurobi setup 

before `sbt run` you need to set these: 
 ```scala
 export GUROBI_HOME="/home/ec2-user/gurobi604/linux64"

  export PATH="${PATH}:${GUROBI_HOME}/bin"

  export LD_LIBRARY_PATH="${LD_LIBRARY_PATH}:${GUROBI_HOME}/lib"

  export GRB_LICENSE_FILE="/home/ec2-user/gurobi.lic" 
```
## Deploy to m2 repository 
### Dependency projects
This is for deploying a maven project with a new version while changing the version name in all project modules for example to `1.0.3-SNAPSHOT`. This is useful for testing the underlying maven projects such as lbjava which are not a module of our multi project but we often need to work on them/change them.  

```scala 
mvn versions:set -DnewVersion=1.0.3-SNAPSHOT
mvn install
```

###Model Jars
For each task that is accomplished as a part of Saul examples make a jar file of the best model(s), i.e. .lc and .lex files, 
```scala
jar cf jar-file input-file(s)

```
Then deploy the jar file to cogcomp repo such that it can be used as a dependency later when we need to use the pre trained models, 
```scala
Instructions using sbt
```  