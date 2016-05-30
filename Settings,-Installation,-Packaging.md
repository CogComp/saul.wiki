 Gurobi setup before `sbt run`: 

 `
 export GUROBI_HOME="/home/ec2-user/gurobi604/linux64"

  export PATH="${PATH}:${GUROBI_HOME}/bin"

  export LD_LIBRARY_PATH="${LD_LIBRARY_PATH}:${GUROBI_HOME}/lib"

  export GRB_LICENSE_FILE="/home/ec2-user/gurobi.lic" 
`
## Deploy to m2 repository 
Deploying with a new version name while changing the version name in all project modules

```scala 
mvn versions:set -DnewVersion=1.0.3-SNAPSHOT
mvn install
```
