:original_name: rds_09_0059.html

.. _rds_09_0059:

Restoring Databases/Tables to a Point in Time
=============================================

Scenarios
---------

RDS allows you to restore databases or tables using point-in-time recovery (PITR). This ensures your data integrity and minimizes impact on the original instance performance. You can select databases or tables and restore them to a specified point in time. During database- or table-level PITR, RDS downloads the most recent full backup before that time point from OBS and restores it to a temporary DB instance, and then replays WALs to that time point on the temporary instance. After that, data in the temporary databases or tables on the temporary instance is written back to the original instance without overwriting its data.

The time required depends on the amount of data to be restored on the DB instance. Restoring databases or tables will not overwrite data in the DB instance. You can select the databases or tables to be restored.

RDS for PostgreSQL supports restoration of databases or tables of only one DB instance at a time.

Prerequisites
-------------

After the restoration, new databases or tables will be generated in the DB instance. Ensure that the DB instance has sufficient storage space for the generated databases or tables.

Constraints
-----------

.. table:: **Table 1** Constraints

   +-------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Category                                                                      | Constraints                                                                                                                                                                                                                                                                                                                                                        |
   +===============================================================================+====================================================================================================================================================================================================================================================================================================================================================================+
   | Constraints on the number of databases and tables that can be restored        | -  Table PITR can restore a maximum of 2,000 tables for a single instance at a time. If the number of tables to be restored exceeds 2,000, you can restore the entire instance to a point in time. For details, see :ref:`Restoring a DB Instance to a Point in Time <rds_09_0029>`.                                                                               |
   |                                                                               | -  Database PITR can restore a maximum of 2,000 databases for a single instance at a time, and the total number of objects in all the databases cannot exceed 20,000. If you want to restore more databases or tables at a time, you can restore the entire instance using PITR. For details, see :ref:`Restoring a DB Instance to a Point in Time <rds_09_0029>`. |
   +-------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Constraints on scenarios where database or table restoration is not supported | Databases whose names contain periods (.) cannot be restored.                                                                                                                                                                                                                                                                                                      |
   +-------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Constraints on database and table restoration                                 | -  Exercise caution when performing table restoration. Improper operations can cause instance or service exceptions.                                                                                                                                                                                                                                               |
   |                                                                               | -  To prevent restoration failures and impact on original data, table-level restoration removes foreign key constraints, inheritance relationships, partition relationships and triggers, and renames indexes and associated sequences. Database-level restoration does not restore subscriptions.                                                                 |
   |                                                                               | -  Table PITR can only restore child tables of partitioned tables. The main table cannot be restored.                                                                                                                                                                                                                                                              |
   |                                                                               | -  During database- or table-level PITR, primary/standby instances and read replicas cannot be rebooted or deleted, and their specifications cannot be modified.                                                                                                                                                                                                   |
   |                                                                               | -  In a database or table PITR, the database or table information to be restored is read from the latest full backup before the selected time point. You can select any time point within the restorable time period. Therefore, a database or table can be restored to the earliest full backup time point when its information exists.                           |
   |                                                                               | -  If there is no backup data about the specified tables at the point in time, the restoration will still be completed, but no data of the tables is restored.                                                                                                                                                                                                     |
   |                                                                               | -  To prevent data loss, new databases with unique names must be specified for database PITR.                                                                                                                                                                                                                                                                      |
   +-------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

Restoring Databases or Tables of a DB Instance
----------------------------------------------

#. Log in to the management console.
#. Click |image1| in the upper left corner and select a region and a project.
#. Click **Service List**. Under **Database**, click **Relational Database Service**. The RDS console is displayed.
#. On the **Instances** page, click the target instance name to go to the **Summary** page.
#. In the navigation pane on the left, choose **Backups & Restorations**.
#. In the upper right corner of the page, choose **Restore to Point in Time** > **Restore Databases or Tables**.
#. On the displayed page, set the restoration date, time range, time point, and restoration level.

   -  If you select database-level restoration, enter the name of the database to be restored in the search box.

      After the restoration is complete, a new database suffixed with a timestamp is generated in the DB instance. You can also rename the new database as needed.

      The database name must contain 1 to 63 characters. Only letters, digits, underscores (_), hyphens (-), and dollar signs ($) are allowed.

      Databases whose names contain periods (.) cannot be restored.

      To prevent data loss, new databases with unique names must be specified for database PITR.

   -  If you select table-level restoration, enter the names of the database and table to be restored in the search box.

      After the restoration is complete, a new table suffixed with a timestamp is generated in the DB instance. You can also rename the new table as needed.

      The table name must contain 1 to 64 characters. Only letters, digits, underscores (_), hyphens (-), and dollar signs ($) are allowed. The table name cannot be the same as that of any other table in the same database.

#. Click **Next: Confirm**.
#. On the displayed page, confirm the information and click **Submit**.
#. On the **Instances** page, check that the DB instance status is **Restoring**. During the restoration, services are not interrupted.

   -  Data is restored at an average speed of 35 MB/s.
   -  Restoring databases or tables to a specified point in time does not affect new data. The restored databases or tables are temporary databases or tables with timestamp suffixes. You can manage the data in the temporary databases or tables as required.
   -  You can view the progress and result of restoring databases or tables to a specified point in time on the **Task Center** page.

.. |image1| image:: /_static/images/en-us_image_0000001191211679.png
