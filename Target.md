**The main objective of the work to implement a mechanism to connect to a data source by editing metadata.**
#
**The main objective of the project data source integration.**
#
Data warehouses are typically assembled from a variety of data sources with different formats and purposes. As such, ETL is a key process to bring all the data together in a standard, homogeneous environment.
#
The main task of ETL-application is to timely deliver data from external systems in the users system. As a rule, ETL- applications are used when transferring data to the external DW BI systems. Therefore, the organization of the ETL process is part of a project to develop DW.
#
![ETL-process](https://www.google.ru/search?q=etl&newwindow=1&espv=2&biw=1920&bih=965&tbm=isch&tbo=u&source=univ&sa=X&ei=ZNACVefHCpDhaMyygdgK&ved=0CCkQsAQ#imgdii=_&imgrc=t1hmdMVV_lXrLM%253A%3BRGQJTjVzY_saoM%3Bhttp%253A%252F%252Fwww.leganto.com%252Fwp-content%252Fuploads%252FResources%252FODS%252FODS_Best_Practices_files%252Fimage001.png%3Bhttp%253A%252F%252Fwww.leganto.com%252F%253Fpage_id%253D2015%3B571%3B287)
#
**Extract.** To start the ETL- process, it's necessary to retrieve data from one or more sources and to prepare them to phase conversion. The purpose of the data extraction step - bring data from disparate sources into a database.
#
**Transform.** After data collection is complete , you must convert them to accommodate the new location. The objective of phase transformation of data - to eliminate discrepancies in schema and attribute value conventions. A set of rules and scripts, usually performs the conversion of data from the source schema to the destination schema. 
#
**Load.** After the data is converted to accommodate DW, step of loading. When loading is recording converted detailed and aggregated data.
#
**_References:_**
#
>[ETL poll produces unexpected results](http://www.etltool.com/etl-poll-produces-unexpected-results/)
#
>Data Warehouse (a course of lectures).