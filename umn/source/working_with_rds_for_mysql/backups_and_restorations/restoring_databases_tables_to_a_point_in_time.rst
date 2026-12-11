:original_name: rds_05_0036.html

.. _rds_05_0036:

Restoring Databases/Tables to a Point in Time
=============================================

Scenarios
---------

RDS allows you to restore databases or tables using point-in-time recovery (PITR). This ensures your data integrity and minimizes impact on the original instance performance. You can select databases or tables and restore them to a specified point in time. During database- or table-level PITR, RDS downloads the most recent full backup before that time point from OBS and restores it to a temporary DB instance, and then replays binlogs to that time point on the temporary instance. After that, data in the temporary databases or tables on the temporary instance is written back to the original instance without overwriting its data. The restoration duration depends on the data volume of the instance. The average restoration speed is 35 MB/s.

The time required depends on the amount of data to be restored on the DB instance. Restoring databases or tables will not overwrite data in the DB instance. You can select the databases or tables to be restored.

RDS for MySQL allows you to restore databases or tables of one instance or multiple instances at a time.

Prerequisites
-------------

After the restoration, new databases or tables will be generated in the DB instance. Ensure that the DB instance has sufficient storage space for the generated databases or tables.

Constraints
-----------

.. table:: **Table 1** Constraints

   +-------------------------------------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Category                                                                      | Constraints                                                                                                                                                                                                                                                                                                                                       |
   +===============================================================================+===================================================================================================================================================================================================================================================================================================================================================+
   | Constraints on the number of databases and tables that can be restored        | -  During table-level PITR, a maximum of 1,000 databases and 2,000 tables can be restored for a single instance at a time.                                                                                                                                                                                                                        |
   |                                                                               | -  During database-level PITR, a maximum of 1,000 databases and 20,000 tables can be restored for a single instance at a time.                                                                                                                                                                                                                    |
   +-------------------------------------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Constraints on scenarios where database or table restoration is not supported | -  Databases whose names contain periods (.) cannot be restored.                                                                                                                                                                                                                                                                                  |
   |                                                                               | -  Database-level PITR and table-level PITR are not supported for databases and tables that contain JSON virtual columns.                                                                                                                                                                                                                         |
   |                                                                               | -  If a table you selected does not exist at the specified point in time, the table will not be restored.                                                                                                                                                                                                                                         |
   |                                                                               | -  If a table to be restored contains generated columns before the restoration time point, the table cannot be restored.                                                                                                                                                                                                                          |
   +-------------------------------------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Constraints on fast restoration                                               | -  If the DB instance and the selected time point support fast restoration, you can select **Fast** for **Restoration Mode**.                                                                                                                                                                                                                     |
   |                                                                               | -  If your instance has XA transactions, select **Standard** for **Restoration Mode** because fast restoration can cause data loss.                                                                                                                                                                                                               |
   |                                                                               | -  During a fast restoration, if the target table is renamed in the replayed binlog, the target table may fail to be restored.                                                                                                                                                                                                                    |
   +-------------------------------------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Constraints on database and table restoration                                 | -  Exercise caution when performing table restoration. Improper operations can cause instance or service exceptions.                                                                                                                                                                                                                              |
   |                                                                               | -  During database- or table-level PITR, primary/standby instances and read replicas cannot be rebooted or deleted and their specifications cannot be modified.                                                                                                                                                                                   |
   |                                                                               | -  Database- or table-level PITR cannot restore views, stored procedures, or triggers. If these objects need to be restored, use instance-level restoration.                                                                                                                                                                                      |
   |                                                                               | -  During standard or fast table-level PITR, if a table contains foreign keys, the foreign keys will be dropped and the table structure will be modified.                                                                                                                                                                                         |
   |                                                                               | -  During database-level PITR, if you create new databases with the same names as the databases to be restored, the data in the new databases may be overwritten, causing data loss.                                                                                                                                                              |
   |                                                                               | -  During table-level PITR, if you create new tables with the same names as the tables to be restored, the data in the new tables may be overwritten, causing data loss.                                                                                                                                                                          |
   |                                                                               | -  If any level-2 partitioned table has been created or any level-2 partitioned table parameter has been modified, data may be incompatible after table-level PITR.                                                                                                                                                                               |
   |                                                                               | -  During database- or table-level PITR, the database or table information to be restored is read from the latest full backup before the selected time point. You can select any time point within the restoration time range. Therefore, a database or table can be restored to the earliest full backup time point when its information exists. |
   |                                                                               | -  If a DB instance has more than 20,000 tables, RDS does not collect the database and table metadata at a historical time point for performance purposes. Instead, RDS searches for the database and table information from the current instance for restoration.                                                                                |
   |                                                                               | -  If the target database or table is not displayed on the console but you have confirmed that it existed at the specified time point, you can create an empty database or table with the same name and then perform a restoration.                                                                                                               |
   +-------------------------------------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Constraints on batch database and table restoration                           | -  If you want to restore databases or tables of multiple instances at a time, the instances must be of the same engine version and in the **Available** state.                                                                                                                                                                                   |
   |                                                                               | -  You can select a maximum of 20 instances at a time for PITR.                                                                                                                                                                                                                                                                                   |
   +-------------------------------------------------------------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

