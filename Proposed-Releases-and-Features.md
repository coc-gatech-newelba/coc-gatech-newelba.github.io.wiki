## We will have multiple product versions and each version will have its own set of releases.

The versions of our tools will build on each other; however, they will be independent, i.e. we will not provide an upgrade path to move from one version to another. Releases within a version will not introduce "breaks," i.e. the basic environment and architecture of the tools are guaranteed across releases.

**Alpha 0.5**  

| __component__ | __description__ |
| --- | --- |
| | |
| experiment generation | XLST templates + code generator |  
| cloud support | emulab / cmu |  
| benchmark | RUBBoS |  
| mScope monitors | event (Rubbos); collectl, sar, iostat |  
| entities | request events (components), resource (hw) data |  
| parsers | component, request-level (RequestSeparator), service_time, downstream_aggregation |
| data transformation | core analysis entities (Point-in-Time Response Time; Downstream Service Time; Resource Measures) |  
| data analysis | millianalyst v0.1 |  
| misc. | config. verification |  
| limitations | 1 mysql node |  


**Alpha 1.0**  

| __component__ | __description__ |
| --- | --- |
| | |
| experiment generation |  |  
| cloud support |  |  
| benchmark |  |
| mScope monitors | database-level request events |  
| entities |  |  
| parsers | audit_log processor; RequestSeparator to handle database events |
| data transformation |  |  
| data analysis | millianalyst v0.2 (include queuelength) |  
| misc. |  |  
| limitations |  |
 
alpha 1.0  

* supports multiple mysql nodes  
* database-level request processing (see 8/22/2017 note)  
* handle mysql audit log in RequestSeparator processor  


**Beta 1.0**  

| __component__ | __description__ |
| --- | --- |
| | |
| experiment generation | WEDFlow |  
| cloud support | NSF Cloud |  
| mScope monitors | event (Hadoop) |  
| automated parsing | os process, locks data |
| data tranformation | DSL |  
| data analysis | millianalyst (automated) |  
| misc. | NSF Cloud | 


**defintion of beta**  

these are additive requirements, i.e. in addition to *alpha*  

* which benchmarks?  
	* mapreduce?  
	* other n-tier?  
* what cloud environments?  
	* NSF Cloud  
	* Chameleon  
	* Docker  
	* supporting elba cluster, i.e. a standalone, local, physical cluster  
* what images?  
	* FC15Rubbos  
* parsers and how? what formats?  
	* lockstat - lock resource monitoring  
	* perf  
	* lock event monitoring  
* data warehouse or not? multi-experiment scope or one-experiment scope?  
	* TBD  
* ancillary scripts  
	* dependency verification can be included in beta  
	* check_dependencies parameter  
* parameters - make templates even more portable  
	* mscope parameter  
	* auxillary software parameter  
* functional features  
	* create aspects for all components  
	* incorporating Asynchronous templates; requires supporting additional component software such as:  
		* nginx  
		* async tomcat and jdbc connectors  
	* might need a request “joiner,” i.e. re-creating causal paths across logs  
	* might need to explore adding an additional layer on top of code pipeline  
		* adding Docker into the mix creates an exponential growth situation in that each environment now has a “running inside Docker” or not option  