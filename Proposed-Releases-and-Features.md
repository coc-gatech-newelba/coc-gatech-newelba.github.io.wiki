## We will have multiple product versions and each version will have its own set of releases.

The versions of our tools will build on each other; however, they will be independent, i.e. we will not provide an upgrade path to move from one version to another. Releases within a version will not introduce "breaks," i.e. the basic environment and architecture of the tools are guaranteed across releases.

<br>

**Alpha 0.5**  

| __component__ | __description__ |
| --- | --- |
| experiment generation | XLST templates + code generator |  
| cloud support | emulab / cmu |  
| benchmark | RUBBoS |  
| mScope monitors | event (components); collectl, sar, iostat |  
| entities | request events (components), resource (hw) data |  
| parsers | component, request-level (RequestSeparator), service_time/point_in_time, mScopeTransform |
| data transformation | Point-in-Time Response Time; Downstream Service Time; Resources |  
| data analysis | millianalyst v0.1 |  
| misc. | config. verification |  
| limitations | single mysql node |  
| OS | FC15RubOral (image) |

<br>

**Alpha 1.0**  

Release Notes:  

* Supports request-specific processing in arbitrary topologies  
* Provides ability to support isolating requests across multiple mysql nodes  

| __component__ | __description__ |
| --- | --- |
| experiment generation |  |  
| cloud support |  |  
| benchmark |  |
| mScope monitors | events (database) |  
| entities | request events (queries) |  
| parsers | audit_log, RequestSeparator (database) |
| data transformation |  |  
| data analysis | millianalyst v0.2 (include queue_length) |  
| misc. |  |  
| limitations |  |

<br>

**Beta 1.0**  

| __component__ | __description__ |  
| --- | --- |  
| parameter | mscope_parameter |  
| template | asynchronous templates (nginx, tomcat, jdbc), Docker |  
| experiment generation | WEDFlow |  
| cloud support | NSF Cloud, Chameleon, local/standalone |  
| benchmark | hadoop, storm, django OSS |  
| mScope monitors | event (Hadoop), perf/o-profile, lockstat, nginx, aspect-based |  
| entities | OS process, locks |  
| parsers | proc_parser, lockstat_parser |
| data tranformation | DSL |  
| data analysis | millianalyst (automated) |  
| misc. | NSF Cloud |  
| limitations |  |  
| other | dependency verification, causal path joining across logs |
<br>