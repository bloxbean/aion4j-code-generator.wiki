## Overview
This wiki explains about the javascript client side code generation support for Avm Smart contract. 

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
- The build process generates javascript client code under ```target/generated-sources/aion4j-js-client``` folder and also creates a zip archive ```<artifactid>-js-client-<version>.zip``` under ```target``` folder.
- The following files are generated
1. contract-deploy.js      : To deploy an avm contract jar.
1. contract.js             : To call and send transaction for a contract method.
1. contract-deploy-abi.js  : To deploy avm contract jar. It uses higher level avm javscript api.
1. contract-abi.js         : To call and send transaction for a contract method.It uses higher level avm javscript api.
1. package.json            : For dependencies

## How to use
- Extract the ```*js-client-<version>.zip``` to a folder. This will create a ```js-client``` folder with all generated javascript files.
- Copy the contract jar (example: ```HelloAvm-1.0-SNAPSHOT.zip```) to js-client folder.

### Deploy contract jar
- Go to ```js-client``` extracted folder.
- Edit ```contract-deploy.js``` to add web3 endpoint, private key.
- Run npm install to install required dependencies (aion-web3, bn.js)
```
$>npm install
```
- Run contract-deploy.js using node to deploy the contract jar
```
$>node contract-deploy.js
```
**Note:** You can also use contract-deploy-abi.js for deployment. This file uses higher level avm api.

### Contract call
To call a contract method or send transaction for a method call, you need to use contract.js or contract-abi.js. 
- Open contract.js and replace the correct values for web3 endpoint, private key and contract address.
- For every method in contract, you can find a corresponding method in contract.js. The first argument of the generated method is ```value``` and rest of the arguments are same as the original method arguments in contract's method.
- Similarly,for every method in contract, you can find a <method>_call method. The *_call method uses eth_call internally. The signature of a *_call method is exactly same as the original contract method.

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

**Sample output**
```
$ node contract.js 
Account : 0xa071a6b00daea070b1abe45ac56acd21248a160001d2508ae3468cbef1a2bac2
Response : 

Hello AVM
```

```
$ node contract.js 
Account : 0xa071a6b00daea070b1abe45ac56acd21248a160001d2508ae3468cbef1a2bac2
{ messageHash:
   '0x735728ed28e9a9724198530c12eee28cb0b5008d2a8abb0a59bbb0e13c3fccce',
  signature:
   '0xe009b8d90b1ed7a8b57fe93cf8feb5f8247fe3379d1a49d1ce3a13cbd9ea69cb7dafcb4be6318063c3e7b4cd67aa6ea1a766ccaea7332da68c78c7f84dbeaaa0b1aeaa6a33b776449f80e8bda3c84b3ba938f2da4268e8a2b007f32166126f01',
  rawTransaction:
   '0xf8a80ca0a0e17853ad2c052c0b11950c4f51aaaec54b1a46a63f168ddb97c381e64e3dbc008c210009676574537472696e67870593ab04aecac0831e84808800000002540be40001b860e009b8d90b1ed7a8b57fe93cf8feb5f8247fe3379d1a49d1ce3a13cbd9ea69cb7dafcb4be6318063c3e7b4cd67aa6ea1a766ccaea7332da68c78c7f84dbeaaa0b1aeaa6a33b776449f80e8bda3c84b3ba938f2da4268e8a2b007f32166126f01' }
Receipt received!
txHash = 0x735728ed28e9a9724198530c12eee28cb0b5008d2a8abb0a59bbb0e13c3fccce

```


