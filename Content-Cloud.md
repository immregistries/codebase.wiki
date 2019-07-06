# Overview
The Content Cloud is a new way to retrieve the latest updates to vaccine code sets from the CDC.  Using an identifier for your organization (a mnemonic), you can subscribe to code set updates, and download them.

# Code Set Access Options
## Content Cloud Agent
The CDC has delivered a desktop client which makes use of the Content Cloud service called the Content Cloud Agent.  It is a [java executable](ClinicalArchitectureContentCloudInstall.jar) which requires using java version 1.8.

This application, once installed, will manage the subscription and downloading of new packages that are released via the Content Cloud.

## Content Cloud Web Services
The back end services used by the Content Cloud Agent are available for direct use.  Using the RESTful webservices, developers could write into applications the same operations performed by the desktop client.  The webservices provide a mechanism to subscribe to updates, and to find the ftp location of the updated code sets.

The CDC provided descriptions of the services available in the [Developer Guide](VocabDeveloperReference.pdf), as well as [example integration code in C#](CCASampleCode).  Further definition of the programming interface can be found in the [OpenAPI specification](files/symedical-distribution.yml)

## Download updates from the CDC website
The CDC will continue to update the public website with code set updates as they do today.

# Reference Links
* [Content Cloud Agent Installer](ClinicalArchitectureContentCloudInstall.jar)
* [Content Cloud Developer Reference](VocabDeveloperReference.pdf)
* [Cloud Agent C# Example Code](CCASampleCode)
* [OpenAPI specification](files/symedical-distribution.yml)
