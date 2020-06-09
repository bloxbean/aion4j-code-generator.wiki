## Overview
This wiki explains about the Avm Test support code generation module. 
Avm library provides AvmRule api which can be used in JUnit test cases for a Java Smart Contract. AvmRule provides api to deploy, call contract methods from a test class. As AvmRule is a generic api, currently developer has to write some boilerplate code for each test cases.

Aion4j Test Support module helps to generate some contract specific helper classes which can be used in the contract test class directly. It internally uses AvmRule and provides a contract specific api which is generated from the contract's abi file. The generated class contains a method for each contract method. These generated methods can be used to call the contract methods in a type-safe way. Similarly, it also generates a deploy method with deployment arguments.

The aion4j test support code generation capability has been integrated with aion4j maven plugin to provide code generation capability as part of build cycle. The code generation for Test Support is supported in Aion4j maven plugin 0.8.0-beta2 and later.

A sample contract using Aion4j Test support : https://github.com/satran004/avm-samples/tree/master/HelloAvmTestSupport/

## Configuration
- Change aion4j maven plugin version to 0.8.0-beta2
- Add "generate-test-support" goal to aion4j-maven-plugin section of pom.xml
   This will include test-support code generation step as part of build process. By doing this the Test support code should be automatically generated during maven build. 

- Now when you run ```mvn clean install```, the aion4j maven plugin reads contract's abi file and generates Test support helper class.

- Add the following plugin under <plugins> section to point the IDE to include the generated source class to IDE's source path.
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
                                <source>${project.build.directory}/generated-test-sources/aion4j-test-support</source>
                            </sources>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
```

- By default, the generated-test-support specific classes are generated under target/generate-test-sources/aion4j-test-support.

- Now run ```mvn clean install``` to build and generate test-support-class. If your contract name is com.test.HelloAvm, the code generator generates com.test.HelloAvmTestImpl class under generate-test-sources folder.

- Use test support class directly in test cases. The sample usage for HelloAvm contract is as follows
```
    @ClassRule
    public static AvmRule avmRule = new AvmRule(true);

    public static HelloAvmTestImpl helloAvmTestImpl;

    @Before
    public void deploy() {
        helloAvmTestImpl = new HelloAvmTestImpl(avmRule);
        helloAvmTestImpl.deploy("Hello Test Support");
    }

    @Test
    public void getString() {
        String data = helloAvmTestImpl.getString().getData();

        Assert.assertEquals("Hello Test Support", data);
    }

    @Test
    public void setString() {
        helloAvmTestImpl.setString("test123");

        String data = helloAvmTestImpl.getString().getData();

        Assert.assertEquals("test123", data);
    }
```
**Note:** In the above sample, HelloAvmTestImpl class is auto-generated during build from abi file.

- By default, the Avm test support class is generated under target/generate-test-source/... folder. So that it gets generated during every build.
- But if you want to generate this file somewhere under source folder, you can add the following configuration under aion4j-maven-plugin section in pom.xml. Then 
```
<generatedTestSupportSourceDir>${project.basedir}/src/main/java/com/test</generatedTestSupportSourceDir>
```
- If you don't want to run generate-test-support as part of build but want to run it on-demand basis, you can remove it from goal section. Then run the following command to generate test support code.
```
$> mvn aion4j:generate-test-support
```

### A sample generated class from abi (From Hello Avm sample)
The following class is auto-generated during build process.

```
package org.aion4j.avm.sample;

import avm.Address;
import org.aion.avm.embed.AvmRule;
import org.aion.avm.tooling.ABIUtil;
import org.aion.types.TransactionStatus;

import java.math.BigInteger;

/** Test support helper class for contract HelloAvm */
public class HelloAvmTestImpl {

  private AvmRule avmRule;

  // default address with balance
  private Address defaultAddress;
  private Address dappAddr;

  public HelloAvmTestImpl(AvmRule avmRule) {
    this.avmRule = avmRule;
    this.defaultAddress = avmRule.getPreminedAccount();
  }

