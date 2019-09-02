## Overview
This wiki explains about the Avm Test support code generation module. 
Avm library provides AvmRule api which helps to write JUnit test cases for a Java Smart Contract. AvmRule provides api to deploy, call contract methods from a test class. As AvmRule is a generic api, currently developer has to write some boilerplate code for each test cases.

Aion4j Test Support feature generates some helper classes which can be used in the test classes directly. It internally uses AvmRule and provides a contract specific api which is generated from the contract's abi file.

The aion4j test support code generation capability has been integrated with aion4j maven plugin to provide code generation capability as part of build. The code generation for Test Support is supported in Aion4j maven plugin 0.8.0-beta1 and later.

## Configuration
- Change aion4j maven plugin version to 0.8.0-beta1
- Add "generate-test-support" goal to aion4j-maven-plugin section of pom.xml
   This will include test-support code generation step as part of build. By doing this the Test support code should be automatically generated during maven build. 

- Now when you run ```mvn clean install```, the aion4j maven plugin reads contract's abi file and generates Test support helper class.

- Add the following plugin to point the IDE to include the generated source class to IDE's source path.
```
 <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>build-helper-maven-plugin</artifactId>
                <executions>
                    <execution>
                        <phase>generate-test-sources</phase>
                        <goals>
                            <goal>add-source</goal>
                        </goals>
                        <configuration>
                            <sources>
                                <source>${project.build.directory}/generated-sources/aion4j-test-support</source>
                            </sources>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
```

- By default, the generated-test-support specific classes are generated under aion4j-test-support folder under generate-test-sources.
- Now run ```mvn clean install``` to build and generate test-support-class. If your contract name is com.test.HelloAvm, the code generator generates com.test.HelloAvmTestImpl class under generate-test-sources folder.

- Use test support class directly in test cases.



