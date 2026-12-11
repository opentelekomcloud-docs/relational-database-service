:original_name: rds_reset_password.html

.. _rds_reset_password:

Resetting the Administrator Password
====================================

**Scenarios**
-------------

You can reset the administrator password of a primary instance.

You can also reset the password of your database account when using RDS.

Precautions
-----------

-  If the password you provide is regarded as a weak password by the system, you will be prompted to enter a stronger password.
-  If you have changed the administrator password of the primary DB instance, the administrator passwords of the standby DB instance and read replicas (if any) will also be changed accordingly.
-  The time required for the new password to take effect depends on the amount of service data currently being processed by the primary DB instance.
-  To protect against brute force hacking attempts and ensure system security, change your password periodically.
-  The new password takes effect only for subsequent connections and does not affect existing client sessions. If you have logged in to your instance as the **root** user, resetting the password will prevent new connections from being established. Exercise caution when performing this operation.

Method 1
--------

#. Log in to the management console.

#. Click |image1| in the upper left corner and select a region and a project.

#. Click **Service List**. Under **Database**, click **Relational Database Service**. The RDS console is displayed.

#. On the **Instances** page, locate the target DB instance and choose **More** > **Reset Password** in the **Operation** column.

#. Enter and confirm a new password.

   .. important::

      Keep this password secure. The system cannot retrieve it.

   -  If the instance uses a system parameter template, the password must consist of 8 to 32 characters and contain at least **four** of the following character types: uppercase letters, lowercase letters, digits, and special characters (``~!@#$%^*-_=+?,()&.|``).

   -  If the instance uses a custom parameter template, the allowed character types depend on the parameter **validate_password.policy** (versions 8.0 and 8.4) or **validate_password_policy** (versions 5.7).

      -  If the parameter is set to **LOW**, the password must consist of 8 to 32 characters and contain at least **three** of the following character types: uppercase letters, lowercase letters, digits, and special characters (``~!@#$%^*-_=+?,()&.|``).
      -  If the parameter is set to **MEDIUM**, the password must consist of 8 to 32 characters and contain at least **four** of the following character types: uppercase letters, lowercase letters, digits, and special characters (``~!@#$%^*-_=+?,()&.|``).

   Enter a strong password and periodically change it for security reasons.

   -  To submit the new password, click **OK**.
   -  To cancel the reset operation, click **Cancel**.

Method 2
--------

#. Log in to the management console.

#. Click |image2| in the upper left corner and select a region and a project.

#. Click **Service List**. Under **Database**, click **Relational Database Service**. The RDS console is displayed.

#. On the **Instances** page, click the target DB instance.

#. On the **Summary** page, find **Administrator** and click **Reset Password** under it.

#. Enter and confirm a new password.

   .. important::

      Keep this password secure. The system cannot retrieve it.

   -  If the instance uses a system parameter template, the password must consist of 8 to 32 characters and contain at least **four** of the following character types: uppercase letters, lowercase letters, digits, and special characters (``~!@#$%^*-_=+?,()&.|``).
   -  If the instance uses a custom parameter template, the allowed character types depend on the parameter **validate_password.policy** (versions 8.0 and 8.4) or **validate_password_policy** (versions 5.7).

      -  If the parameter is set to **LOW**, the password must consist of 8 to 32 characters and contain at least **three** of the following character types: uppercase letters, lowercase letters, digits, and special characters (``~!@#$%^*-_=+?,()&.|``).
      -  If the parameter is set to **MEDIUM**, the password must consist of 8 to 32 characters and contain at least **four** of the following character types: uppercase letters, lowercase letters, digits, and special characters (``~!@#$%^*-_=+?,()&.|``).

   Enter a strong password and periodically change it for security reasons.

   -  To submit the new password, click **OK**.
   -  To cancel the reset operation, click **Cancel**.

.. |image1| image:: /_static/images/en-us_image_0000001191211679.png
.. |image2| image:: /_static/images/en-us_image_0000001191211679.png
