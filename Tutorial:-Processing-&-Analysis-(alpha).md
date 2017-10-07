Experiment Data Processing and Execution  
<br>
<br>
To build our parsers and data processing pipeline, ensure the following are installed and accessible from the location where the data will be processed:  

* gcc  
* Java 1.6+  
* python 3.5+  

There are three steps in order to use our tools to process your experiment's data:  

1. Building our tools  
2. Processing an experiment's data  
3. Analysis 

### Building our tools

To build our tools, navigate to the location of the cloned repository. Execute the following:

	chmod 755 build.sh
	./build.sh <path_of_cloned_repo> <path_to_jdk>
	source ~/.bashrc
	cd $DATATOOLS
	make all

Prior to processing the experiment data, execute the following preliminary steps:  



* Logon to /proj/Infosphere/&lt;username>/rubbos/results  
* `scp` the experiment tarball file to a location of your choosing. Make note of this location as it will be referenced when the data is processed  
* `unzip` tarball into the same directory containing the tarball  

To process the raw experiment output, run the following:  

* Prior to processing the data, the `/parsers` directory from the remote `git` source code repository needs to be cloned / copied to the location that was noted in the second step of the preliminaries, i.e. the location which contains the unzipped experiment results tarball. The following steps accomplish this task:  
	* `cd` to the location noted in the second step of the preliminaries from above  
	* Type `cd ./alpha/parsers/`  
	* Run `make`  
* Finally, run ./process_experiment.sh &lt;path_to_unzipped_directory> where &lt;path_to_unzipped_directory> is the path to the directory containing the unzipped tarball's contents  
* *Note:* please ensure the experiment tarball, the unzipped tarball contents and our tools source code are all contained in the same directory  

***other random items***

* first run runcparser.sh --> outputs component files  
* next, run service_time and point_in_time parsers --> outputs individual dst and pit files  
* next, run multifile_parser to join individual dst files together to create the dst tableau  
* next, run collectl parser --> outputs collectl tableau  
* inputs to millianalyst are:
	* dst tableau  
	* collectl tableau  
	* pit file  
