# Просто заметки
## com.sap.esb.monitoring.connection.test.command.CcConnectionTestCommand
Connect to a Cloud Connector and check availabilty.

## com.sap.esb.monitoring.connection.test.command.HttpsConnectionTestCommand
Connect to a HTTP(S) server and try out the SSL handshake if neccessary.

## com.sap.esb.monitoring.connection.test.command.ImapConnectionTestCommand
Try to connect to an IMAP server.

## com.sap.esb.monitoring.connection.test.command.PopConnectionTestCommand
Try to connect to a POP3 server.

## com.sap.esb.monitoring.connection.test.command.SftpConnectionTestCommand
Connect to a SFTP server and try out the SSH handshake.

## com.sap.esb.monitoring.connection.test.command.SmtpConnectionTestCommand
Try to connect to a SMTP server.

## com.sap.esb.monitoring.datastore.access.command.DataStoreAccessCommandBase


## com.sap.esb.monitoring.datastore.access.command.DataStoreOverviewCommand
Reads data store overview information.

## com.sap.esb.monitoring.datastore.access.command.DeleteDataStoreCommand
Deletes all entries in the data store.

## com.sap.esb.monitoring.datastore.access.command.DeleteDataStoreEntryCommand
Deletes entries in the data store.

## com.sap.esb.monitoring.datastore.access.command.GetDataStorePayloadCommand
gets an entry from the data store.

## com.sap.esb.monitoring.datastore.access.command.GetDataStoreVariableCommand
gets a variable from the data store.

## com.sap.esb.monitoring.datastore.access.command.ListDataStoreAggregateCommand
Downloads a set of data store information.

## com.sap.esb.monitoring.datastore.access.command.ListDataStoreEntriesCommand
Get a List of datastore entries with different filter criteria.

## com.sap.esb.monitoring.datastore.access.command.MoveDataStoreEntryCommand
Moves entries in the data store.

## com.sap.esb.monitoring.message.storage.access.command.GetMessageURIsCommand
Lists all message URIs of stored messages.

## com.sap.esb.monitoring.message.storage.access.command.GetMessagesCommand
Downloads a set of stored messages.

## com.sap.esb.monitoring.message.storage.access.command.GetTraceMessageURIsCommand
Lists all the message URIs of the stored trace messages for the specified mpl_id and step_id

## com.sap.esb.monitoring.message.storage.access.command.MessageStorageCleanupAuditMessagesCommand
Cleanup Message Store Auditing Data

## com.sap.it.cm.x509.commands.AddKeystoreEntriesCommand
Adds entries owned by the SaaS Admin to the tenant keystore

## com.sap.it.cm.x509.commands.BackupKeystoreEntriesCommand
Backups the keystore entries of the SaaS Administrator

## com.sap.it.cm.x509.commands.CopyCommand
Copies an entry from the KeyHistory keystore to the KeyRenewal keystore

## com.sap.it.cm.x509.commands.DeleteKeystoreEntriesCommand
Deletes keystore entries of the SaaS Administrator

## com.sap.it.cm.x509.commands.ExportCertificateChainCommand
Exports the certificate chain of a key-pair entry in PKCS7 format

## com.sap.it.cm.x509.commands.ExportCertificateCommand
Exports a certificate chain of a keystore entry in DER-PEM format

## com.sap.it.cm.x509.commands.ExportSSHKeyCommand
Exports the certificates public key as ssh key.

## com.sap.it.cm.x509.commands.GenerateCertificateSigningRequestCommand
Generates a certificate signing request for a key-pair entry

## com.sap.it.cm.x509.commands.GenerateKeyPairCommand
Generates a kea-pair in the SAP namespace of the keystore

## com.sap.it.cm.x509.commands.GetChainCertificatesCommand
Returns the certificate chain of a key-pair keystore entry

## com.sap.it.cm.x509.commands.GetKeystoreCommand
Returns the public content of the tenant or backup keystore as JCEKS keystore

## com.sap.it.cm.x509.commands.GetKeystoreEntriesCommand
Retrieves the entries of the tenant keystore

## com.sap.it.cm.x509.commands.RenameAliasCommand
Renames an alias of a keystore entry

## com.sap.it.cm.x509.commands.ResourceCommand


## com.sap.it.cm.x509.commands.RetrieveBackupCommand
Retrieves the backup of the SaaS Administrator keystore

## com.sap.it.commons.command.channel.LogoutCommand


## com.sap.it.commons.command.channel.PingCommand


## com.sap.it.commons.command.introspection.RegisteredCommands


## com.sap.it.gb.commands.GBCommand
Generate and build one or more Integration projects followed by deployment of their generated OSGi bundles

## com.sap.it.nm.commands.cluster.DecommissionTenantCommand
Command to decommission the tenant

## com.sap.it.nm.commands.cluster.GetClusterInfoCommand
Command to get Cluster info such as cluster name and Cluster State

## com.sap.it.nm.commands.cluster.GetMessagingResourceUsageCommand
Command to get the messaging host resource usage of a tenant.

