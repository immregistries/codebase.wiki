This repository is supports applications that need coded values and their relationships to each other for the purposes of understanding and verifying immunization information encoded in messages and databases. This repository is updated on a regular basis with new codes and concepts from the [Centers for Disease Control and Prevention (CDC) IIS Code Sets webpage](https://www.cdc.gov/vaccines/programs/iis/code-sets.html). This information is augmented with machine processable concepts that are not yet supplied by CDC but are necessary to implement MQE, AIRA testing, and DAR rules. 

It's important to note that while GitHub repositories are often used for storing code that can be executed, this repository only stores documents and XML content. The Git mechanism is being used to track changes and to distribute information. There are supporting applications that help manage this data but they are stored in other projects:
* [CodeBase Util](https://github.com/immregistries/codebase-util/wiki) - Used to help format XML files and import CDC data
* [CodeBase Client](https://github.com/immregistries/codebase-client) - Java library that gives easy access to codebase information, used by MQE to access XML

### Organization of Repository
* **/base** Holds code sets that can be distributed and used
  * **/sets** XML fragments for each of the code tables, held here for easier viewing of change history
  * **/Compiled.xml** all the XML fragments joined into a single table, this is the file that should be used by other projects
* **/cdc-source** Source documents downloaded from the CDC website
* **/other-source** Other source documents, not from CDC website, used to inform codebase values, kept for documentation and support

### Format of Code Sets

The [Vaccination CVX Code.xml](https://github.com/immregistries/codebase/blob/master/base/sets/Vaccination%20CVX%20Code.xml) gives the fullest example of the format of the Code Set XML. 

* **label** A human readable label for the codeset
* **type** A unique and stable identifier for this code set, used for reference in other code sets
* **code** Repeated for every code that is in this code set
  * **value** A unique an stable identifier for the code in the code set
  * **label**  A human readable label for this code value
  * **description** Additional human readable information with more detail
  * **code-status** The current status of this code within the code set
    * **Valid** The code is good for use in a general sense, specific use cases may vary _Please note that CDC defines an vaccine that is no longer valid for administration as Inactive, but this project considers these codes as Valid if they could still be used to encode older vaccine administrations_
    * **Deprecated** The code should no longer be used, it has been superseded by another one
  * **reference** Links this code concept to another code in a different code set, this link is a bidirectional link, there will also be a link on this referenced code back to this code, a link indicates that there is a connection but doesn't indicate the strength, meaning, or direction of the connection
  * **use-date** The dates when this concept could be used in any situation, this is particularly useful for giving a time scope to the use of vaccine codes that the CDC considers Invalid and which this project will attempt to indicate which time range the vaccine code is appropriate for use in
    * **not-before** The date when this code first became valid for use, any time before this is not possible or not correct, for example the vaccine was not manufactured before this date and so it's impossible that it could have been administered before this date
    * **not-expected-before** The date when this code first came into general use, administration may be possible before this date but would not be expected
    * **not-expected-after** The date when this code was not longer in general use, administration may be possible
    * **not-after** The date when this code should not longer be used, for example when the vaccine was no longer manufactured and all old vaccine has been administered or expired
  * **use-age** The age of the patient (in months) when it is expected this vaccination might be given, this range is a rough and inclusive, not as specific as ACIP recommendations (for example many vaccinations have 1 month as the start when ACIP indicates the vaccination is not valid until at least 6 weeks - 4 days of age) and includes administration of vaccination for special conditions, this age range is used mostly to indicate which vaccinations are for children vs adults and which should be administered at date of birth and which ones should not
     * **not-before-month** The first month when this code could be used for a patient of this age in months
     * **not-after-month** The last month when this code could be used for a patient of this age in months
   * **concept-type** Currently only populated for Vaccination CVX Code and indicates a classification of CVX codes, as CVX codes include a wide range of concepts, this helps give them a little more classification, this roughly corresponds to the status that CDC assigns the [CVX code](https://www2a.cdc.gov/vaccines/iis/iisstandards/vaccines.asp?rpt=cvx)
     * **vaccine** An administratable vaccine in the US
     * **unspecified** A vaccine concept that represents a class of vaccines but not specific enough to support a complete immunization history, for example specifying Polio vs IPV or OPV, which are more specific
     * **foreign vaccine** An administratable vaccine someplace in the world but not the US
     * **pending** A vaccine that is expected to be active in the future but is not yet, equivalent to CDC status of Pending
     * **never active** A vaccine that was conceptualized but never made it to market
  * **test-age** A hint to test apparatus a good age for an example patient where this code might be used, very useful when generating testing data to ensure that sensible data sets are created, for example when creating a test message for DTaP a test age of 2 years is appropriate while a test age of 10 years doesn't make sense, that patient should be given Tdap, this seems similar to use-age, but use-age is a very wide range, this is only for testing and indicates the best age to use for testing purposes
