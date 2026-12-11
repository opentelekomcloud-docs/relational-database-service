:original_name: rds_pg_05_0026.html

.. _rds_pg_05_0026:

Changing a Private Domain Name
==============================

You can change the private domain name of your DB instance and connect to the instance using the new domain name.

Constraints
-----------

Changing the private domain name does not affect existing database connections, but will prevent new connections from being established. Change the address your application uses to access the instance. The new private domain name is applied about 5 minutes after the change.

Procedure
---------

#. Log in to the management console.
#. Click |image1| in the upper left corner and select a region and a project.
#. Click **Service List**. Under **Database**, click **Relational Database Service**. The RDS console is displayed.
#. On the **Instances** page, click the target DB instance name to go to the **Summary** page.
#. Under **Private Domain Name**, click **Configure**.
#. In the displayed dialog box, enter a new private domain name. Click **OK**.

   .. note::

      -  Only the prefix of a private domain name can be modified.
      -  The prefix of a private domain name can contain 8 to 63 characters, and can include only letters and digits.
      -  The new private domain name must be different from the existing ones.

.. |image1| image:: /_static/images/en-us_image_0000001191211679.png