  /** Call this method to deploy the contract in testclass * @param arg1 Deployment argument 1 */
  public Address deploy(String arg1, Class<?>... otherClasses) {
    return deploy(newRequestContext(), arg1, otherClasses);
  }

  /**
   * Call this method to deploy the contract in testclass
   *
   * @param context context with deployer address and value * @param arg1 Deployment argument 1
   */
  public Address deploy(RequestContext context, String arg1, Class<?>... otherClasses) {

    byte[] deployArgs = ABIUtil.encodeDeploymentArguments(arg1);

    byte[] dapp =
        avmRule.getDappBytes(org.aion4j.avm.sample.HelloAvm.class, deployArgs, 1, otherClasses);

    dappAddr =
        avmRule
            .deploy(
                context.sender(),
                context.value(),
                dapp,
                context.energyLimit(),
                context.energyPrice())
            .getDappAddress();

    return dappAddr;
  }

  private RequestContext newRequestContext() {
    return new RequestContext().sender(defaultAddress).value(BigInteger.ZERO);
  }

  public ResponseContext sayHello() {

    return sayHello(newRequestContext());
  }

  public ResponseContext sayHello(RequestContext context) {
    byte[] txData = ABIUtil.encodeMethodArguments("sayHello");
    AvmRule.ResultWrapper result =
        avmRule.call(
            context.sender(),
            dappAddr,
            context.value(),
            txData,
            context.energyLimit(),
            context.energyPrice());

    ResponseContext responseContext = new ResponseContext();
    responseContext.setResultWrapper(result);

    return responseContext;
  }

  public ResponseContext<String> greet(String arg1) {

    return greet(newRequestContext(), arg1);
  }

  public ResponseContext<String> greet(RequestContext context, String arg1) {
    byte[] txData = ABIUtil.encodeMethodArguments("greet", arg1);
    AvmRule.ResultWrapper result =
        avmRule.call(
            context.sender(),
            dappAddr,
            context.value(),
            txData,
            context.energyLimit(),
            context.energyPrice());

    ResponseContext<String> responseContext = new ResponseContext<String>();
    responseContext.setResultWrapper(result);

    TransactionStatus transactionStatus = result.getReceiptStatus();
    if (transactionStatus.isSuccess()) {
      byte[] data = result.getTransactionResult().copyOfTransactionOutput().get();

      if (data != null) {
        String resultData = (String) result.getDecodedReturnData();
        responseContext.setData(resultData);
      }
    }

    return responseContext;
  }

  public ResponseContext<String> getString() {

    return getString(newRequestContext());
  }

  public ResponseContext<String> getString(RequestContext context) {
    byte[] txData = ABIUtil.encodeMethodArguments("getString");
    AvmRule.ResultWrapper result =
        avmRule.call(
            context.sender(),
            dappAddr,
            context.value(),
            txData,
            context.energyLimit(),
            context.energyPrice());

    ResponseContext<String> responseContext = new ResponseContext<String>();
    responseContext.setResultWrapper(result);

    TransactionStatus transactionStatus = result.getReceiptStatus();
    if (transactionStatus.isSuccess()) {
      byte[] data = result.getTransactionResult().copyOfTransactionOutput().get();

      if (data != null) {
        String resultData = (String) result.getDecodedReturnData();
        responseContext.setData(resultData);
      }
    }

    return responseContext;
  }

  public ResponseContext setString(String arg1) {

    return setString(newRequestContext(), arg1);
  }

  public ResponseContext setString(RequestContext context, String arg1) {
    byte[] txData = ABIUtil.encodeMethodArguments("setString", arg1);
    AvmRule.ResultWrapper result =
        avmRule.call(
            context.sender(),
            dappAddr,
            context.value(),
            txData,
            context.energyLimit(),
            context.energyPrice());

    ResponseContext responseContext = new ResponseContext();
    responseContext.setResultWrapper(result);

    return responseContext;
  }
}

```


