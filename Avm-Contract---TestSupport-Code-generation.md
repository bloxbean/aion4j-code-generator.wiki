## Overview
This wiki explains about the Avm Test support code generation module. 
Avm library provides AvmRule api which helps to write JUnit test cases for a Java Smart Contract. AvmRule provides api to deploy, call contract methods from a test class. As AvmRule is a generic api, currently developer has to write some boilerplate code for each test cases.

Aion4j Test Support feature generates some helper classes which can be used in the test classes directly. It internally uses AvmRule and provides a contract specific api which is generated from the contract's abi file.

The aion4j test support code generation capability has been integrated with aion4j maven plugin to provide code generation capability as part of build. The code generation for Test Support is supported in Aion4j maven plugin 0.8.0-beta1 and later.

## Configuration
- Change aion4j maven plugin version to 0.8.0-beta1

