#### This page outlines the required and optional variables in group_vars/all.yml.

See [Sample Inventories](https://github.com/HCL-TECH-SOFTWARE/connections-automation/tree/main/environments/examples) where some of these variables are used.
## Table of contents

[LDAP Variables](https://github.com/HCL-TECH-SOFTWARE/connections-automation/tree/main/documentation/VARIABLES.md#ldap-variables)

[Database Variables](https://github.com/HCL-TECH-SOFTWARE/connections-automation/tree/main/documentation/VARIABLES.md#database-variables)

[DB2 Variables](https://github.com/HCL-TECH-SOFTWARE/connections-automation/tree/main/documentation/VARIABLES.md#db2-variables)

[Oracle Variables](https://github.com/HCL-TECH-SOFTWARE/connections-automation/tree/main/documentation/VARIABLES.md#oracle-variables)

[MSSQL Variables](https://github.com/HCL-TECH-SOFTWARE/connections-automation/tree/main/documentation/VARIABLES.md#mssql-variables)

[WebSphere Variables](https://github.com/HCL-TECH-SOFTWARE/connections-automation/tree/main/documentation/VARIABLES.md#websphere-variables)

[IHS Variables](https://github.com/HCL-TECH-SOFTWARE/connections-automation/tree/main/documentation/VARIABLES.md#ihs-variables)

[IIM Variables](https://github.com/HCL-TECH-SOFTWARE/connections-automation/tree/main/documentation/VARIABLES.md#iim-variables)

[SDI Variables](https://github.com/HCL-TECH-SOFTWARE/connections-automation/tree/main/documentation/VARIABLES.md#sdi-variables)

[Connections Variables](https://github.com/HCL-TECH-SOFTWARE/connections-automation/tree/main/documentation/VARIABLES.md#connections-variables)

[Docs Variables](https://github.com/HCL-TECH-SOFTWARE/connections-automation/tree/main/documentation/VARIABLES.md#docs-variables)

[Tiny Editors Variables](https://github.com/HCL-TECH-SOFTWARE/connections-automation/tree/main/documentation/VARIABLES.md#tinyeditors-variables)

[Component Pack Infra Variables](https://github.com/HCL-TECH-SOFTWARE/connections-automation/tree/main/documentation/VARIABLES.md#component-pack-infra-variables)

[ALB Variables](https://github.com/HCL-TECH-SOFTWARE/connections-automation/tree/main/documentation/VARIABLES.md#alb-variables)

[Component Pack Variables](https://github.com/HCL-TECH-SOFTWARE/connections-automation/tree/main/documentation/VARIABLES.md#component-pack-variables)

[NFS Variables](https://github.com/HCL-TECH-SOFTWARE/connections-automation/tree/main/documentation/VARIABLES.md#nfs-variables)

[Cleanup Variables](https://github.com/HCL-TECH-SOFTWARE/connections-automation/tree/main/documentation/VARIABLES.md#cleanup-variables)

### LDAP Variables
Name | Default | Description
---- | --------| -------------
setup_fake_ldap_users | true | true creates dummy ldap users
ldap_bind_user | cn=Directory Manager if ansible_distribution == 'SLES' else cn=Admin,dc=cnx,dc=pnp-hcl,dc=com | Ldap bind user. Defaults to cn=Admin,dc=cnx,dc=pnp-hcl,dc=com. On SLES, this value is fixed to cn=Directory Manager.
ldap_bind_pass | password | Password for simple authentication
ldap_realm | dc=cnx,dc=pnp-hcl,dc=com | This directive specifies the DN suffix of queries that will be passed to this backend database
ldap_admin_user | Admin | Ldap admin user
ldap_nr_of_users | 2500 | Ldap number of users to be created
ldap_userid | jjones | User id for the ldap users. It is postfixed with the user number. e.g. with default ldap_userid as 'jjones', user1 will be created with user id - jjones1
ldap_user_password | password | Password for the ldap users
ldap_user_admin_password | password | Ldap user admin password
ldap_user_mail_domain | connections.example.com | Ldap user email domain
ldap_setup_internal | false | true sets up internal users
ldap_repo | LDAP_PRODUCTION1 | Name of the LDAP repo in WebSphere configuration
ldap_login_properties | mail;uid | Login properties in WebSphere configuration
ldap_search_filter | (objectclass=inetOrgPerson) | Ldap search filter
ldap_map_guid | entryUUID | mapping for guid property
ldap_map_uid | uid | mapping for uid property
ldap_server_type | CUSTOM | LDAP Server type of LDAP repo in WebSphere configuration
ldap_custom_cert_sans | unique domain(*.`{{ldap_server}}`) | If provided, this variable specifies the Subject Alternative Names (SANs) for the LDAP TLS cert. The value should be a comma-separated string eg. `'*.example.com,*.sub.example.com'`.

### Database Variables
Name | Default | Description
---- | --------| -------------
db_type | DB2 | Database type to be passed to the Connections installer
db_username | LCUSER | Database user to be passed to the Connections installer
db_password | password | Database user password to be passed to the Connections installer
db_port | 50001 if ansible_distribution == 'SLES' else 50000 | The default TCP/IP service port will be set to 50001 if ansible_distribution is SUSE, else the default port will be 50000
db_hostname | *none* - required | Database hostname
db_jdbc_file | /opt/IBM/db2/V12.1/java | Database JDBC driver path

### DB2 Variables
Name | Default | Description
---- | --------| -------------
db2_download_location | *none* - required | DB2 install kit location to download
setup_db2_jdbc | false | true will install jdbc drivers to WAS nodes
db2_user | db2inst1 | DB2 Instance owner
db2_installation_folder | /opt/IBM/db2/V12.1 | DB2 installation folder path
db2_instance_homedir | /home/db2inst1 | DB2 Instance owner home directory
db2_package_name | v12.1.4_linuxx64_universal_fixpack.tar.gz | DB2 package name
db2_license_file | DB2_ESE_AUSI_Activation_12.1.zip | DB2 license file name
db2_instance | inst1 | logical Database Manager environment for DB2
db2_instance_type | ese | DB2 instance type
db2_instance_group | db2group | DB2 instance group
db2_instance_autostat | YES |  True will enable the DB2 database instance for automatically start
db2_instance_svcname | db2c_db2inst1 | DB2 instance service name
db2_instance_port | 50001 if ansible_distribution == 'SLES' else 50000 | The default TCP/IP service port will be set to 50001 if ansible_distribution is SUSE; otherwise, the default port will be 50000
db2_instance_fcm_port | 60000 | port used by the Fast Communications Manager
db2_instance_max_lnodes | 6 | Maximum node counts
db2_instance_text_search | NO | Yes configures integrated Db2 Text Search server
db2_instance_fenced_user | db2fenc1 | Fenced user to run user defined functions (UDFs) and stored procedures outside of the address space used by the Db2 database
db2_instance_fenced_group | db2group | Fenced user group
db2_instance_fenced_homedir | /home/db2fenc1 | Fenced user home directory
db2_instance_default_lang | EN | DB2 instance default language
install_latest_db2 | true | true will install IBM DB2 v12.1 false will install IBM DB2 v11.5.9
force_check_db2_version_mismatch | false | true terminates the script if already installed version (if any) on the system is different than the version that user expects

### Oracle Variables
Name | Default | Description
---- | --------| -------------
oracle_download_location | *none* - required | Oracle database download location
setup_oracle_jdbc | false | true will install jdbc drivers to WAS nodes
ora_rsp_oracle_base | /opt/oracle | Oracle database base location
ora_rsp_oracle_home | /opt/oracle/product/19.0.1/db_1 | Oracle database home location
ora_rsp_starter_db_name | LSCONN | Global Database Name
oracle_package_name | LINUX.X64_193000_db_home.zip | Installer package name
ora_rsp_install_option | INSTALL_DB_AND_CONFIG | The installation option can be - INSTALL_DB_SWONLY, INSTALL_DB_AND_CONFIG, UPGRADE_DB
ora_rsp_unix_group_name | oinstall | Provide values for the OS groups to which OSDBA privileges needs to be granted
ora_rsp_inventory_location | /opt/oracle |
ora_rsp_data_location | default( '/opt/oracle/data' ) | Database file location: directory for datafiles, control files, redo logs
ora_rsp_data_rcvry_location | default( '/opt/oracle/recovery' ) | Backup and recovery location
ora_rsp_install_edition | EE | Installation Edition of the component e.g. EE : Enterprise Edition, SE : Standard Edition, SEONE : Standard Edition One, PE : Personal Edition (WINDOWS ONLY)
ora_rsp_exec_root_script | false | true for automatic root script execution
ora_rsp_root_config_method | SUDO | Specify the configuration method to be used for automatic root script execution
ora_rsp_starter_db_type | GENERAL_PURPOSE | Starter database type - GENERAL_PURPOSE, TRANSACTION_PROCESSING, DATAWAREHOUSE
ora_rsp_starter_db_name | LSCONN | Starter database name
ora_rsp_starter_charset | AL32UTF8 | Database character set
ora_rsp_use_auto_mem_mgmt | false | true means use auto memory management
ora_rsp_auto_mem_limit | 2048 | Specify the total memory allocation for the database
ora_rsp_enable_recovery | true | true means enable recovery
ora_rsp_storage_type | FILE_SYSTEM_STORAGE | Storage type can be - FILE_SYSTEM_STORAGE, ASM_STORAGE
oracledb_exporter_version | oracledb_exporter.0.3.0rc1-ora18.5.linux-amd64 | Oracle database exporter version
oracledb_exporter_release | 0.3.0rc1 | Binary release version
oracledbexp_extraction_folder | /home/oracle | Oracle database exporter extraction folder path
oracle_bashrc_file_path | /home/oracle/.bashrc | bashrc file path
metrics_port | 9161 | Port to get metrics from the Oracle database
oracledb_port | 1521 | TCP/IP service port

### MSSQL Variables
Name | Default | Description
---- | --------| -------------
setup_mssql_jdbc | false | true will install jdbc drivers to WAS nodes
mssql_sa_password | Pa55w0rd | MSSQL user specified password
mssql_accept_eula | Y | Y confirm your acceptance of the End-User Licensing Agreement
mssql_pid | evaluation | Set the SQL Server edition or product key. Possible values include: Evaluation, Developer, Express, Web, Standard, Enterprise
mssql_jdbc_installation_folder | /opt/mssql/jdbc/lib | MSSQL installation folder path
mssql_jdbc_package_name | sqljdbc_6.0.8112.200_enu.tar.gz | MSSQL package name
mssql_jdbc_tdi_enable | true | true downloads legacy drivers for TDI JRE
mssql_create_admin_user | true | true creates extra admin user for MSSQL
upgrade_tdi_jre | false | true upgrades jre

### WebSphere Variables
Name | Default | Description
---- | --------| -------------
was_repository_url | *none* - required | WebSphere install kit download location
was_fixes_repository_url | *none* - required | WebSphere Fix Pack kit location to download
was_major_version | 8 | WebSphere major version
was_version | 8.5.5000.20130514_1044 | WebSphere Base version
was_fp_version | 8.5.5031.20260820_2001 | WebSphere Fix Pack
java_version | 8.0.6015.20200826_0935 | (only for Java upgrade during FP16/18 install)
was_username | wasadmin | WAS admin user
was_password | password | WAS admin user password
was_install_location | /opt/IBM/WebSphere/AppServer | WebSphere program folder
dmgr_hostname | *none* - required | Deployment Manager hostname, typically `{{ hostvars[groups['db_servers'][0]]['inventory_hostname'] }}`
dmgr_soap_port | 8879 | Deployment Manager soap port
accept_was_cluster_partial_start | False | When true, `was-dmgr-start-cluster` treats `websphere.cluster.partial.start` as a successful cluster start state.
was_cluster_wait_status_timeout | 5 | Number of minutes `was-dmgr-start-cluster` waits for a cluster to reach its accepted started state before timing out.
was_disable_logged_out_cookie_cache | false | When true, disables WebSphere tracking of logged-out SSO cookies per [IBM Support document 7281984](https://www.ibm.com/support/pages/global-user-session-logout-observed-after-upgrading-websphere-application-server-90528-85530-or-ph71590).


### IHS Variables
Name | Default | Description
---- | --------| -------------
ihs_repository_url | *none* - required | IHS install kit download location
ihs_fixes_repository_url | *none* - required | IHS Fix Pack kit location to download
ihs_version | 9.0.5027.20260306_2357 | IHS Fix Pack version
wct_version | 9.0.5027.20260306_2357 | WebSphere Toolbox Fix Pack version
ihs_major_version | *none* - required | Install HTTP Server major version, should be set to "9".
ihs_username | ihsadmin | IHS admin user
ihs_password | *none* - required | IHS admin user password
plg_install_location | /opt/IBM/WebSphere/Plugins | IBM WebSphere Plugin installation folder path
wct_install_location | /opt/IBM/WebSphere/Toolbox | IBM WebSphere Toolbox installation folder path

### IIM Variables
Name | Default | Description
---- | --------| -------------
iim_repository_url | *none* - required | IIM install kit download location
tmp_dir | /opt/IBM/Binaries | Folder to extract installation kits
iim_install_location | /opt/IBM/InstallationManager | IIM program folder
imshared_location | /opt/IBM/IMShared | IIM config folder
iim_bin_file | agent.installer.linux.gtk.x86_64_1.9.1003.20200730_2125.zip | IIM program zip
iim_version | 1.9.1003.20200730_2125 | IIM version
iim_keep_fetched_files | false | IIM var, true will keep downloaded files if error occurs
iim_preserve_artifacts | false | IIM var, true will keep the files that are required to run uninstall


### SDI Variables
Name | Default | Description
---- | --------| -------------
tdi_download_location | *none* - required | SDI install kit download location
tdi_package_name | SDI_7.2_XLIN86_64_ML.tar | SDI install kit file
tdi_user_install_dir | /opt/IBM/TDI/V7.20 | SDI program folder
tdi_upgrade_enable | true | Enable SDI FP install
tdi_upgrade_package_name | 7.2.0-ISS-SDI-FP0009.zip | SDI FP install kit file
tdi_upgrade_package_bin | SDI-7.2-FP0009.zip | SDI FP file to provide to installer
tdi_upgrade_package_folder_name | 7.2.0-ISS-SDI-FP0009 | Folder that stores tdi_upgrade_package_bin
tdi_cs_port | 1527 | SDI Derby server port
cnx_updates_enabled | false | true will download `{{ cnx_package }}` (i.e. Connections install kit) again to get the tdisol from there
upgrade_tdi_jre | false | Enable upgrade to SDI JRE 8 (need a separate 6.5CR1 or 7.0 tdisol kit)
tdi_sol_location | /opt/IBM/InstallBinaries/CNX/HCL_Connections_Install/tools/tdisol.tar | path to the tdisol tar to use if not the one from `{{ cnx_package }}` (eg. when upgrade_tdi_jre=true)
jre_package_version | ibm-java-x86_64-80 | JRE package version, used when upgrade_tdi_jre=true
jre_package_name | ibm-java-jre-8.0-5.30-linux-x86_64.tgz | JRE package file, used when upgrade_tdi_jre=true
db_jdbc_file | /opt/IBM/db2/V11.1/java or /opt/IBM/db2/V11.5/java | DB2 JDBC driver folder
oracle_jdbc_location | /opt/oracle | Oracle JDBC driver folder
mssql_jdbc_location | /opt/mssql/jdbc/lib/sqljdbc_4.1/enu/jre7 | Legacy MSSQL JDBC driver folder for TDI JRE 7. Current TDI JRE 8 installs use /opt/mssql/jdbc/lib/sqljdbc_13.4/enu/jars.


### Connections Variables
Name | Default | Description
---- | --------| -------------
cnx_repository_url | *none* - required | Connections install kit download location
connections_wizards_download_location | *none* - required | Connections Wizard install kit location to download
cnx_package | HCL_Connections_8.0_lin.tar | Connections install kit file
connections_wizards_package_name | HCL_Connections_8.0_wizards_lin_aix.tar | Connections Wizard kit file
setup_connections_wizards | true | true will run the Connections database wizard
cnx_force_repopulation | false | true will drop the Connections databases and recreate them in `setup-connections-wizards.yml` playbook
keep_db_extraction_folder | false | true will keep the database wizard installation kit for reuse
cnx_major_version | "8" | Connections major version to install
cnx_fixes_version | *none* - optional | If defined (eg. 8.0.0.0_CR3) will install the CR version
cnx_fixes_files | *none* - optional | If defined (eg. HC8.0_CR3.zip") and cnx_fixes_version is set, will download the CR install kit
cnx_uninstall_version |  *none* - optional | Installed package version string to provide if version error reported by the uninstaller
cnx_application_ingress | *none*  - required | Set as *dynamicHosts* in LotusConnections-config.xml
connections_admin | jjones1 | User to be passed to the Connections installer as admin user
connections_admin_password | password | password for Connections admin user
cnx_deploy_type | small | Connections deployment option (i.e. small/medium/large)
skip_nfs_mount_for_connections | false | false will setup NFS mount points for Connections data and message store
cnx_shared_area | /opt/IBM/SharedArea | Connections shared data location mount point
cnx_shared_area_nfs | /nfs/data/shared | Connections shared data NFS share
cnx_message_store | /opt/HCL/MessageStore | Connections bus SIB location mount point
cnx_message_store_nfs | /nfs/data/messageStores | Connections bus SIB NFS share
cnx_enable_invite | false | true will configure selfregistration-config.xml for Invite
cnx_enable_moderation | false | true will configure and enable Moderation
global_moderator | *none* - optional | Global moderator user
connections_extended_user | *none* - optional | User to have EMPLOYEE_EXTENDED role for external collaboration
cnx_enable_full_icec | false | true will configure full CEC
cnx_enable_lang_selector | false | true will enable and add additional languages to the language selector
enable_homepage_switcher | true | set `com.ibm.orient.isHomepageSwitcherEnabled` in LotusConnections-config.xml
enable_orientme_default_hp | true | true will set `com.ibm.orient.isOrientHomepage` in LotusConnections-config.xml
enable_action_center | enabled | set `actioncenter` in LotusConnections-config.xml
mail_outgoing_server | *none* - optional | Mail notification outgoing server.  When set, it will also set the SMTP port according to `{{ mail_smtp_port }}`
mail_smtp_port | 25 | Mail SMTP port, set when `{{ mail_outgoing_server }}` is defined
cnx_updates_enabled | false | true will upgrade Connections if a new version is available in cnx_repository_url
db_version | "7.0" | Determines the set of databases to create/drop (eg. 7.0, 6.5)
cnx_db_updates_url | *none* - required for 6.5CR1 with DB2 | database schema upgrade zip download location (6.5 CR1 only)
cnx_db_update_file | 65cr1-database-updates.zip | File name to download for database schema upgrade (6.5 CR1 only)
db_type | DB2 | Database type to be passed to the Connections installer
db_username | LCUSER | Database user to be passed to the Connections installer
db_password | password | Database user password to be passed to the Connections installer
db_port | 50001 if ansible_distribution == 'SLES' else 50000 | The default TCP/IP service port will be set to 50001 if ansible_distribution is SUSE, else the default port will be 50000
smtp_hostname | *none* - required | <for future use, you can set it to *localhost*>
ifix_apar | *none* - required when install Connections fix | APAR number of fix
ifix_file | *none* - required when install Connections fix | fix file name from `{{ cnx_repository_url }}`
cnx_ifix_installer | updateInstaller.zip | updateInstaller file to download from `{{ cnx_repository_url }}`
cnx_ifix_backup | yes | -featureCustomizationBackedUp option to be provided to the updateInstaller
restrict_reader_access | *none* - optional | true will set application roles to All Authenticated in Application's Realm when running the `connections-restrict-access.yml` playbook
restrict_reader_access__trusted_realms | *none* - optional | true will set application roles to All Authenticated in Trusted Realm when running the `connections-restrict-access.yml` playbook
files_collabora_editor_users | *none* - optional | pipe-delimited list of users mapped to the Files collabora-editor J2EE role, reapplied after every install/upgrade (see `post_install_config`)
files_collabora_editor_groups | *none* - optional | pipe-delimited list of groups mapped to the Files collabora-editor J2EE role, reapplied after every install/upgrade (see `post_install_config`)
files_reader_users | *none* - optional | pipe-delimited list of users mapped to the Files reader J2EE role, reapplied after every install/upgrade (see `post_install_config`)
files_reader_groups | *none* - optional | pipe-delimited list of groups mapped to the Files reader J2EE role, reapplied after every install/upgrade (see `post_install_config`)
sametime_host | *none* | Sametime server hostname
sametime_ltpa_files | *none* | LTPA key file to import to WebSphere
sametime_ltpa_key_password | *none* | Password of the LTPA key file
cnx_ic360_cluster | Apps | Cluster running IC360
sharepoint_client_id | *none* - optional | If defined, will configure Sharepoint widget
sharepoint_tenant_id | *none* - optional | If defined, will configure Sharepoint widget


### Docs Variables
Name | Default | Description
---- | --------| -------------
cnx_docs_download_location | *none* - required | Connections Docs kit download location
cnx_docs_package_name | HCL_Docs_v202.zip | Connections Docs install kit file
docs_install_version | 2.0.2 | Docs version to be installed
hcl_program_folder | /opt/HCL | Location to store Docs program folders
conversion_install_folder | DocsConversion | Conversion program folder name
editor_install_folder | DocsEditor | Editor program folder name
viewer_install_folder | DocsViewer | Viewer program folder name
proxy_install_folder | DocsProxy | Docs Proxy program folder name
setup_connections_docs | false | true will run the Connections Docs database setup in `setup-connections-wizards.yml` playbook
cnx_docs_force_repopulation | false | true will drop the Docs databases and recreate it in setup-connections-wizards.yml playbook
docs_username | docsuser | Docs database user
docs_password | *none* - required | Password for the user to be created for job target creation
sudo_group | *none* - required | Group for the user to be created for job target creation
nfs_docs_setup | true | true will create the NFS mount points for Connections data, Docs and Viewer data, must be true if `skip_nfs_mount_for_connections` is false (default)
conversion_cluster_name | HCLConversionCluster | Conversion cluster name
editor_cluster_name | HCLEditorCluster | Docs cluster name
viewer_cluster_name | HCLViewerCluster | Docs Viewer cluster name
docs_proxy_cluster_name | HCLDocsProxyCluster | Docs Proxy cluster name
db_concord_username | DOCSUSER | Docs database user
db_concord_password | *none* - required | Docs database user password
docs_url  | *none* - required | Docs frontend hostname, typically the same as `{{ cnx_application_ingress }}`
docs_shared_storage_type | nfs | Set to `nfs` if Docs data is a NFS share, `local` if it is a local directory
docs_data_remote_path | /nfs/docs_data| NFS share of Docs data dir, `{{ docs_shared_storage_type }}` must be nfs to use it
docs_data_local_path | /mnt/docs_data | path of local location to Docs data dir, if `{{ docs_shared_storage_type }}` is `nfs`, `{{ docs_data_remote_path }}` will mount to this directory
viewer_shared_storage_type | nfs | Set to `nfs` if Docs Viewer data is a NFS share, `local` if it is a local directory
viewer_data_remote_path | /nfs/viewer_data | NFS share of Docs Viewer data dir, `{{ viewer_shared_storage_type }}` must be nfs to use it
viewer_data_local_path | /mnt/viewer_data | path of local location to Docs Viewer data dir, if `{{ viewer_shared_storage_type }}` is `nfs`, `{{ viewer_data_remote_path }}` will mount to this directory
cnx_shared_storage_type | nfs | Set to `nfs` if Connections data is a NFS share to the Docs server, `local` if it is a local directory
cnx_data_remote_path | /nfs/data/shared | NFS share of Connections data dir, `{{ cnx_shared_storage_type }}` must be `nfs` to use it
cnx_data_local_path | /mnt/cnx_data | path of local location to Connections data dir, if `{{ cnx_shared_storage_type }}` is `nfs`, `{{ cnx_data_remote_path }}` will mount to this directory
cnx_data_path_on_cnx_server | /opt/IBM/SharedArea | local path of Connections data on the Connections server (i.e. where Docs extensions will be installed)


### Tiny Editors Variables
Name | Default | Description
---- | --------| -------------
tinyeditors_username | tinyeditorsuser | Tiny Editors user
tinyeditors_password | *none* - required | Password for the user to be created for job target creation
tinyeditors_customization_path | /opt/IBM/SharedArea/customization | Connections customization path
tinyeditors_provision_path | /opt/IBM/SharedArea/provision/webresources | Connections provision path
tinyeditors_download_location | *none* - required | Tiny Editors kit download location
tinyeditors_package_name | TinyEditorsForConnections.zip | Tiny Editors install kit file
tinysvc_link_common | 'Apps' if cnx_deploy_type is 'small' else 'Infra' if cnx_deploy_type is 'medium' else 'Common' | Determines the target cluster for deploying Tiny Editors Services. The Tiny Services need to be mapped wherever Common is located.
hcl_program_folder | /opt/HCL | Location to store Tiny Editors program folders
tinyeditors_config_file_path | /opt/ephox | Tiny Editors post install configuration folder location
tinyeditors_config_file_name | application.conf | Tiny Editors post install configuration file name
install_tinyeditors | true | true will install Tiny Editors
install_tinyeditors_selector | false | true will also install TinyEditorsSelector.ear (from the root of the Tiny Editors kit, not the services folder). Only takes effect when install_tinyeditors is true. The selector is mapped to the same cluster as the Tiny Editors Services (tinysvc_link_common).
tinyeditors_selector_roles | *none* - empty | Security role(s) of the TinyEditorsSelector application that tinyeditors_selector_users and tinyeditors_selector_user_group are mapped to. Give a YAML list or a string with names separated by commas, spaces or pipes. The role names depend on the TinyEditorsSelector.ear build, so check them in the console (Security role to user/group mapping) or from the WASX7111E error, which lists the roles the application declares. When empty, no role mapping is applied.
tinyeditors_selector_user_group | *none* - empty | Group, or several groups, mapped to the security roles in tinyeditors_selector_roles of the TinyEditorsSelector application. Give a YAML list or a string with the names separated by commas, spaces or pipes. When both this and tinyeditors_selector_users are empty, no role mapping is applied and the role is left unmapped. A single name must not contain spaces.
tinyeditors_selector_users | *none* - empty | User, or several users, mapped to the security roles in tinyeditors_selector_roles of the TinyEditorsSelector application. Give a YAML list or a string with the names separated by commas, spaces or pipes. Can be used instead of or together with tinyeditors_selector_user_group. A single name must not contain spaces, and must match the security name returned by the user registry. Example: `[ user1@example.com, user2@example.com ]` or `user1@example.com,user2@example.com`
uninstall_tinyeditors | true | true will uninstall Tiny Editors

### Component Pack Infra Variables
Name | Default | Description
---- | --------| -------------
containerd_version | 2.2.2-1 | Containerd version to be installed. Refer https://download.docker.com/linux to find available versions.
docker_version | 20.10.12 | Docker version to be installed
docker_insecure_registries | {{ docker_registry_url }} | Docker insecure-registries setting
registry_port | 5000 | The registry defaults to listening on port 5000
setup_docker_registry | true | true sets up docker registry
docker_registry_url | {{ hostvars[groups['docker_registry'][0]]['inventory_hostname'] }}:5000 | Docker Registry url
component_pack_helm_repository | https://hclcr.io/chartrepo/cnx | Helm repo url, default to HCL Harbor
registry_user | admin | Docker Registry user name
registry_password | password | Docker Registry user password
overlay2_enabled | true | true enables OverlayFS storage driver
kubernetes_version | 1.37.1 | Kubernetes version to be installed
kube_binaries_install_dir | /usr/bin | Kubernetes binary install directory
kube_binaries_download_url | https://dl.k8s.io/release | Kubernetes binary download path
ic_internal | localhost | Connections server internal frontend host (eg. IHS host)
load_balancer_dns | localhost | Specify a DNS name for the control plane.
pod_subnet | 192.168.0.0/16 | Specify range of IP addresses for the pod network. If set, the control plane will automatically allocate CIDRs for every node.
kubectl_user |  ansible_env['SUDO_USER'] | Kubectl is setup for all the users listed here
calico_version | 3.33.0 | Calico version to be installed
helm_version | 3.21.2 | Helm version to be installed
haproxy_version | 3.4.1 | HAProxy version to be installed. AlmaLinux uses source-build like other distros. For RedHat, the version available via the yum install command will be installed.
haproxy_url | *none* | Alternative HAProxy tar download location
ssl_root_ca | /C=US/ST=CA/L=Sunnyvale/O=HCL America Inc/OU=Software/CN=hcltechsw.com | SSL Root CA Certificate
nginx_version | 1.30.7 | nginx version to be installed
build_nginx | true | true will build and install NGINX with headers-more-nginx-module to allow removal of Server information from header
nginx_install_dir | /etc/nginx | NGINX install location
setup_k8s_no_cp | false | Setup NGINX without Component Pack location directives
nginx_logs_dir | /var/log/nginx | NGINX logs location
nginx_log_rotate | false | If true, enable NGINX log rotation
nginx_log_rotate_period | daily | log rotation frequency when `nginx_log_rotate` is true.
nginx_log_rotate_count | 30 | Number of rotated logs to keep when `nginx_log_rotate` is true.
nginx_pid_loc | /run/nginx.pid | Used when build_nginx=true, NGINX pid file location
nginx_exec_path | /usr/sbin/nginx | Used when build_nginx=true, NGINX executable location
nginx_user | nginx | User to run the NGINX process
nginx_custom_cert_sans | unique({{cnx_component_pack_ingress}},{{cnx_application_ingress}},{{k8s_load_balancers}}) | If provided, this variable specifies the Subject Alternative Names (SANs) for the NGINX TLS cert. The value should be a comma-separated string eg. `'lb.example.com,web.example.com,web.internal.example.com'`.
haproxy_custom_cert_sans | unique({{cnx_component_pack_ingress}},{{cnx_application_ingress}},{{k8s_load_balancers}}) | If provided, this variable specifies the Subject Alternative Names (SANs) for the HAProxy TLS cert. The value should be a comma-separated string eg. `'lb.example.com,web.example.com,web.internal.example.com'`.
setup_metrics_server | false | True will install Kubernetes Metrics Server (required for HPA CPU metrics)

### ALB Variables
Name | Default | Description
---- | --------| -------------
vpcid | *none* - required | AWS VPC ID where the Application Load Balancer and backend instances reside. This must match the VPC that contains your frontend load balancer and IHS instances.
subnetid | *none* - required | List of AWS subnet IDs in which to create the ALB. Use at least two subnets in different Availability Zones for high availability.
region | *none* - required | AWS region where the ALB and related resources are created (for example, `ap-south-1`).
hostedzone | *none* - required | Route53 public hosted zone used for the ALB DNS record (for example, `cnx-example.net`).
certificatearn | *none* - required | ACM certificate ARN bound to the ALB HTTPS listener. The certificate must cover the external Connections hostname (for example, `*.cnx-example.net`).
idle_timeout | 300 | ALB idle timeout in seconds. Controls how long the ALB keeps idle connections open.
ssl_policy | ELBSecurityPolicy-TLS13-1-2-2021-06 | SSL policy to use on the ALB HTTPS listener. This defines the allowed TLS protocol versions and cipher suites.
sg_frontend_lb | *none* - required | Security group ID of the frontend load balancer (HAProxy) instance that receives customizer, Grafana, and Collabora (Traefik) traffic from the ALB.
sg_ihs_server | *none* - required | Security group ID of the IHS/Connections server instance that receives default HTTPS traffic from the ALB.
controller_https_node_port | 32443 | Traefik HTTPS NodePort on the HAProxy node. Used as the Collabora target group port when `cp_tls_enable` is true.
controller_http_node_port | 32080 | Traefik HTTP NodePort on the HAProxy node. Used as the Collabora target group port when `cp_tls_enable` is false.

### Component Pack Variables
Name | Default | Description
---- | --------| -------------
component_pack_download_location | http://localhost:8000 | Component Pack zip download location
component_pack_package_name | hybridcloud_latest.zip | Component Pack zip file name
component_pack_extraction_folder | /opt/hcl-cnx-component-pack | location to extract the Component Pack zip
enable_pod_auto_scaling | true | Scale the number of replicas based on the number of workers
was_defer_restart | *none* | Set to true to defer interim WAS restarts
cp_replica_count | 1 | replica count to set in Helm charts for infrastructure, Orient Me and other apps
skip_pod_checks | true | True will check if pods are in Running state during setup_infrastructure
skip_connections_integration | false | True will skip profiles migration for Orient Me, Activities Plus, Outlook Desktop Plugin, ES metrics and MS Teams integration
skip_configure_cache_service | false | True will skip cache service (Valkey) configuration in WebSphere. Cache service is required for Orient Me, so only skip if you do not plan to deploy Orient Me
credentials_name | myregkey | Kubernetes secret name for Docker registry credentials
es_key_password | password | Elasticsearch Key password
es_ca_password | password | Elasticsearch CA password
cache_service_secret | password | Cache service (Valkey) secret used in bootstrap
search_secret | password | search secret used in bootstrap
solr_secret | password | Solr secret used in bootstrap
force_regenerate_certs | false | When set to true, the bootstrap installation will overwrite any existing certs/secret for all components managed by the bootstrap repository
force_regenerate_ingress | false | When set to true, bootstrap installation overwrites existing certs/secret for ingress-nginx
force_regenerate_mongo | false | When set to true, bootstrap installation overwrites existing certs/secret for mongo
force_regenerate_opensearch | false | When set to true, bootstrap installation overwrites existing certs/secret for opensearch
default_namespace | connections | Kubernetes namespace
nfsMasterAddress | hostvars[groups['nfs_servers'][0]]['ansible_default_ipv4']['address'] | NFS master IP
persistentVolumePath | pv-connections | Persistent volume location to be created
ingress_multi_domain_enabled | false | Set to true when frontend is on a different domain as the Component Pack nodes
setup_installation | true | True will prepare generated charts location, download and extract the Component Pack zip
setup_images | true | True will run setupImages.sh to push images to Docker registry
setup_credentials | true | True will create namespace and setup credentials for Docker registry
setup_connections_volumes | true | True will setup connections-volumes
setup_psp | true | True will setup Kubernetes PSP
setup_bootstrap | true | True will run bootstrap to creates secrets and certificates for various components
setup_connections_env | true | True will setup connections-env configmap
setup_infrastructure | true | True will setup infrastructure for Orient Me and other apps
setup_customizer | true | True will deploy mw-proxy and setup customizations
mongo_image_tag | *none* | If defined, will set the image.tag for the middleware-mongodb image
elasticsearch_default_version | 7 | Default ElasticSearch version
elasticsearch_default_port | 30098 | ElasticSearch port
elasticsearch_replica_count | 3 | Replica count to set in Helm charts for Elasticsearch
setup_elasticsearch | false | True will deploy ElasticSearch 5 (for Connections 6.5CR1)
setup_elasticsearch7 | false | True will deploy ElasticSearch 7 (for Connections 7)
setup_opensearch | True | True will deploy OpenSearch
setup_ingress | false | True will setup old ingress controller (for Connections 6.5CR1)
setup_community_ingress | true | True will setup community ingress controller (for Connections 7 onwards)
setup_tailored_exp | true | True will deploy Tailored Experience features for communities (for Connections 7 onwards)
setup_orientme | true | True will deploy Orient Me (make sure the corresponding setup_elasticsearch7 var is set to true)
setup_sanity | false | True will deploy sanity-watcher (for Connections 7)
setup_huddoboards | true | (replace the old setup_kudosboards var) True will deploy Activities Plus, must have a license key (defined in huddo_boards_licence) for the feature to work
setup_huddoboards_ext | false | True will install Huddo Boards extension
huddo_boards_licence | *none* | Activities Plus license key
huddoboards_registry_url | quay.io/huddo | huddoboards registry url
huddoboards_registry_username | admin | huddoboards registry user name
huddoboards_registry_password | password | huddoboards registry password
huddoboards_image_tag | 2026-09-25 | huddoboards image tag in huddoboards registry
huddoboards_chart_version | 2.5.4 | huddo-boards-cp OCI chart version from quay.io/huddo
huddoboards_credentials_name | huddoboardsregkey | Kubernetes secret name for huddoboards registry credentials
setup_elasticstack | false | True will setup ElasticStack
setup_elasticstack7 | false | True will setup ElasticStack7
setup_opensearchstack | false | True will setup OpenSearch Stack
setup_outlook_addin | true | True will deploy Outlook Desktop Plugin
enable_es_metrics | true | True will configure ElasticSearch
enable_gk_flags | true | True will configure Tailored Experience features for communities (for Connections 7 onwards)
setup_teams | true | True will deploy Microsoft Teams integration (for Connections 7 onwards)
setup_ms_teams_extensions | true | True will deploy Microsoft Teams extensions (for Connections 7 onwards)
integrations_msoutlook_tenant_id | changeme | Tenant ID to configure Microsoft Outlook integration
integrations_msoutlook_client_id | changeme | Client ID to configure Microsoft Outlook integration
integrations_msteams_tenant_id | changeme | Tenant ID to configure Microsoft Teams integration
integrations_msteams_client_id | changeme | Client ID to configure Microsoft Teams integration
integrations_msteams_client_secret | changeme | Client secret (value) for the Microsoft Teams Azure app registration — not a Kubernetes secret name
integrations_msteams_auth_schema | 3 | Microsoft Teams SSO authentication schema (0-4; 3 = WebSphere OIDC TAI, the standard on-prem value)
integrations_msteams_auth_sso_url | changeme.tokenexchangeurl | Microsoft Teams SSO token-exchange URL. For schema 3, set to https://<frontend_fqdn>/profiles/oidc/session (required, or the Teams tab does not finish loading)
integrations_msteams_auth_sso_reloginTimerMins | 110 | Background token-refresh interval in minutes for the Teams tab (0 disables background refresh)
integrations_msteams_login_host | login.microsoftonline.com | Microsoft login host used to build the WebSphere OIDC issuer and JWK endpoint
integrations_msteams_login_version | v2.0 | Microsoft login endpoint version used in the OIDC issuer URL
integrations_msteams_jwk_endpoint | discovery/v2.0/keys | Path appended to the login host for the OIDC JWK (signing keys) endpoint
azure_interceptor_identifier | inventory_hostname_short | provider_1.identifier for the WebSphere OIDC Relying Party TAI
azure_interceptor_user_identifier | email | provider_1.userIdentifier claim used to map the Teams user to a Connections user
azure_interceptor_sign_alias | Azure | Truststore alias for the Microsoft signer certificate (match the Teams integration if Azure OIDC is also configured)
opensearch_replicaset | 3 | Replica count to set in Helm charts for Opensearch
opensearch_cluster_name | opensearch-cluster | Opensearch cluster name
opensearch_default_port | 30099 | Opensearch port
opensearch_ca_password | password | Opensearch CA password
opensearch_key_password | password | Opensearch Key password
opensearch_watermark_flood_stage | none | Controls the flood stage watermark for opensearch
opensearch_watermark_high | *none* | Controls the high watermark for disk usage for opensearch. Make sure that the opensearch_watermark_flood_stage is more than or equal to opensearch_watermark_high
opensearch_watermark_low | *none* | Controls the low watermark for disk usage for opensearch. Make sure that the opensearch_watermark_high is more than or equal to opensearch_watermark_low
opensearch_auto_expand_replicas | *none* | Whether the OpenSearch cluster should automatically add replica shards based on the number of data nodes. Specify a lower bound and upper limit (for example, 0–9) or all for the upper limit. For example, if you have 5 data nodes and set index.auto_expand_replicas to 0–3, then the cluster does not automatically add another replica shard. However, if you set this value to 0-all and add 2 more nodes for a total of 7, the cluster will expand to now have 6 replica shards
configure_worker_sysctl | true | false will skip setting `vm.max_map_count` and `fs.file-max` for OpenSearch. Use when the Kubernetes workers cannot be reached over SSH or kernel settings are managed eg. OpenShift, EKS.
elasticsearch_auto_expand_replicas | *none* | Whether the ElasticSearch cluster should automatically add replica shards based on the number of data nodes. Specify a lower bound and upper limit (for example, 0–9) or all for the upper limit. For example, if you have 5 data nodes and set index.auto_expand_replicas to 0–3, then the cluster does not automatically add another replica shard. However, if you set this value to 0-all and add 2 more nodes for a total of 7, the cluster will expand to now have 6 replica shards
mongoTerminationGracePeriodSeconds | 90 | The amount of time (in seconds) Kubernetes will wait for mongo7 pod to gracefully shut down before forcibly terminating it.
bootstrap_custom_cert_sans | unique domain(\*.`{{frontend_fqdn}}`,\*.`{{load_balancer_dns}}`) | If provided, this variable specifies the Subject Alternative Names (SANs) to be passed to the Component Pack bootstrap for TLS certificates generation. The value should be a comma-separated string eg. `'*.example.com,*.sub.example.com'`.
ingress_controller | traefik | Ingress controller type. Options: `traefik`, `ingress-nginx`. Use `ingress-nginx` only if you need to use the EOL Ingress NGINX controller.
create_cp_tls_secret | false | Determines whether Ansible should manage the Kubernetes CP TLS secret. If set to true, Ansible will delete the existing secret specified in `cp_tls_secret_name` (if provided) and create a new TLS secret using the generated certificate and key. This variable is also used by Traefik for compatibility.
cp_tls_secret_name | cnx-tls-secret | Name of the Kubernetes TLS secret to be used as the default certificate for the Ingress controller. If `create_cp_tls_secret: true`, Ansible will create this secret using the generated TLS certificate and key.
cnx_tls_custom_cert_sans | unique domain(\*.`{{frontend_fqdn}}`,\*.`{{load_balancer_dns}}`) | Used when `create_cp_tls_secret: true`. If provided, this variable specifies the Subject Alternative Names (SANs) for the cnx-tls-secret certificate. The value should be a comma-separated string eg. `'*.example.com,*.sub.example.com'`. This variable is also reused by Traefik for compatibility.
cp_tls_enable | false | True will import the Kubernetes cnx-tls-secret secret to IHS and update IHS configuration to use TLS port for the Component Pack.
controller_http_node_port | 32080 | HTTP NodePort for ingress traffic. Used by both ingress-nginx and Traefik.
controller_https_node_port | 32443 | HTTPS NodePort for ingress traffic. Used by both ingress-nginx and Traefik.
ingress_traefik_chart_version | 42.3.1 | Traefik Helm chart version
ingress_traefik_default_class_enabled | true | Set to true to make Traefik the default ingress controller without a specified class.
ingress_traefik_nginx_enabled | true | true will enable the Kubernetes Ingress NGINX provider.
ingress_traefik_dashboard_enabled | false | Enable Traefik web dashboard. Access at `https://{{ cnx_component_pack_ingress }}:{{ controller_https_node_port }}/dashboard/`.
ingress_traefik_dashboard_username | traefik-admin | Username for Traefik dashboard basic authentication. Used when `ingress_traefik_dashboard_enabled: true`.
ingress_traefik_dashboard_password | password | Password for Traefik dashboard basic authentication. Used when `ingress_traefik_dashboard_enabled: true`.
ingress_traefik_prometheus_enabled | false | Enable Prometheus metrics endpoint for Traefik (port 9100).
ingress_traefik_log_level | INFO | Traefik logging level. Options: `DEBUG`, `INFO`, `WARN`, `ERROR`, `FATAL`, `PANIC`.
ingress_traefik_access_logs_enabled | false | Enable HTTP access logging for Traefik.

### NFS Variables
Name | Default | Description
---- | --------| -------------
preserve_nfs_data | true | true will preserve NFS data when running the cleanup playbooks


### Cleanup Variables
Name | Default | Description
---- | --------| -------------
preserve_nfs_data | true | true will preserve NFS data
force_destroy_kubernetes | false | True will remove Kubernetes and Helm when running the corresponding cleanup playbook
force_destroy_containerd_images | false | True will remove the images in containerd (if any) when running the corresponding cleanup playbook
force_destroy_ihs | false | True will remove IHS when running the cleanup playbook
force_destroy_websphere | false | True will remove WebSphere (including Connections) when running the corresponding cleanup playbook
force_destroy_docs | false | True will delete Docs NFS data when running the corresponding cleanup playbook
force_destroy_db2 | false | True will kill all DB2 process and delete DB2 folder when running the corresponding cleanup playbook
force_destroy_oracle | false | True will kill all Oracle process and delete Oracle folder when running the corresponding cleanup playbook
force_destroy_tdi | false | True will delete TDI tdisol folder and /var/.com.zerog.registry.xml when running the corresponding cleanup playbook
persistentVolumePath | pv-connections | Persistent volume location to be created
helm_install_dir | /opt/helm | Helm install directory
ansible_cache | /tmp/k8s_ansible | Ansible cache location
kube_dir | /root/.kube | Kubernetes directory path
docker_registry_dir | /etc/docker/registry | Docker registry directory path
kubernetes_etc_dir | /etc/kubernetes | Kubernetes directory path
etcd_dir | /var/lib/etcd | etcd directory
db2_instance_fenced_homedir | /home/db2fenc1 | Fenced user home directory
db2_instance_homedir | /home/db2inst1 | DB2 Instance owner home directory
db_installation_folder_dir | /opt/IBM/db2 | DB2 installation directory
ihs_install_location | /opt/IBM/HTTPServer | IHS installation directory
iim_install_location | /opt/IBM/InstallationManager | IIM program folder
var_ibm_base_location | /var/ibm | var IBM base location
websphere_base_location | /opt/IBM/WebSphere | Websphere base location
imshared_location | /opt/IBM/IMShared | IIM config folder
ora_rsp_oracle_base | /opt/oracle | Oracle database base location
oraclfmap_oracle_base | /opt/ORCLfmap | Oracle database ORCLfmap location
oracltab_oracle_base | /etc/oratab | Oracle database oracltab base location
orainst_oracle_base | /etc/oraInst.loc | Oracle database orainst base location
oracle_temp | /tmp/.oracle | Oracle temp folder path
nfs_master_source | /pv-connections | Persistent volume location to be deleted
cnx_message_store | /opt/HCL/MessageStore | Connections bus SIB location mount point
cnx_message_store_nfs | /nfs/data/messageStores | Connections bus SIB NFS share
cnx_shared_area | /opt/IBM/SharedArea | Connections shared data location mount point
cnx_shared_area_nfs | /nfs/data/shared | Connections shared data NFS share
customizer_js_files_mount | /mnt/customizations | Customization files mount point folder in Component Pack
viewer_data_local_path | /mnt/viewer_data | path of local location to Docs Viewer data dir, if {{ viewer_shared_storage_type }} is nfs, {{ viewer_data_remote_path }} will mount to this directory
viewer_data_remote_path | /nfs/viewer_data | NFS share of Docs Viewer data dir, {{ viewer_shared_storage_type }} must be nfs to use it
docs_data_remote_path | /nfs/docs_data | NFS share of Docs data dir, {{ docs_shared_storage_type }} must be nfs to use it
docs_data_local_path | /mnt/docs_data | path of local location to Docs data dir, if {{ docs_shared_storage_type }} is nfs, {{ docs_data_remote_path }} will mount to this directory
cnx_data_remote_path | /nfs/data/shared | NFS share of Connections data dir, {{ cnx_shared_storage_type }} must be nfs to use it
cnx_data_local_path | /mnt/cnx_data | path of local location to Connections data dir, if {{ cnx_shared_storage_type }} is nfs, {{ cnx_data_remote_path }} will mount to this directory
nfs_master_files_mount | /mnt/pv-connections | Persistent volume mount point folder in Component Pack
cnx_install_base_dir | /opt/HCL/ | Base directory of connections installation
plg_install_location | /opt/IBM/WebSphere/Plugins | IBM WebSphere Plugin installation folder path
wct_install_location | /opt/IBM/WebSphere/Toolbox | IBM WebSphere Toolbox installation folder path
tdi_sol_dest | /opt/IBM/TDI/tdisol | TDI tdisol directory
tdi_user_install_dir | /opt/IBM/TDI/V7.20 | TDI user install directory
