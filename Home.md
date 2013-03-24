# Geoprocessing Tools for Hadoop

The [geoprocessing](http://resources.arcgis.com/content/geoprocessing/10.0/about) tools listed below are provided to simplify interaction between ArcGIS and Hadoop components.  They are written in python.

* [Copy From HDFS](.#copy-from-hdfs)
* [Copy To HDFS](.#copy-to-hdfs)
* [Execute Workflow](.#execute-workflow)
* [Features To JSON](.#features-to-json)
* [JSON To Features](.#json-to-features)

---

### Copy From HDFS 
*Copy From HDFS* copies a file or directory from a remote [HDFS](http://en.wikipedia.org/wiki/Hadoop_Distributed_File_System#Hadoop_Distributed_File_System) to a local file system.

![Screenshot of Copy From HDFS](wiki/copy-from-hdfs.png)

> **Usage Notes**
* If the remote path is a **directory** and the local path is a **directory**, each file from the remote directory will be copied to the local directory.
* If the remote path is a **directory** and the local path is a **file**, each file from the remote directory will be appended to the local file with a new line to separate each file.
* If the remote path is a **file** and the local path is a **file**, the remote file will be copied to the local file path.

### Copy To HDFS
*Copy To HDFS* copies a local file to a remote file with the option to either append or overwrite an existing file in the remote HDFS.  

![Screenshot of Copy To HDFS](wiki/copy-to-hdfs.png)

### Execute Workflow
*Execute Workflow* executes an Oozie workflow application on a Hadoop system with the Oozie component installed.

![Screenshot of Execute Workflow](wiki/execute-oozie-workflow.png)

> **Usage Notes**
* This geoprocessing tool expects that the workflow XML has already been copied to HDFS and that the job properties file supplied to the tool points to that workflow.

### Features To JSON
*Features to JSON* converts a feature class to a JSON file format.  The JSON file format can be either Enclosed JSON or Unenclosed JSON.  See [JSON Formats](https://github.com/Esri/spatial-framework-for-hadoop/wiki/JSON-Formats).

![Screenshot of Features To JSON](wiki/features-to-json.png)

### JSON To Features
*JSON to Features* converts a JSON file to a feature layer

![Screenshot of JSON To Features](wiki/json-to-features.png)
