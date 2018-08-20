# Introduction
This page will describe in detail how to set an initial C working environment for Windows 10, with Eclipse C/C++.

# IDE
## Eclipse C/C++
The IDE used is **Eclipse**:

[Download Eclipse C\C++](http://www.eclipse.org/downloads/packages/release/photon/r/eclipse-ide-cc-developers)

Additional necessary dependency is the Java Development Kit (JDK):

[Java SDK](https://www.oracle.com/technetwork/java/javase/downloads/index.html)

# First project
Open new C Project by selecting **File->New->New C/C++ Project**, create **Makefile Project**.

Try to run Project->Build

If encountered by the message 'Build not configured correctly', it may be due to the fact no linux buildtools are installed or are in the PATH env. variable.

An easy way to get the necessary tools is installing git for Windows.

