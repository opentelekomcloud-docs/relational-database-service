:original_name: rds_01_0021.html

.. _rds_01_0021:

DB Engines and Versions
=======================

:ref:`Table 1 <rds_01_0021__table1539112616503>` lists the DB engines and versions supported by RDS.

For new applications, you are advised to use the latest major version of the DB engine, for example, MySQL 8.0. When you create a DB instance, you can select a major DB engine version only (such as MySQL 8.0). The system will automatically select an appropriate minor version (such as 8.0.17) for you. After the DB instance is created, you can view the minor version in the **DB Engine Version** column on the **Instances** page. The DB engine and version vary according to site requirements.

.. _rds_01_0021__table1539112616503:

.. table:: **Table 1** DB engines and versions

   +----------------------+-----------------+-----------------+-----------------+
   | DB Engine            | Single          | Primary/Standby | Cluster         |
   +======================+=================+=================+=================+
   | MySQL                | -  8.4          | -  8.4          | Not supported   |
   |                      | -  8.0          | -  8.0          |                 |
   |                      | -  5.7          | -  5.7          |                 |
   +----------------------+-----------------+-----------------+-----------------+
   | PostgreSQL           | -  18           | -  18           | Not supported   |
   |                      | -  17           | -  17           |                 |
   |                      | -  16           | -  16           |                 |
   |                      | -  15           | -  15           |                 |
   |                      | -  14           | -  14           |                 |
   |                      | -  13           | -  13           |                 |
   +----------------------+-----------------+-----------------+-----------------+
   | Microsoft SQL Server | -  2025 SE      | -  2025 SE      | -  2025 EE      |
   |                      | -  2022 SE      | -  2022 SE      | -  2022 EE      |
   |                      | -  2019 SE      | -  2019 SE      | -  2019 EE      |
   |                      | -  2017 SE      | -  2017 SE      | -  2017 EE      |
   +----------------------+-----------------+-----------------+-----------------+