## com.sap.it.nm.commands.cluster.HotRestartCommand
Command to Hot Restart (JVM) for Super Cluster or Tenant Cluster or Single Node

## com.sap.it.nm.commands.cluster.RemoveTenantClusterCommand
Command to remove tenant cluster

## com.sap.it.nm.commands.cluster.RollingRestartCommand
Command to restart a node or a cmn cluster/tenant cluster

## com.sap.it.nm.commands.cluster.SeverTenantClusterCommand
Command to sever the tenant

## com.sap.it.nm.commands.cluster.SoftwareUpdateCommand
Command to update the tenant cluster(s)

## com.sap.it.nm.commands.cluster.StartTenantClusterCommand
Activates the tenant configuration and triggers the start of a tenant cluster

## com.sap.it.nm.commands.cluster.StopTenantClusterCommand
Command to remove tenant cluster

## com.sap.it.nm.commands.component.ComponentRestartCommand
Command to restart a component

## com.sap.it.nm.commands.config.ListNumberRangeConfigurationCommand
Command to list the number range configurations

## com.sap.it.nm.commands.config.ReadTenantConfigCommand
Command to read a tenant configuration

## com.sap.it.nm.commands.config.SaveTenantConfigCommand
Command to save and optionally activate a tenant cluster configuration

## com.sap.it.nm.commands.db.GetDatabaseSizeCommand
Get Database size information

## com.sap.it.nm.commands.db.GetTableSizesCommand
Get table sizes of user defined tables

## com.sap.it.nm.commands.deploy.ActivateContentDeployCommand
Command to activate deploy content for a tenant

## com.sap.it.nm.commands.deploy.DeactivateContentDeployCommand
Command to deactivate deploy content for a tenant

## com.sap.it.nm.commands.deploy.DeleteCertificateUserMappingsCommand
Command to delete certificate-to-user mappings for a tenant

## com.sap.it.nm.commands.deploy.DeleteContentCommand
Command to delete content for a tenant

## com.sap.it.nm.commands.deploy.DeployContentCommand
Command to deploy content for a tenant and node type

## com.sap.it.nm.commands.deploy.DownloadContentCommand
Command to download content from a tenant

## com.sap.it.nm.commands.deploy.ExportCertificateUserMappingsCommand
Command to export certificate-to-user mappings of a tenant in form of a keystore

## com.sap.it.nm.commands.deploy.GetContentMetadataCommand
Get supplementary content of a specified artifact

## com.sap.it.nm.commands.deploy.ImportCertificateUserMappingsCommand
Command to save new or updated certificate-to-user mappings in keystore format for a tenant

## com.sap.it.nm.commands.deploy.ListCertificateUserMappingsCommand
Command to list the certificate-to-user mappings of a tenant

## com.sap.it.nm.commands.deploy.ListContentCommand
Command to list content of a tenant

## com.sap.it.nm.commands.deploy.ListContentLogsCommand
Command to list content deploy/delete logs from a tenant

## com.sap.it.nm.commands.deploy.SaveCertificateUserMappingsCommand
Command to insert, update, or delete certificate-to-user mappings for a tenant

## com.sap.it.nm.commands.lock.ListClusterLocksCommand
Command to list cluster locks

## com.sap.it.nm.commands.lock.ReleaseClusterLocksCommand
Command to release cluster locks

## com.sap.it.nm.commands.node.GetNodesCommand
Command to get all nodes for the cluster

## com.sap.it.nm.commands.node.LaunchMgmtNodeCommand
Command to launch a management node for a given tenant

## com.sap.it.nm.commands.node.LaunchNodeCommand
Command to launch a runtime node for a given tenant and node type

## com.sap.it.nm.commands.node.OsgiShellCommand
Command to execute a OSGi command on a given tenant/node

## com.sap.it.nm.commands.node.PrintEnvCommand
Command that pings a node and gets node environment

## com.sap.it.nm.commands.node.RemoveMgmtNodesCommand
Command to remove a management node(s) for a given tenant

## com.sap.it.nm.commands.node.RemoveNodesCommand
Command to remove a runtime node(s) for a given tenant

## com.sap.it.nm.commands.node.StopMgmtNodesCommand
Command to remove a management node for a given tenant

## com.sap.it.nm.commands.node.StopNodesCommand
Command to stop a runtime node for a given tenant

## com.sap.it.nm.commands.node.TailTraceLogCommand
Command to get trace logs for a given tenant / node of specified size

## com.sap.it.nm.commands.profile.GetCapabilitiesCommand
Command that retrieves capabilities available on tenant and a node type

## com.sap.it.nm.commands.profile.GetCapabilitiesWithMetadataCommand
Command that retrieves capability metadata for given capability keys on a tenant and a node type

## com.sap.it.nm.commands.profile.GetEnabledNodeStackProfilesCommand
Command that retrieves set of enabled node stack profile

## com.sap.it.nm.commands.profile.GetNodeStackProfilesCommand
Command that retrieves a node stack profile