Restoring Databases or Tables of a DB Instance
----------------------------------------------

#. Log in to the management console.

#. Click |image1| in the upper left corner and select a region and a project.

#. Click **Service List**. Under **Database**, click **Relational Database Service**. The RDS console is displayed.

#. On the **Instances** page, click the instance name.

#. In the navigation pane on the left, choose **Backups & Restorations**.

#. In the upper right corner of the page, choose **Restore to Point in Time** > **Restore Databases or Tables**.

#. On the displayed page, set the restoration date, time range, time point, restoration level, and restoration mode.

   Ensure that the target database or table to be used for restoration exists. If it does not exist, the restoration will still be performed, but no data will be restored.

   -  If you select database-level restoration, enter the name of the database to be restored in the search box.

      After the restoration is complete, a new database suffixed with a timestamp is generated in the DB instance. You can also rename the new database as needed.

      The database name must contain 1 to 64 characters. Only letters, digits, underscores (_), hyphens (-), and dollar signs ($) are allowed.

   -  If you select table-level restoration, enter the names of the database and table to be restored in the search box. If no result is found, click **Add** or **Import** under **Selected Tables** on the right.

      After the restoration is complete, a new table suffixed with a timestamp is generated in the DB instance. You can also rename the new table as needed.

      The table name must contain 1 to 64 characters. Only letters, digits, and underscores (_) are allowed. The table name cannot be the same as that of any other table in the same database.

#. Click **Next: Confirm**.

#. On the displayed page, confirm the information and click **Submit**.

#. On the **Instances** page, check that the DB instance status is **Restoring**. During the restoration, services are not interrupted.

   -  Data is restored at an average speed of 35 MB/s.
   -  Restoring databases or tables to a specified point in time does not affect new data. The restored databases or tables are temporary databases or tables with timestamp suffixes. You can manage the data in the temporary databases or tables as required.
   -  You can view the progress and result of restoring databases or tables to a specified point in time on the **Task Center** page.

Restoring Databases or Tables of Multiple Instances in Batches
--------------------------------------------------------------

#. Log in to the management console.

#. Click |image2| in the upper left corner and select a region and a project.

#. Click **Service List**. Under **Database**, click **Relational Database Service**. The RDS console is displayed.

#. On the **Instances** page, select multiple instances and choose **Restore Databases or Tables** above the instance list.

#. On the displayed page, set the restoration date, time range, time point, restoration level, and restoration mode.

   Ensure that the target database or table to be used for restoration exists. If it does not exist, the restoration will still be performed, but no data will be restored.

   -  If you select database-level restoration, enter the name of the database to be restored in the search box.

      After the restoration is complete, a new database suffixed with a timestamp is generated in the DB instance. You can also rename the new database as needed.

      The database name must contain 1 to 64 characters. Only letters, digits, underscores (_), hyphens (-), and dollar signs ($) are allowed.

   -  If you select table-level restoration, enter the names of the database and table to be restored in the search box. If no result is found, click **Add** or **Import** under **Selected Tables** on the right.

      After the restoration is complete, a new table suffixed with a timestamp is generated in the DB instance. You can also rename the new table as needed.

      The table name must contain 1 to 64 characters. Only letters, digits, and underscores (_) are allowed. The table name cannot be the same as that of any other table in the same database.

#. Click **Next: Confirm**.

#. On the displayed page, confirm the information and click **Submit**.

#. On the **Instances** page, check that the instances are **Restoring**. During the restoration process, services are not interrupted.

   -  Data is restored at an average speed of 35 MB/s.
   -  Restoring databases or tables to a specified point in time does not affect new data. The restored databases or tables are temporary databases or tables with timestamp suffixes. You can manage the data in the temporary databases or tables as required.
   -  You can view the progress and result of restoring databases or tables to a specified point in time on the **Task Center** page.

.. |image1| image:: /_static/images/en-us_image_0000001191211679.png
.. |image2| image:: /_static/images/en-us_image_0000001191211679.png
