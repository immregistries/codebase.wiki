This project was originally created to support the needs of the [Message Quality Evaluation (MQE) Tool](https://github.com/immregistries/mqe/wiki). But it has since been tapped by other projects, including the American Immunization Registry  (AIRA) Measurement and Improvement initiative and the National Standards and Technology (NIST) Data-at-Rest (DAR) tool for Immunization Information Systems (IIS). 

This repository is supports applications that need coded values and their relationships to each other for the purposes of understanding and verifying immunization information encoded in messages and databases. This repository is updated on a regular basis with new codes and concepts from the [Centers for Disease Control and Prevention (CDC) IIS Code Sets webpage](https://www.cdc.gov/vaccines/programs/iis/code-sets.html). This information is augmented with machine processable concepts that are not yet supplied by CDC but are necessary to implement MQE, AIRA testing, and DAR rules. 

It's important to note that while GitHub repositories are often used for storing code that can be executed, this repository only stores documents and XML content. The Git mechanism is being used to track changes and to distribute information. There are supporting applications that help manage this data but they are stored in other projects:
* [CodeBase Util](https://github.com/immregistries/codebase-util/wiki) - Used to help format XML files and import CDC data
* [CodeBase Client](https://github.com/immregistries/codebase-client) - Java library that gives easy access to codebase information, used by MQE to access XML

Organization of Repository
* **/base** Holds code sets that can be distributed and used
* * **/sets** XML fragments for each of the code tables, held here for easier viewing of change history
* * **/Compiled.xml** all the XML fragments joined into a single table, this is the file that should be used by other projects
* **/cdc-source** Source documents downloaded from the CDC website
* **/other-source** Other source documents, not from CDC website, used to inform codebase values, kept for documentation and support

The 