## com.sap.it.nm.commands.security.ListCredentialsCommand


## com.sap.it.nm.commands.stats.GetTalkStatsCommand
Command to get count of all log being sent without errors either at the super cluster level or at a tenant cluster

## com.sap.it.nm.commands.task.ListTaskLogsCommand
Command to list task logs

## com.sap.it.nm.commands.task.ListTasksCommand
Command to list tasks

## com.sap.it.nm.commands.tenant.ListActiveTenantConfigurationCommand
Command to list tenants

## com.sap.it.nm.commands.tenant.ListTenantsCommand
Command to list tenants

## com.sap.it.nm.commands.tenant.OnboardTenantCommand
Command to on-board a tenant

## com.sap.it.nm.commands.tenant.UpdateTenantTypeCommand
Command to update the tenant type

## com.sap.it.nm.commands.vm.GetThreadDumpCommand
Obtain thread dump for a node

## com.sap.it.nm.commands.wsdl.WsdlDownloadCommand


## com.sap.it.op.agent.commands.adapter.ListEndpointsCommand


## com.sap.it.op.agent.commands.cxf.ListCxfEndpointsCommand
List cxf endpoints for this node.

## com.sap.it.op.srv.commands.adapter.EndpointsCommand
Retrieve endpoint data and enrich with information on management node.

## com.sap.it.op.srv.commands.cfglog.ConfigChangeLogQueryCommand
Read configuration change log

## com.sap.it.op.srv.commands.component.NodeComponentStatusCommand
List components and deployed content including their state

## com.sap.it.op.srv.commands.cxf.CxfEndpointsCommand
Retrieve cxf endpoint data and enrich with information on management node.

## com.sap.it.op.srv.commands.dashboard.CamelListCommand
Get camel message processing statistic

## com.sap.it.op.srv.commands.dashboard.CxfStatisticCommand
Get cxf message processing statistic

## com.sap.it.op.srv.commands.dashboard.GetNodesHistoryCommand
List node history

## com.sap.it.op.srv.commands.dashboard.IFlowStatisticCommand
Get overall message processing statistic on iFlow grnularity.

## com.sap.it.op.srv.commands.dashboard.MplDetailCommand
Get message processing log data

## com.sap.it.op.srv.commands.dashboard.MplGraphCommand
Get message processing log graph

## com.sap.it.op.srv.commands.dashboard.MplOverviewCommand
List message processing logs

## com.sap.it.op.srv.commands.dashboard.NodeProcessStatisticCommand
Get process information of a node

## com.sap.it.op.srv.commands.dashboard.ParticipantListCommand
List nodes running for tenant(s) and return general information about connected system

## com.sap.it.op.srv.commands.ed.ReadAlertConfigurationCommand
Read alert configuration

## com.sap.it.op.srv.commands.ed.StoreAlertConfigurationCommand
Stores alert configuration

## com.sap.it.op.srv.commands.ilm.DbIndexStatsUpdateCommandSync
Update the index statistics for the database tables

## com.sap.it.op.srv.commands.ilm.MonitoringDataCleanupCommandSync
Cleanup Monitoring Data

## com.sap.it.op.srv.commands.ilm.MonitoringDataCleanupCommandSyncRevision2
Cleanup Monitoring Data

## com.sap.it.op.srv.commands.jobs.OperationsJobCreateCommand
Create Operations Job

## com.sap.it.op.srv.commands.jobs.OperationsJobDeleteCommand
Delete Operations Job

## com.sap.it.op.srv.commands.jobs.OperationsJobDetailCommand
Read Operations Job Details

## com.sap.it.op.srv.commands.jobs.OperationsJobReadCommand
List Operations Jobs

## com.sap.it.op.srv.commands.jobs.OperationsJobUpdateCommand
Update Operations Job

## com.sap.it.op.srv.commands.jobs.actions.OperationsJobActionsListCommand
List All Actions for Operations Job

## com.sap.it.op.srv.commands.regression.MessageProcessingDataCommand
Get data to calculate regressions based on MPLs states and artifacts

## com.sap.it.op.srv.commands.reporting.ConfigChangeReportCommand
Generates a configuration change report and puts it into a datastore

## com.sap.it.op.srv.commands.reporting.MessageProcessingReportsCommand
Generate a message processing report and puts it into a datastore

## com.sap.it.op.srv.commands.reporting.ServiceAvailabilityReportsCommand
Generate a service availability report and put it into a datastore

## com.sap.it.op.srv.commands.sysinfo.ListDeployedBundlesCommand
Return the OSGi bundles known to the framework.

## com.sap.it.op.srv.commands.trace.GetTraceIdCommand
Gets set of stored trace message ids.

## com.sap.it.op.srv.commands.trace.GetTraceMessageCommand
Downloads a set of stored trace messages.

## com.sap.it.op.srv.commands.trace.TraceDataCleanupCommand60min
Cleanup Trace Data

## com.sap.it.trace.command.ExportLogCommand
Command to download the MPL, Trace and the Artifact for a particular execution scenario

