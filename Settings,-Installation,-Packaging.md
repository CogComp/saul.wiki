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
Then deploy the jar file to cogcomp repo such that it can be used as a dependency later when we need to use the pre trained models. The following steps explain how to do so: 


**Step 1:** First create a [jar file](https://docs.oracle.com/javase/tutorial/deployment/jar/build.html
) of your model files. This is usually done by: 
```
jar cf jar-file input-file(s)
```
Usually it is a good practice to put the model files in a folder which is compatible with your example. For example for `POSTagger` example, put your model files under the following folder structure before making the jar file:
```
edu/illinois/cs/cogcomp/saulexamples/nlp/POSTagger/
```

**Step 2:** Move your created jar file to the maven repository. On one of the group machines, run the following script: 
```
m2repository=scp://bilbo.cs.illinois.edu:/mounts/bilbo/disks/0/www/cogcomp/html/m2repo
grp=edu.illinois.cs.cogcomp
 
file=NAME_OF_YOUR_JAR_FILE
version=VERSION
artifact=NAME_OF_ARTIFACT
 
/shared/grandpa/opt/maven/apache-maven-2.2.1/bin/mvn deploy:deploy-file \
   -Durl=$m2repository \
   -DrepositoryId=CogcompSoftware \
   -Dfile=$file \
   -DgroupId=$grp \
   -Dversion=$version \
   -DartifactId=$artifact \
   -Dpackaging=jar
```

where `NAME_OF_YOUR_JAR_FILE` is name of your java file (e.g. `my-models.jar`), `NAME_OF_ARTIFACT` is the name of the artifacts (e.g `saul-pos-tagger-models`), and `VERSION` is the version number (e.g. `version=1`). 
After doing this you should be able to your jar files under [this folder](cogcomp.cs.illinois.edu/m2repo/edu/illinois/cs/cogcomp/). If it is not there, it might be due to permission issue, in which case you can log into biblo and go to `/mounts/bilbo/disks/0/www/cogcomp/html/m2repo/edu/illinois/cs/cogcomp/` and fix it. 

** Step 3:** Add your jar file as a dependency in your project. 
For example: 
```scala 
"edu.illinois.cs.cogcomp" % "saul-pos-tagger-models" % "1.0",
```
