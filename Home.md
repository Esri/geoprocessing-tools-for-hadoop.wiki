# Geoprocessing Tools for Hadoop

> [Here](https://github.com/Esri/gis-tools-for-hadoop/wiki) are tutorials on how to use these tools.

The [geoprocessing](http://resources.arcgis.com/en/help/main/10.1/index.html#//002s00000001000000) tools listed below are provided to simplify interaction between ArcGIS and Hadoop components.  They are written in python.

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
* If the remote path is a **file** and the local path is a **file**, the remote file will be copied to the local file path.
* If the remote path is a **directory** and the local path is a **file**, each file from the remote directory will be appended to the local file with a new line to separate each file.
* To fill in this GP tool, see the [tutorial on copying from HDFS to Features](https://github.com/Esri/gis-tools-for-hadoop/wiki/Getting-the-results-of-a-Hive-query-into-ArcGIS)


### Copy To HDFS
*Copy To HDFS* copies a local file to a remote file with the option to either append or overwrite an existing file in the remote HDFS.  

![Screenshot of Copy To HDFS](wiki/copy-to-hdfs.png)
> **Usage Notes**
* To fill in this GP tool, see the [tutorial on copying Features to HDFS](https://github.com/Esri/gis-tools-for-hadoop/wiki/Getting-a-Feature-Class-into-HDFSS)

### Execute Workflow
*Execute Workflow* executes an Oozie workflow application on a Hadoop system with the Oozie component installed.

![Screenshot of Execute Workflow](wiki/execute-oozie-workflow.png)

> **Usage Notes**
* This geoprocessing tool expects that the workflow XML has already been copied to HDFS and that the job properties file supplied to the tool points to that workflow.

### Features To JSON
*Features to JSON* converts a feature class to a JSON file format.  The JSON file format can be either Enclosed JSON or Unenclosed JSON.  See [JSON Formats](https://github.com/Esri/spatial-framework-for-hadoop/wiki/JSON-Formats).

![Screenshot of Features To JSON](wiki/features-to-json.png)
> **Usage Notes**
* To fill in this GP tool, see the [tutorial on copying Features to HDFS](https://github.com/Esri/gis-tools-for-hadoop/wiki/Getting-a-Feature-Class-into-HDFSS)

### JSON To Features
*JSON to Features* converts a JSON file to a feature layer

![Screenshot of JSON To Features](wiki/json-to-features.png)
> **Usage Notes**
* To fill in this GP tool, see the [tutorial on copying from HDFS to Features](https://github.com/Esri/gis-tools-for-hadoop/wiki/Getting-the-results-of-a-Hive-query-into-ArcGIS)