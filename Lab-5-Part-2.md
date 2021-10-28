### Maven Clean Results (#2)
Running the project as Maven clean first downloads the POMs for 2 Maven clean plugins, then it deletes anything in the target folder. <br/>

### Maven Build Results (#3)
a. Yes, the build was successful. <br/>
b. According to the output, the .class files went to the project/target/classes folder. <br/>
c. In the system explorer, there is a single ConsoleApp class file. There are no test classes. This is expected, because compiling comes before testing in the build lifecycle. <br/>
d. `[INFO] Scanning for projects...
[INFO] 
[INFO] ------------------------< edu.studio:maven-lab >------------------------
[INFO] Building maven-lab 0.0.1-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ maven-lab ---
[INFO] Deleting C:\Users\aschm\Documents\School Stuff\Software Studio\Class Repos\lab5-maven-5930-f21-aschmult\target
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ maven-lab ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory C:\Users\aschm\Documents\School Stuff\Software Studio\Class Repos\lab5-maven-5930-f21-aschmult\src\main\resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.1:compile (default-compile) @ maven-lab ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 1 source file to C:\Users\aschm\Documents\School Stuff\Software Studio\Class Repos\lab5-maven-5930-f21-aschmult\target\classes
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  1.774 s
[INFO] Finished at: 2021-10-27T22:47:41-04:00
[INFO] ------------------------------------------------------------------------` <br/>

### Maven Clean Results (#4) 
Now, when you look in the project/target/classes folder, there are no compiled class files.

### Maven Test Results (#5)
a. Yes, there is a test file compiled to the project/target/test-classes folder. <br/>
b. Yes, the tests is listed as successful, so it passed. <br/>
c. One test was run, and it is called SampleTest. <br/>
d. The plugins found are: maven-resources-plugin, maven-compiler-plugin, maven-surefire-plugin, maven-plugin-annotations, maven-plugin-tools, maven-plugin-api, maven-plugin-descriptor, maven-plugin-registry, maven-plugin-parameter-documenter <br/>

### Maven Package Results (#6)
a. The final output of the package phase is a jar in the project/target folder. <br/>
b. The maven-jar-plugin was invoked to build the jar. <br/>
c. The output has metadata, which includes a POM, and the ConsoleApp class file, which is the structure we expected. <br/>

### Running Outside of Eclipse (#7)
b. `C:\Users\aschm\Documents\School Stuff\Software Studio\Class Repos\lab5-maven-5930-f21-aschmult\target>java -cp maven-lab-0.0.1-SNAPSHOT-jar-with-dependencies.jar edu.studio.sample.ConsoleApp
Hello Maven` <br/>

### Final Thoughts (#8)
In this lab, we learned the steps to take to make a build using Maven. It was a good hands-on learning experience, and I think it really helped me to better understand in a more practical way what exactly it is that Maven does. I have no corrections to the lab instructions.
