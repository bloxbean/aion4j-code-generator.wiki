## Overview
This wiki explains about the javascript client side code generation for Avm Smart contract. 

## Pr-requisites:
* Aion4j Maven Plugin - 0.8.0-beta4 or later
* Nodejs, npm

## Configure pom.xml

- Update contract project's pom.xml to add ```generate-js-client``` goal for "aion4j-maven-plugin" under "default" profile.

```
<plugin>
     <groupId>org.aion4j</groupId>
      <artifactId>aion4j-maven-plugin</artifactId>
       ...
       ...
       <executions>
          <execution>
               <goals>
                  ...
                    <goal>postpack</goal>
                    <goal>generate-test-support</goal>
                    <goal>generate-js-client</goal>
               </goals>
           </execution>
        </executions>
</plugin>
```

## Code Generation
- Build the project ```mvn clean package```
- The build process generate javascript client code under target/aion4j-js-client folder and also creates a zip archive <artifactid>-js-client-<version>.zip under target folder.

## How to use
- Extract the *js-client-<version>.zip to a folder. This will create a js-client folder with all generated javascript files.
- Copy the contract jar (example: ```HelloAvm-1.0-SNAPSHOT.zip```) to js-client folder.

### Deploy contract jar
- Go to js-client extracted folder.
- Edit contract-deploy.js to add web3 endpoint, private key.
- Run npm install to install required dependencies (aion-web3, bn.js)
```
$>npm install
```
- Run the contract-deploy.js javascript file to deploy the contract jar
```
$>node contract-deploy.js
```
Note: You can also use contract-deploy-abi.js for deployment. This file uses higher level avm api.

### Contract call
To call a contract method or send a transaction for method call, you need to use contract.js or contract-abi.js. 
- Open contract.js and replace the correct values for web3 endpoint, private key and contract address.
- For every methods= in contract, you can find a corresponding method in contract.js. The first argument and of the generated method is ```value``` and rest of the arguments are same as the method arguments in contract's method.
- Similarly,for every method in contract, you can find a <method>_call method. This *_call method uses eth_call internally. The signature of a *_call method is exactly same a the original contract method.

- Open contract.js, add the method you want to call at the end of the file.
```
/**************************************  Contract call transactions Ends **************************************/

//Place your method call here

getString_call();
```

- Now, run contract.js
```
$>node contract.js
```


