# **MySQL**
**Self-managed MySQL Parameters setting:**
1. To enable binary logging;
2. Set below parameters (for CDC):

![image](https://user-images.githubusercontent.com/67673692/87418003-596a3680-c614-11ea-857d-467d841e7b6c.png)


3. If the database engine is NDB, then to set parameters (for CDC):
 
![image](https://user-images.githubusercontent.com/67673692/87418078-7a328c00-c614-11ea-9cf6-c07a985e5812.png)


**Amazon-managed MySQL:**
1. Enable automatic backups;
2. Enable binary logging if you plan to use change data capture (CDC);
3. Ensure that the binary logs are available to AWS DMS;
4. Set the binlog_format parameter to "ROW";
5. Set the binlog_checksum parameter to "NONE";
6. Amazon RDS MySQL or Amazon RDS MariaDB read replica as a source, enable backups on the read replica.

More details: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Source.MySQL.html

# **PostgreSQL**
**Self-managed PostgreSQL:**
1. Grant superuser permissions for the user account specified for the PostgreSQL source database (for CDC); For full-load only tasks, SELECT permissions are needed on tables;

2. Add the IP address of the AWS DMS replication server to the pg_hba.conf configuration file and enable replication and socket connections.
E.g.:
 
![image](https://user-images.githubusercontent.com/67673692/87418142-946c6a00-c614-11ea-8c1c-1f2348cc960e.png)


3. Set below parameters:
•	Set wal_level = logical
•	Set max_replication_slots to a value greater than 1 ( >= The number of tasks that you want to run).
•	Set max_wal_senders to a value greater than 1.
•	Set wal_sender_timeout =0
Don't end idle transactions when you use AWS DMS.


**RDS for PostgreSQL DB:**
1. Use the AWS master user account for the PostgreSQL DB instance as the user account for the PostgreSQL source endpoint.
2. Set the rds.logical_replication parameter in your DB parameter group to 1.
3. Set the wal_sender_timeout parameter to 0, as a best practice.
4. Enable native CDC start points with PostgreSQL as a source by setting the slotName extra connection attribute to the name of an existing logical replication slot when you create the endpoint.

More details: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Source.PostgreSQL.html






# **Oracle**
**Self-managed Oracle database:**
1. Grant the privileges following to the Oracle user specified in the Oracle endpoint connection settings:
 

2. Grant the additional privilege: See https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Source.Oracle.html


3 Account privileges required

3.1 To access the redo logs using the Oracle LogMiner, grant the privileges following to the Oracle user specified in the Oracle endpoint connection settings:

•	CREATE SESSION

•	EXECUTE on DBMS_LOGMNR

•	SELECT on V_$LOGMNR_LOGS

•	SELECT on V_$LOGMNR_CONTENTS

•	GRANT LOGMINING – Required only if the Oracle version is 12c or later.



3.2 To access the redo logs using the AWS DMS Binary Reader, grant the privileges following to the Oracle user specified in the Oracle endpoint connection settings:

•	CREATE SESSION

•	SELECT on v_$transportable_platform – Grant this privilege if the redo logs are stored in Oracle Automatic Storage Management (ASM) and AWS DMS accesses them from ASM.

•	CREATE ANY DIRECTORY – Grant this privilege to allow AWS DMS to use Oracle BFILE read file access in certain cases. This access is required when the replication instance doesn't have file-level access to the redo logs and the redo logs are on non-ASM storage.

•	EXECUTE on DBMS_FILE_TRANSFER package – Grant this privilege to copy the redo log files to a temporary folder using the CopyToTempFolder method.

•	EXECUTE on DBMS_FILE_GROUP



3.3 To access the redo logs in Automatic Storage Management (ASM) using Binary Reader, grant the privileges following to the Oracle user specified in the Oracle endpoint connection settings:

•	SELECT ON v_$transportable_platform

•	SYSASM – To access the ASM account with Oracle 11g Release 2 (version 11.2.0.2) and later, grant the Oracle endpoint user the SYSASM privilege. For older supported Oracle versions, it's typically sufficient to grant the Oracle endpoint user the SYSDBA privilege.


4. Configuring a self-managed Oracle source for replication with AWS DMS

•	Provide Oracle account access for the AWS DMS user;
•	Set logs to the ARCHIVELOG mode;
•	Set up and verify supplemental logging;


**Amazon-managed Oracle database:**
1. To grant privileges on Oracle databases on Amazon RDS, use the stored procedure rdsadmin.rdsadmin_util.grant_sys_object.

Grant the following privileges to the AWS DMS user account that is used to access the source Oracle endpoint:

* GRANT SELECT ANY TABLE to dms_user;
* GRANT SELECT on ALL_VIEWS to dms_user;
* GRANT SELECT ANY TRANSACTION to dms_user;
* GRANT SELECT on DBA_TABLESPACES to dms_user;
* GRANT SELECT on ALL_TAB_PARTITIONS to dms_user;
* GRANT SELECT on ALL_INDEXES to dms_user;
* GRANT SELECT on ALL_OBJECTS to dms_user;
* GRANT SELECT on ALL_TABLES to dms_user;
* GRANT SELECT on ALL_USERS to dms_user;
* GRANT SELECT on ALL_CATALOG to dms_user;
* GRANT SELECT on ALL_CONSTRAINTS to dms_user;
* GRANT SELECT on ALL_CONS_COLUMNS to dms_user;
* GRANT SELECT on ALL_TAB_COLS to dms_user;
* GRANT SELECT on ALL_IND_COLUMNS to dms_user;
* GRANT SELECT on ALL_LOG_GROUPS to dms_user;
* GRANT LOGMINING TO dms_user;
* GRANT READ ON DIRECTORY ONLINELOG_DIR TO dms_user; (for Binary Reader)
* GRANT READ ON DIRECTORY ARCHIVELOG_DIR TO dms_user; (for Binary Reader)

In addition, run the following:

exec rdsadmin.rdsadmin_util.grant_sys_object('V_$ARCHIVED_LOG','dms_user','SELECT');

exec rdsadmin.rdsadmin_util.grant_sys_object('V_$LOG','dms_user','SELECT');

exec rdsadmin.rdsadmin_util.grant_sys_object('V_$LOGFILE','dms_user','SELECT');

exec rdsadmin.rdsadmin_util.grant_sys_object('V_$DATABASE','dms_user','SELECT');

exec rdsadmin.rdsadmin_util.grant_sys_object('V_$THREAD','dms_user','SELECT');

exec rdsadmin.rdsadmin_util.grant_sys_object('V_$PARAMETER','dms_user','SELECT');

exec rdsadmin.rdsadmin_util.grant_sys_object('V_$NLS_PARAMETERS','dms_user','SELECT');

exec rdsadmin.rdsadmin_util.grant_sys_object('V_$TIMEZONE_NAMES','dms_user','SELECT');

exec rdsadmin.rdsadmin_util.grant_sys_object('V_$TRANSACTION','dms_user','SELECT');

exec rdsadmin.rdsadmin_util.grant_sys_object('DBA_REGISTRY','dms_user','SELECT');

exec rdsadmin.rdsadmin_util.grant_sys_object('OBJ$','dms_user','SELECT');

exec rdsadmin.rdsadmin_util.grant_sys_object('ALL_ENCRYPTED_COLUMNS','dms_user','SELECT');

exec rdsadmin.rdsadmin_util.grant_sys_object('V_$LOGMNR_LOGS','dms_user','SELECT');

exec rdsadmin.rdsadmin_util.grant_sys_object('V_$LOGMNR_CONTENTS','dms_user','SELECT');

exec rdsadmin.rdsadmin_util.grant_sys_object('DBMS_LOGMNR','dms_user','EXECUTE');

exec rdsadmin.rdsadmin_util.grant_sys_object('REGISTRY$SQLPATCH', dms_user, 'SELECT'); (as of AWS DMS versions 3.3.1 and later)

exec rdsadmin.rdsadmin_util.grant_sys_object('V_$STANDBY_LOG', dms_user, 'SELECT'); (for RDS Active Dataguard Standby (ADG))

exec rdsadmin.rdsadmin_util.grant_sys_object('ENC$','dms_user','SELECT'); (for transparent data encryption (TDE))




2. Configuring an amazon-managed Oracle source for AWS DMS:

•	Set up supplemental logging.

•	Enable automatic backups.

•	Set up archiving. Archiving the redo logs for your Amazon RDS for Oracle DB instance allows AWS DMS to retrieve the log information using Oracle LogMiner or Binary Reader.


3. Configuring change data capture (CDC) for an Amazon RDS for Oracle source for AWS DMS
•	To use Oracle LogMiner, the minimum required user account privileges are sufficient.

•	To use AWS DMS Binary Reader, specify additional settings and extra connection attributes for the Oracle source endpoint, depending on your AWS DMS version.


# **SQL Server**
**Self-managed SQL Server (Microsoft):**

The following requirements apply specifically when using ongoing replication with a SQL Server database as a source for AWS DMS:

•	SQL Server must be configured for full backups, and you must perform a backup before beginning to replicate data.

•	The recovery model must be set to Bulk logged or Full.

•	SQL Server backup to multiple disks isn't supported. If the backup is defined to write the database backup to multiple files over different disks, AWS DMS can't read the data and the AWS DMS task fails.

•	For self-managed SQL Server sources, be aware that SQL Server Replication Publisher definitions for the source database used in a DMS CDC task aren't removed when you remove a task. A SQL Server system administrator must delete these definitions from SQL Server for self-managed sources.

•	During CDC, AWS DMS needs to look up SQL Server transaction log backups to read changes. AWS DMS doesn't support using SQL Server transaction log backups that were created using third-party backup software.

•	For self-managed SQL Server sources, be aware that SQL Server doesn't capture changes on newly created tables until they've been published. When tables are added to a SQL Server source, AWS DMS manages creating the publication. However, this process might take several minutes. Operations made to newly created tables during this delay aren't captured or replicated to the target.

•	AWS DMS change data capture requires full logging to be turned on in SQL Server. To turn on full logging in SQL Server, either enable MS-REPLICATION or CHANGE DATA CAPTURE (CDC).

•	You can't reuse the SQL Server tlog until the changes have been processed.

•	CDC operations aren't supported on memory-optimized tables. This limitation applies to SQL Server 2014 (when the feature was first introduced) and later.


There are several ways you can use a SQL Server database for ongoing replication (CDC):

1. Set up ongoing replication using the sysadmin role. (This applies only to self-managed SQL Server sources.)
2. Set up ongoing replication to not use the sysadmin role. (This applies only to self-managed SQL Server sources.)
3. Set up ongoing replication for an Amazon RDS for SQL Server DB instance.
Details: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Source.SQLServer.html#CHAP_Source.SQLServer.CDC


**Amazon-managed SQL Server:**
Amazon RDS doesn't grant sysadmin privileges for setting replication artifacts that AWS DMS uses for on-going changes in a source SQL Server instance. You must enable MS-CDC on the Amazon RDS instance using master user privileges in the following procedure.

**To enable MS-CDC on an RDS for SQL Server DB instance:**

1. Run the following query at the database level:

exec msdb.dbo.rds_cdc_enable_db 'DB_name'


2.1 For each table with a primary key, run the following query to enable MS-CDC:
                        
exec sys.sp_cdc_enable_table
@source_schema = N'schema_name',
@source_name = N'table_name',
@role_name = NULL,
@supports_net_changes = 1
GO


2.2 For each table with unique keys but no primary key, run the following query to enable MS-CDC:

exec sys.sp_cdc_enable_table
@source_schema = N'schema_name',
@source_name = N'table_name',
@index_name = N'unique_index_name'
@role_name = NULL,
@supports_net_changes = 1
GO


2.3  For each table with no primary key nor unique keys, run the following query to enable MS-CDC:

exec sys.sp_cdc_enable_table
@source_schema = N'schema_name',
@source_name = N'table_name',
@role_name = NULL
GO


3. Set the retention period for changes to be available on the source using the following commands:

use dbname
EXEC sys.sp_cdc_change_job @job_type = 'capture' ,@pollinginterval = 3599
exec sp_cdc_start_job 'capture'


**Maintaining the retention period during an AWS DMS replication task**

1. Stop the job truncating the transaction logs (TLogs) using this command:

exec sp_cdc_stop_job 'capture'

2. Navigate to your task on the AWS DMS Console and resume the task.

3. Open the Monitoring Tab from the AWS DMS Console and check the CDCLatencySource metric.

4. Once the CDCLatencySource metric equals 0 (zero) and stays there, re-start the job truncating the TLogs using the following command:

exec sp_cdc_start_job 'capture'

More details: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Source.SQLServer.html

# **Azure SQL databasde**

With AWS DMS, you can use Microsoft Azure SQL Database as a source in much the same way as you do SQL Server. AWS DMS supports, as a source, the same list of database versions that are supported for SQL Server running on-premises or on an Amazon EC2 instance.


