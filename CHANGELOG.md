# Changelog 

## 26Q4

In this release:
- All python services
  - Upgrade from Python 3.8/3.9 -> Python 3.12
- Authenticator:
  - Several critical security updates 
- Streams
  - revokeUserRole was renamed to revokeRole.
- Security (SK)
  - Removed support for addChildRole.
- Files:
  - minor bug fix.
- Apps:
  - minor bug fix.
- Jobs:
  - Improved SSH error recovery.
- Utility Containers updated to latest base images.

### Breaking Changes for Deployer Admins
- Authenticator needs AUTHENTICATOR_APP_SECRET_KEY set in tapis-authenticator-secrets 

### Breaking Changes for Service APIs
- Security Kernel: Support for *addChildRole* has been removed.

### Service Updates
- [Abaco/Actors: 26Q3.0 to 26Q4.0 (abaco/core-v3, abaco/nginxk8s)](https://github.com/TACC/abaco/blob/prod-v3/CHANGELOG.md)
- [Apps: 26Q3.0 to 26Q4.0 (tapis/apps)](https://github.com/tapis-project/tapis-apps/blob/dev/CHANGELOG.md)
- [Authenticator: 26Q3.0 to 26Q4.0 (tapis/authenticator, tapis/authenticator-migrations)](https://github.com/tapis-project/authenticator/blob/prod/CHANGELOG.md)
- [Files: 26Q3.0 to 26Q4.0 (tapis/files)](https://github.com/tapis-project/tapis-files/blob/dev/CHANGELOG.md)
- [Globus-Proxy: 26Q3.0 to 26Q4.0 (tapis/globus-proxy)](https://github.com/tapis-project/globus-proxy/blob/main/CHANGELOG.md)
- [Jobs: 26Q3.0 to 26Q4.0 (tapis/jobs)](https://github.com/tapis-project/tapis-jobs/blob/dev/CHANGELOG.md)
- [MLhub: 26Q3.1 to 26Q4.0 (tapis/ml-hub-rust)](https://github.com/tapis-project/ml-hub-rust/blob/main/CHANGELOG.md)
- [Notifications: 26Q3.0 to 26Q4.0 (tapis/notifications)](https://github.com/tapis-project/tapis-notifications/blob/dev/CHANGELOG.md)
- [PgREST: 26Q3.0 to 26Q4.0 (tapis/pgrest-api)](https://github.com/tapis-project/paas/blob/prod/CHANGELOG.md)
- [Pods: 26Q3.0 to 26Q4.0 (tapis/pods-api)](https://github.com/tapis-project/pods_service/blob/prod/CHANGELOG.md)
- [Security: 26Q3.0 to 26Q4.0 (tapis/security)](https://github.com/tapis-project/tapis-security/blob/dev/CHANGELOG.md)
- [Systems: 26Q3.0 to 26Q4.0 (tapis/systems)](https://github.com/tapis-project/tapis-systems/blob/dev/CHANGELOG.md)
- [Tapipy: 26Q3.0 to 26Q4.0 (tapis/tapipy)](https://github.com/tapis-project/tapipy/blob/main/CHANGELOG.md)
- [TapisUI: 26Q3.0 to 26Q4.0 (tapis/tapisui)](https://github.com/tapis-project/tapis-ui/blob/main/CHANGELOG.md)
- [Tenants: 26Q3.0 to 26Q4.0 (tapis/tenants-api, tapis/tenants-api-migrations, tapis/tenants-api-tests)](https://github.com/tapis-project/tenants-api/blob/prod/CHANGELOG.md)
- [Tokens: 26Q3.0 to 26Q4.0 (tapis/tokens-api, tapis/tokens-api-tests)](https://github.com/tapis-project/tokens-api/blob/prod/CHANGELOG.md)

## 26Q3

In this release:
- Authenticator:
  - Initial support for TMS as an auth provider
  - Fix various issues with login pages
- MLHub:
  - Derive deployment options for Models using the HPC cluster queue / FlexServ / Model compatibility matrix
  - Deployment Target endpoints in the Deployments API
  - Register directories and files as Datasets on Tapis Systems
- Systems:
  - Incremental improvements. No new features or bug fixes.
- Apps:
  - Incremental improvements. No new features one minor bug fix.
- Notifications:
  - Incremental improvements. No new features or bug fixes.
- Jobs:
  - Add support for cancelling of BATCH type jobs where runtime is ZIP.
  - Fix issue with ServiceConnection tester used in job recovery.
  - Add attribute condition to records returned by getJobList.

### Breaking Changes for Deployer Admins
- N/A

### Breaking Changes for Service APIs
- N/A

### Service Updates
- [Systems: 26Q2.0 to 26Q3.0 (tapis/systems)](https://github.com/tapis-project/tapis-systems/blob/dev/CHANGELOG.md)
- [Jobs: 26Q2.0 to 26Q3.0 (tapis/jobs)](https://github.com/tapis-project/tapis-jobs/blob/dev/CHANGELOG.md)
- [Authenticator: 26Q2.0 to 26Q3.0 (tapis/authenticator, tapis/authenticator-migrations)](https://github.com/tapis-project/authenticator/blob/prod/CHANGELOG.md)
- [TapisUI: 26Q2.0 to 26Q3.0 (tapis/tapisui)](https://github.com/tapis-project/tapis-ui/blob/main/CHANGELOG.md)
- [Tokens: 26Q2.0 to 26Q3.0 (tapis/tokens-api, tapis/tokens-api-tests)](https://github.com/tapis-project/tokens-api/blob/prod/CHANGELOG.md)
- [Tenants: 26Q2.0 to 26Q3.0 (tapis/tenants-api, tapis/tenants-api-migrations, tapis/tenants-api-tests)](https://github.com/tapis-project/tenants-api/blob/prod/CHANGELOG.md)
- [Pods: 26Q2.0 to 26Q3.0 (tapis/pods-api)](https://github.com/tapis-project/pods_service/blob/prod/CHANGELOG.md)
- [Abaco/Actors: 26Q2.0 to 26Q3.0 (abaco/core-v3, abaco/nginxk8s)](https://github.com/TACC/abaco/blob/prod-v3/CHANGELOG.md)
- [PgREST: 26Q2.0 to 26Q3.0 (tapis/pgrest-api)](https://github.com/tapis-project/paas/blob/prod/CHANGELOG.md)



## 26Q2

In this release:

- MLHub:
    - Introduced the model deployment control plane for automated, event-triggered reconciliation
    - Added Deployments API
    - Improved model search
    - Deployment strategy annotation in HF model ETL
    - Updated deployment strategies
    - Added canonical model ingestion
- Systems:
  - Fix bug with hostEval for the case of a dynamic effectiveUserId with a loginUser mapping.
- Apps:
  - Incremental improvements. No new features or bug fixes.
- Notifications:
  - Allow subscription names to contain the symbol "@".
- Jobs:
  - Skip fetch and mkdir for *archiveSystem* if *archiveMode* is NEVER.

### Breaking Changes for Deployer Admins
- N/A

### Breaking Changes for Service APIs
- N/A

### Service Updates
- [Systems: 26Q1.0 to 26Q3.0 (tapis/systems)](https://github.com/tapis-project/tapis-systems/blob/dev/CHANGELOG.md)
- [Jobs: 26Q1.0 to 226Q3.0 (tapis/jobs)](https://github.com/tapis-project/tapis-jobs/blob/dev/CHANGELOG.md)
- [Authenticator: 26Q1.0 to 26Q3.0 (tapis/authenticator, tapis/authenticator-migrations)](https://github.com/tapis-project/authenticator/blob/prod/CHANGELOG.md)
- [TapisUI: 26Q1.0 to 26Q3.0 (tapis/tapisui)](https://github.com/tapis-project/tapis-ui/blob/main/CHANGELOG.md)
- [Tokens: 26Q1.0 to 26Q3.0 (tapis/tokens-api, tapis/tokens-api-tests)](https://github.com/tapis-project/tokens-api/blob/prod/CHANGELOG.md)
- [Tenants: 26Q1.0 to 26Q3.0 (tapis/tenants-api, tapis/tenants-api-migrations, tapis/tenants-api-tests)](https://github.com/tapis-project/tenants-api/blob/prod/CHANGELOG.md)
- [Pods: 26Q1.0 to 26Q3.0 (tapis/pods-api)](https://github.com/tapis-project/pods_service/blob/prod/CHANGELOG.md)
- [Abaco/Actors: 26Q1.0 to 26Q3.0 (abaco/core-v3, abaco/nginxk8s)](https://github.com/TACC/abaco/blob/prod-v3/CHANGELOG.md)
- [PgREST: 26Q1.0 to 26Q3.0 (tapis/pgrest-api)](https://github.com/tapis-project/paas/blob/prod/CHANGELOG.md)


## 26Q1

In this release:

- Systems: Adds support for new listType values: SHARED_DIRECT, READ_PERM, MINE and defining *schedulerOptions* as part of a *LogicalQueue*
- Apps: Several bug fixes
- Jobs: Support for merging of *schedulerOptions* defined in a system *logicalQueue* and logging improvements.
- Files: Improved handling of connection failures during file transfers.
- Authenticator: Added support for filtering tenant login by posix group.
- Pods: Large migration to new volume_mount nomenclature.

### Breaking Changes for Deployer Admins

- Note that you must be at Tapis Deployer 25Q4 before moving to 26Q1. Database changes to several postgres databases are assumed to have been done, so if you are still on pre-25Q4, you must do the upgrade to 25Q4 first.
- The systems service must run a kubernetes job to initialize the systems service credential metadata. The readme for this process can be found in the [systems release readme](https://github.com/tapis-project/tapis-systems/blob/dev/release/credinfoinitjob/README_credinfoinitjob).

### Breaking Changes for Service APIs
- Authenticator: Added support for filtering tenant login by posix group in the tacc-all ldap. Make sure login flows are still functioning. DB schema has been modified to account for always allowing authorization for a client. Login will break without running DB migrations
- Pods: Large migration to new volume_mount nomenclature. Migrations take care of this automatically, but change user requests to match and be aware

### Service Updates
- [Systems: 25Q4.0 to 26Q1.0 (tapis/systems)](https://github.com/tapis-project/tapis-systems/blob/dev/CHANGELOG.md)
- [Jobs: 25Q4.0 to 26Q1.0 (tapis/jobs)](https://github.com/tapis-project/tapis-jobs/blob/dev/CHANGELOG.md)
- [Authenticator: 25Q4.0 to 26Q1.0 (tapis/authenticator, tapis/authenticator-migrations)](https://github.com/tapis-project/authenticator/blob/prod/CHANGELOG.md)
- [TapisUI: 25Q4.0 to 26Q1.0 (tapis/tapisui)](https://github.com/tapis-project/tapis-ui/blob/main/CHANGELOG.md)
- [Tokens: 25Q4.0 to 26Q1.0 (tapis/tokens-api, tapis/tokens-api-tests)](https://github.com/tapis-project/tokens-api/blob/prod/CHANGELOG.md)
- [Tenants: 25Q4.0 to 26Q1.0 (tapis/tenants-api, tapis/tenants-api-migrations, tapis/tenants-api-tests)](https://github.com/tapis-project/tenants-api/blob/prod/CHANGELOG.md)
- [Pods: 25Q4.0 to 26Q1.0 (tapis/pods-api)](https://github.com/tapis-project/pods_service/blob/prod/CHANGELOG.md)
- [Abaco/Actors: 25Q4.0 to 26Q1.0 (abaco/core-v3, abaco/nginxk8s)](https://github.com/TACC/abaco/blob/prod-v3/CHANGELOG.md)
- [PgREST: 25Q4.0 to 26Q1.0 (tapis/pgrest-api)](https://github.com/tapis-project/paas/blob/prod/CHANGELOG.md)

## 25Q4

In this release:

- Tapis project is switching to a new date-based versioning scheme. 

### Breaking Changes for Deployer Admins

- Postgres 16 database image is being explicitly set to :16.9 (previously it was just :16). If you have restarted Postgres since last update this may cause your images to be at newer than 16.9. See below for fix.
- Old (pre-1.9.0) Postgres deployments have been removed from deployer. 

### Breaking Changes for Service APIs
- Authenticator: Added support for filtering tenant login by posix group in the tacc-all ldap. Make sure login flows are still functioning. DB schema has been modified to account for always allowing authorization for a client. Login will break without running DB migrations 

### Service Updates
- [Systems: 1.9.1 to 25Q4.0 (tapis/systems)](https://github.com/tapis-project/tapis-systems/blob/dev/CHANGELOG.md)
- [Jobs: 1.9.0 to 25Q4.0 (tapis/jobs)](https://github.com/tapis-project/tapis-jobs/blob/dev/CHANGELOG.md)
- [Authenticator: 1.9.0 to 25Q4.0 (tapis/authenticator, tapis/authenticator-migrations)](https://github.com/tapis-project/authenticator/blob/staging/CHANGELOG.md)

## 1.9.0

In this release:

- Security has introduced support for a new restricted access feature. More details and documentation in a future release.
- Added ability to create site admin users and generate user tokens in the admin tenant.
- Fixed critical bug when deploying a new Tapis installation that caused a race condition between the tenants and tokens services.

### Breaking Changes for Deployer Admins

- Note that you must be at Tapis Deployer 1.8.3 before moving to 1.9.0. Database changes to several postgres databases are assumed to have been done, so if you are still on pre-1.8.3, you must do the upgrade to 1.8.3 first.

### Breaking Changes for Service APIs

- Support for runtime option SINGULARITY_START has been removed.
- Security: Deprecated endpoints ready and sayHello have been removed. Use endpoint readycheck instead.
- Jobs: Deprecated endpoints ready and sayHello have been removed. Use endpoint readycheck instead.
- Authenticator: Slightly modified OIDC flows. Please ensure flows are still functional after update.
- Pods: Changes to templates and combining objects.

### Service Updates

- [Apps: 1.8.1 to 1.9.0 (tapis/apps)](https://github.com/tapis-project/tapis-apps/blob/dev/CHANGELOG.md)
- [Abaco/Actors: 1.8.0 to 1.9.0 (abaco/core-v3)](https://github.com/TACC/abaco/blob/prod-v3/CHANGELOG.md)
- [Authenticator: 1.8.4 to 1.9.0 (tapis/authenticator, tapis/authenticator-migrations)](https://github.com/tapis-project/authenticator/blob/staging/CHANGELOG.md)
- [Files: 1.8.3 to 1.9.0 (tapis/tapis-files, tapis/tapis-files-workers)](https://github.com/tapis-project/tapis-files/blob/dev/CHANGELOG.md)
- [Globus-Proxy: 1.8.0 to 1.9.0 (tapis/globus-proxy)](https://github.com/tapis-project/globus-proxy/blob/dev/CHANGELOG.md)
- [Jobs: 1.8.5 to 1.9.0 (tapis/jobsworker, jobsmigrate, jobsapi)](https://github.com/tapis-project/tapis-jobs/blob/dev/tapis-jobsapi/CHANGELOG.md)
- [Meta: 1.8.2 to 1.9.0 (tapis/metaapi, tapis-meta-rh-server)](https://github.com/tapis-project/tapis-meta/blob/dev/CHANGELOG.md)
- [Notifications: 1.8.1 to 1.9.0 (tapis/notifications, notifications-dispatcher)](https://github.com/tapis-project/tapis-notifications/blob/dev/CHANGELOG.md)
- [PgREST: 1.8.0 to 1.9.0 (tapis/pgrest-api)](https://github.com/tapis-project/paas/blob/prod/CHANGELOG.md)
- [Pods: 1.8.0 to 1.9.0 (tapis/pods-api)](https://github.com/tapis-project/pods_service/blob/dev/CHANGELOG.md)
- [Security: 1.8.1 to 1.9.0 (tapis/securitymigrate, securityadmin, securityapi, securityexport)](https://github.com/tapis-project/tapis-security/blob/dev/tapis-securityapi/CHANGELOG.md)
- [Systems: 1.8.2 to 1.9.1 (tapis/systems)](https://github.com/tapis-project/tapis-systems/blob/dev/CHANGELOG.md)
- [Workflows: 1.8.0 to 1.9.0 (tapis/workflows-api, tapis/workflows-pipelines, tapis/workflow-engine-streams)](https://github.com/tapis-project/tapis-workflows/blob/release-1.7.0/CHANGELOG.md)
- [Tenants: 1.8.4 to 1.9.0 (tapis/tenants-api, tapis/tenants-api-migrations, tapis/tenants-api-tests)](https://github.com/tapis-project/tenants-api/blob/dev/CHANGELOG.md)
- [Tokens: 1.8.4 to 1.9.0 (tapis/tokens-api, tapis/tokens-api-tests)](https://github.com/tapis-project/tokens-api/blob/dev/CHANGELOG.md)
- [TapisUI: 1.8.0 to 1.9.1 (tapis/tapisui)](https://github.com/tapis-project/tapis-ui/blob/dev/CHANGELOG.md)
- [tapipy-tapisservice: 1.8.4 to 1.9.0 (tapis/flaskbase)](https://github.com/tapis-project/tapipy-tapisservice/blob/dev/CHANGELOG.md)


## 1.8.3

This release:

- Contains increased testing and bug fixes in the auth stack.
- Provides utilities for OIDC auth with ./well-known/openid-configuration endpoint.
- Fixes issues in tokens which only lists local development endpoints in servers. Default is no validation. Services should not need to make changes.

### Service Updates

- [Authenticator: 1.8.2 to 1.8.3 (tapis/authenticator, tapis/authenticator-migrations, tapis/authenticator-tests)](https://github.com/tapis-project/authenticator/blob/dev/CHANGELOG.md)
- [Tenants: 1.8.0 to 1.8.1 (tapis/tenants-api, tapis/tenants-api-migrations, tapis/tenants-api-tests)](https://github.com/tapis-project/tenants-api/blob/dev/CHANGELOG.md)
- [Tokens: 1.8.0 to 1.8.1 (tapis/tokens-api, tapis/tokens-api-tests)](https://github.com/tapis-project/tokens-api/blob/dev/CHANGELOG.md)

## 1.8.2

### Breaking Changes for Deployer Admins

- Note that you must be at Tapis Deployer 1.8.0 before moving to 1.8.1+. Database changes to the files postgres are assumed to have been done, so if you are still on pre-1.8.0, you must do the upgrade to 1.8.0 first.
- Warning: Support for runtime option SINGULARITY_START has been deprecated. Support will be removed in a future release. If you have a need for this option please contact Tapis support (cicsupport@tacc.utexas.edu).

### Service Updates

- Update Java services meta and SK to 1.8.1. This will complete the move of all Java services to Java 21.
- Update TMS configuration to always include TMS settings, and to get the TMS secret from kubernetes.
- Jobs Bug fix: Shared application context not correctly set for destination paths of job request file inputs.
- Files: Improved performance for IRODS file directory listings.
- Files Bug fix: Error when transferring a file to the root directory of a system when the source is HTTP or HTTPS.
- Authenticator: Introduced OIDC support with jwks endpoints and dedicated OIDC response endpoints. Created many unit tests; coverage at 100% now.

### Service Updates

- [Authenticator: 1.8.0 to 1.8.2 (tapis/authenticator, tapis/authenticator-migrations, tapis/authenticator-tests)](https://github.com/tapis-project/authenticator/blob/dev/CHANGELOG.md)
- [Files: 1.8.2 to 1.8.3 (tapis/tapis-files, tapis/tapis-files-workers)](https://github.com/tapis-project/tapis-files/blob/dev/CHANGELOG.md)
- [Jobs: 1.8.2 to 1.8.4 (tapis/jobsworker, jobsmigrate, jobsapi)](https://github.com/tapis-project/tapis-jobs/blob/dev/tapis-jobsapi/CHANGELOG.md)
- [Security: 1.8.0 to 1.8.1 (tapis/securitymigrate, securityadmin, securityapi, securityexport)](https://github.com/tapis-project/tapis-security/blob/dev/tapis-securityapi/CHANGELOG.md)
- [Meta: 1.8.0 to 1.8.1 (tapis/metaapi)](https://github.com/tapis-project/tapis-meta/blob/dev/CHANGELOG.md)

## 1.8.1

### Breaking Changes for Deployer Admins

- Note that you must be at Tapis Deployer 1.8.0 before moving to 1.8.1+. Database changes to the files postgres are assumed to have been done, so if you are still on pre-1.8.0, you must do the upgrade to 1.8.0 first.
- Warning: Support for runtime option SINGULARITY_START has been deprecated. Support will be removed in a future release. If you have a need for this option please contact Tapis support (cicsupport@tacc.utexas.edu).

### Service Updates

- Java services (Security, Apps, Files, Jobs, Notifications, Systems) have been updated to use Java 21 (from Java 17).  
- Java services changes: 
  - improved handling of expired service JWTs.
- Security changes:  
  - Add readycheck endpoint.
  - Mark endpoints *ready* and *hello* as deprecated.

### Service Updates

- [Apps: 1.8.0 to 1.8.1 (tapis/apps)](https://github.com/tapis-project/tapis-apps/blob/dev/CHANGELOG.md)
- [Files: 1.8.0 to 1.8.2 (tapis/tapis-files, tapis/tapis-files-workers)](https://github.com/tapis-project/tapis-files/blob/dev/CHANGELOG.md)
- [Jobs: 1.8.0 to 1.8.2 (tapis/jobsworker, jobsmigrate, jobsapi)](https://github.com/tapis-project/tapis-jobs/blob/dev/tapis-jobsapi/CHANGELOG.md)
- [Notifications: 1.8.0 to 1.8.1 (tapis/notifications, notifications-dispatcher)](https://github.com/tapis-project/tapis-notifications/blob/dev/CHANGELOG.md)
- [Systems: 1.8.0 to 1.8.2 (tapis/systems)](https://github.com/tapis-project/tapis-systems/blob/dev/CHANGELOG.md)
- [Security: 1.8.0 to 1.8.1 (tapis/securitymigrate, securityadmin, securityapi, securityexport)](https://github.com/tapis-project/tapis-security/blob/dev/tapis-securityapi/CHANGELOG.md)


## 1.8.0

### Breaking Changes for Deployer Admins

- Note that we updated the Hashicorp Vault image by many release steps (1.8.3 to 1.16.3). While this did not cause issues in our testing, please be sure you have a good Vault backup before proceeding with the updagrade.

- The files postgres data must be migrated to the new postgres 16 container
  before deploying 1.8.0. The new version will have a burnup script for a
  files-postgres-16 container, and it uses a new (empty) pvc. Before bringing all
  files services up, you must bring up the new files-postgres-16 container, and
  migrate the postgres data from the files-postgres container to the
  files-postgres-16 container. The best place to get information about this is
  the postgres docs. This could be done manually (using
  pg_dump/dbdump/dbdumpall). One thing to note is that passwords for postgres
  users will not be migrated and must be reset due to changes in the way that
  postgres hashes the passwords, so be sure to find the db user passwords before
  you get started. This could be scripted and some examples of how that might be
  done are included (they are different for Kubernetes & Docker). The examples
  may be found inside the generated files directory after deployer is run. In general:

  -  Backup your current database in case something goes wrong.
  -  After deployment, burn down all files pods EXCEPT files-postgres. 
  -  Edit the scripts such that they are correct for your environment. Check the variables 
     are defined in files-migrate-pg-11-to-16-vars-configmap.yml (Kube) / migrate-pg-11-to-16-example (Docker)
  -  After migration, check table counts to make sure they are the same for both old and new DBs.
     the script). Check for errors, etc.
  -  cd into the files/postgres directory (postgres - not postgres_16), and burndown 
     the old postgres.
  -  Once the data is successfully migrated and verified, burndown and up any files services 
     that are currently running and restart.


### Service Updates

- [Apps: 1.7.0 to 1.8.0 (tapis/apps)](https://github.com/tapis-project/tapis-apps/blob/dev/CHANGELOG.md)
- [Abaco/Actors: 1.7.0 to 1.8.0 (abaco/core-v3)](https://github.com/TACC/abaco/blob/prod-v3/CHANGELOG.md)
- [Authenticator: 1.7.0 to 1.8.0 (tapis/authenticator, tapis/authenticator-migrations)](https://github.com/tapis-project/authenticator/blob/staging/CHANGELOG.md)
- [Files: 1.7.0 to 1.8.0 (tapis/tapis-files, tapis/tapis-files-workers)](https://github.com/tapis-project/tapis-files/blob/dev/CHANGELOG.md)
- [Globus-Proxy: 1.7.0 to 1.8.0 (tapis/globus-proxy)](https://github.com/tapis-project/globus-proxy/blob/dev/CHANGELOG.md)
- [Jobs: 1.7.0 to 1.8.0 (tapis/jobsworker, jobsmigrate, jobsapi)](https://github.com/tapis-project/tapis-jobs/blob/dev/tapis-jobsapi/CHANGELOG.md)
- [Meta: 1.7.0 to 1.8.0 (tapis/metaapi, tapis-meta-rh-server)](https://github.com/tapis-project/tapis-meta/blob/dev/CHANGELOG.md)
- [Notifications: 1.7.0 to 1.8.0 (tapis/notifications, notifications-dispatcher)](https://github.com/tapis-project/tapis-notifications/blob/dev/CHANGELOG.md)
- [Pods: 1.7.0 to 1.8.0 (tapis/pods-api)](https://github.com/tapis-project/pods_service/blob/dev/CHANGELOG.md)
- [Security: 1.7.0 to 1.8.0 (tapis/securitymigrate, securityadmin, securityapi, securityexport)](https://github.com/tapis-project/tapis-security/blob/dev/tapis-securityapi/CHANGELOG.md)
- [Systems: 1.7.0 to 1.8.0 (tapis/systems)](https://github.com/tapis-project/tapis-systems/blob/dev/CHANGELOG.md)
- [Workflows: 1.7.0 to 1.8.0 (tapis/workflows-api, tapis/workflows-pipelines, tapis/workflow-engine-streams)](https://github.com/tapis-project/tapis-workflows/blob/release-1.7.0/CHANGELOG.md)
- [TapisUI: 1.7.0 to 1.8.0 (tapis/tapisui)](https://github.com/tapis-project/tapis-ui/blob/dev/CHANGELOG.md)
- [Vault: 1.8.3 to 1.16.3 (hashicorp/vault:1.16.3)](https://github.com/hashicorp/vault/releases/tag/v1.16.3)


## 1.7.0 

### Service Updates

- [Apps: 1.6.4 to 1.7.0 (tapis/apps)](https://github.com/tapis-project/tapis-apps/blob/dev/CHANGELOG.md)
- [Authenticator: 1.6.2 to 1.7.0 (tapis/authenticator, tapis/authenticator-migrations)](https://github.com/tapis-project/authenticator/blob/staging/CHANGELOG.md)
- [Files: 1.6.4 to 1.7.0 (tapis/tapis-files, tapis/tapis-files-workers)](https://github.com/tapis-project/tapis-files/blob/dev/CHANGELOG.md)
- [Jobs: 1.6.4 to 1.7.0 (tapis/jobsworker, jobsmigrate, jobsapi)](https://github.com/tapis-project/tapis-jobs/blob/dev/tapis-jobsapi/CHANGELOG.md)
- [Meta: 1.6.1 to 1.7.0 (tapis/metaapi, tapis-meta-rh-server)](https://github.com/tapis-project/tapis-meta/blob/dev/CHANGELOG.md)
- [Notifications: 1.6.2 to 1.7.0 (tapis/notifications, notifications-dispatcher)](https://github.com/tapis-project/tapis-notifications/blob/dev/CHANGELOG.md)
- [Security: 1.6.3 to 1.7.0 (tapis/securitymigrate, securityadmin, securityapi, securityexport)](https://github.com/tapis-project/tapis-security/blob/dev/tapis-securityapi/CHANGELOG.md)
- [Systems: 1.6.5 to 1.7.0 (tapis/systems)](https://github.com/tapis-project/tapis-systems/blob/dev/CHANGELOG.md)
- [Globus-Proxy: 1.6.4 to 1.7.0 (tapis/systems)](https://github.com/tapis-project/tapis-systems/blob/dev/CHANGELOG.md)
- [Workflows: 1.6.0 to 1.7.0 (tapis/workflows-api, tapis/workflows-pipelines, tapis/workflow-engine-streams)](https://github.com/tapis-project/tapis-workflows/blob/release-1.7.0/CHANGELOG.md)
- [Pods: 1.6.0 to 1.7.0 (tapis/pods-api)](https://github.com/tapis-project/pods_service/blob/dev/CHANGELOG.md)
- [TapisUI: 1.7.0 (tapis/tapisui)](https://github.com/tapis-project/tapis-ui/blob/dev/CHANGELOG.md)

### Breaking Changes for Deployer Admins

- If using the globus-proxy component, you must provide 2 variables in host_vars: `globus_client_id` and `globus_client_secret`. They correspond to the id and secret of the service client, as described here: https://docs.globus.org/guides/recipes/automate-with-service-account/ .


## 1.6.4 

### Service Updates

- [Systems: 1.6.4 to 1.6.5 (tapis/systems)](Systems changes: https://github.com/tapis-project/tapis-systems/blob/1.6.5/CHANGELOG.md)
- [Apps: 1.6.3 to 1.6.4 (tapis/apps)](https://github.com/tapis-project/tapis-apps/blob/1.6.4/CHANGELOG.md)
- [Files: 1.6.3 to 1.6.4 (tapis/tapis-files, tapis/tapis-files-workers)](https://github.com/tapis-project/tapis-files/blob/dev/CHANGELOG.md)
- [Jobs: 1.6.3 to 1.6.4 (tapis/jobsworker, jobsmigrate, jobsapi)](https://github.com/tapis-project/tapis-jobs/blob/dev/tapis-jobsapi/CHANGELOG.md)
- [Security: 1.6.2 to 1.6.3 (tapis/securitymigrate, securityadmin, securityapi, securityexport)](https://github.com/tapis-project/tapis-security/blob/dev/tapis-securityapi/CHANGELOG.md)
- [Globus-Proxy: 1.6.2 to 1.6.4 (tapis/globus-proxy)](https://github.com/tapis-project/globus-proxy/blob/dev/CHANGELOG.md)

### Breaking Changes for Deployer Admins

- If using the globus-proxy component, you must provide 2 variables in host_vars: `globus_client_id` and `globus_client_secret`. They correspond to the id and secret of the service client, as described here: https://docs.globus.org/guides/recipes/automate-with-service-account/ .


## 1.6.3 

### Service Updates

- [Authenticator: 1.6.1 to 1.6.2 (tapis/authenticator, tapis/authenticator-migrations)](https://github.com/tapis-project/authenticator/blob/staging/CHANGELOG.md)
- [Systems: 1.6.2 to 1.6.3 (tapis/systems)](https://github.com/tapis-project/tapis-systems/blob/1.6.3/CHANGELOG.md)
- [Files: 1.6.2 to 1.6.3 (tapis/tapis-files, tapis/tapis-files-workers)](https://github.com/tapis-project/tapis-files/blob/dev/CHANGELOG.md)
- [Jobs: 1.6.2 to 1.6.3 (tapis/jobsworker, jobsmigrate, jobsapi)](https://github.com/tapis-project/tapis-jobs/blob/dev/tapis-jobsapi/CHANGELOG.md)
- [Globus-Proxy: 1.6.0 to 1.6.2 (tapis/globus-proxy)](https://github.com/tapis-project/globus-proxy/blob/dev/CHANGELOG.md)
- Removed Monitoring-Kibana & Monitoring-Elasticsearch components. These may be left in burndown scripts for now but will be removed in a future release.

## 1.6.2

### Service Updates

- [Systems: 1.6.1 to 1.6.2 (tapis/systems)](https://github.com/tapis-project/tapis-systems/blob/1.6.2/CHANGELOG.md)
- [Apps: 1.6.1 to 1.6.2 (tapis/apps)](https://github.com/tapis-project/tapis-apps/blob/1.6.2/CHANGELOG.md)
- [Notifications: 1.6.1 to 1.6.2 (tapis/notifications, notifications-dispatcher)](https://github.com/tapis-project/tapis-notifications/blob/1.6.2/CHANGELOG.md)
- [Files: 1.6.1 to 1.6.2 (tapis/tapis-files, tapis/tapis-files-workers)](https://github.com/tapis-project/tapis-files/blob/dev/CHANGELOG.md)
- [Jobs: 1.6.1 to 1.6.2 (tapis/jobsworker, jobsmigrate, jobsapi)](https://github.com/tapis-project/tapis-jobs/blob/dev/tapis-jobsapi/CHANGELOG.md)
- [Security: 1.6.1 to 1.6.2 (tapis/securitymigrate, securityadmin, securityapi, securityexport)](https://github.com/tapis-project/tapis-security/blob/dev/tapis-securityapi/CHANGELOG.md)
- [Meta: 1.6.0 to 1.6.1 (tapis/metaapi, tapis-meta-rh-server)](https://github.com/tapis-project/tapis-meta/blob/dev/CHANGELOG.md)
- [Authenticator: 1.6.0 to 1.6.1 (tapis/authenticator, tapis/authenticator-migrations)](https://github.com/tapis-project/authenticator/blob/staging/CHANGELOG.md#161---2024-05-21-estimated)


## 1.6.1 

Tapis 1.6.1 contains a number of new features, enhancements and bug fixes.  In addition to across-the-board dependency updates, significant new capabilities are highlighted below. More detail can be found in the Changelog for each of the services.

### Service Updates

- [Security: 1.6.0 to 1.6.1 (tapis/securitymigrate, securityadmin, securityapi, securityexport)](https://github.com/tapis-project/tapis-security/blob/dev/tapis-securityapi/CHANGELOG.md)
  - Improved performance of role and permission APIs.
- [Systems: 1.6.0 to 1.6.1 (tapis/systems)](https://github.com/tapis-project/tapis-systems/blob/dev/CHANGELOG.md)
  - Upgraded DTN support (breaking change for existing DTN users only)
  - Added system ID parameter on initial Globus authentication (breaking change).
  - Extended tenant administrator's ability to list systems.
- [Apps: 1.6.0 to 1.6.1 (tapis/apps)](https://github.com/tapis-project/tapis-apps/blob/dev/CHANGELOG.md)
  - Upgraded DTN support (breaking change for existing DTN users only)
  - Allow enable/disable of specific application versions.
  - Added envKey attribute for file inputs.
- [Jobs: 1.6.0 to 1.6.1 (tapis/jobsworker, jobsmigrate, jobsapi)](https://github.com/tapis-project/tapis-jobs/blob/dev/tapis-jobsapi/CHANGELOG.md)
  - Upgraded DTN support (breaking change for existing DTN users only)
  - Added envKey attribute for file inputs.
  - Added job termination condition code.
- [Files: 1.6.0 to 1.6.1 (tapis/tapis-files, tapis/tapis-files-workers)](https://github.com/tapis-project/tapis-files/blob/dev/CHANGELOG.md)
  - Regex/glob matching for file listings on POSIX systems.
  - Refactored codebase to improve reliability.
- [Notifications: 1.6.0 to 1.6.1 (tapis/notifications, notifications-dispatcher)](https://github.com/tapis-project/tapis-notifications/blob/dev/CHANGELOG.md)
- [Globus-Proxy: 1.6.0 to 1.6.1 (tapis/globus-proxy)](https://github.com/tapis-project/globus-proxy/blob/dev/CHANGELOG.md)



## 1.6.0 

### Service Updates

- [Abaco: 1.5.0 to 1.6.0 (abaco/core-v3)](https://github.com/TACC/abaco/blob/prod-v3/CHANGELOG.md)
- [Apps: 1.5.10 to 1.6.0 (tapis/apps)](https://github.com/tapis-project/tapis-apps/blob/dev/CHANGELOG.md)
- [Authenticator: 1.5.1 -> 1.6.0 (tapis/authenticator, tapis/authenticator-migrations)](https://github.com/tapis-project/authenticator/blob/dev/CHANGELOG.md)
- [Files: 1.5.10 to 1.6.0 (tapis/tapis-files, tapis/tapis-files-workers)](https://github.com/tapis-project/tapis-files/blob/dev/CHANGELOG.md)
- [Globus-Proxy: 1.5.0 to 1.6.0 (tapis/globus-proxy)](https://github.com/tapis-project/globus-proxy/blob/dev/CHANGELOG.md)
- [Jobs: 1.5.10 to 1.6.0 (tapis/jobsworker, jobsmigrate, jobsapi)](https://github.com/tapis-project/tapis-jobs/blob/dev/tapis-jobsapi/CHANGELOG.md)
- [Meta: 1.5.10 to 1.6.0 (tapis/metaapi, tapis-meta-rh-server)](https://github.com/tapis-project/tapis-meta/blob/dev/CHANGELOG.md)
- [Notifications: 1.5.12 to 1.6.0 (tapis/notifications, notifications-dispatcher)](https://github.com/tapis-project/tapis-notifications/blob/dev/CHANGELOG.md)
- [Security: 1.5.10 to 1.6.0 (tapis/securitymigrate, securityadmin, securityapi, securityexport)](https://github.com/tapis-project/tapis-security/blob/dev/tapis-securityapi/CHANGELOG.md)
- [Systems: 1.5.10 to 1.6.0 (tapis/systems)](https://github.com/tapis-project/tapis-systems/blob/dev/CHANGELOG.md)
- Removed the stern component from monitoring


## 1.5.3

### Services Updates

- [Streams: 1.5.0 -> 1.5.1 (tapis/streams-api)](https://github.com/tapis-project/streams-api/blob/prod/CHANGELOG.md)
- This release also fixes a bug with Streams InfluxDB data location inside the container that was causing saved data to be lost between container restarts.
- [Pods: 1.5.0 to 1.5.3 (tapis/pods-api)](https://github.com/tapis-project/pods_service/blob/prod/CHANGELOG.md)


## 1.5.2

### Services Updates

- [Systems: 1.5.0 to 1.5.10 (tapis/systems)](https://github.com/tapis-project/tapis-systems/blob/dev/CHANGELOG.md)
- [Apps: 1.5.0 to 1.5.10 (tapis/apps)](https://github.com/tapis-project/tapis-apps/blob/dev/CHANGELOG.md)
- [Notifications: 1.5.0 to 1.5.10 (tapis/notifications, notifications-dispatcher)](https://github.com/tapis-project/tapis-notifications/blob/dev/CHANGELOG.md)
- [Files: 1.5.0 to 1.5.10 (tapis/tapis-files, tapis/tapis-files-workers)](https://github.com/tapis-project/tapis-files/blob/dev/CHANGELOG.md)
- [Jobs: 1.5.0 to 1.5.10 (tapis/jobsworker, jobsmigrate, jobsapi)](https://github.com/tapis-project/tapis-jobs/blob/dev/tapis-jobsapi/CHANGELOG.md)
- [Security: 1.5.0 to 1.5.10 (tapis/securitymigrate, securityadmin, securityapi, securityexport)](https://github.com/tapis-project/tapis-security/blob/dev/tapis-securityapi/CHANGELOG.md)
- [Meta: 1.5.0 to 1.5.10 (tapis/metaapi)](https://github.com/tapis-project/tapis-meta/blob/dev/CHANGELOG.md)
- Rebuild java services with latest shared code to fix JWT validation issue.


## 1.5.1

### Services Updates

- This is a bugfix release to address a small bug with Authenticator in 1.5.0. It is not an critical bug and does not affect Tapis < 1.5.0. 
- [ Authenticator: 1.5.0 -> 1.5.1 (tapis/authenticator, tapis/authenticator-migrations)](https://github.com/tapis-project/authenticator/blob/staging/CHANGELOG.md)
- Several bugfixes & improvements to the Docker flavor of deployer.

## 1.5.0 

### Services Updated

- [ Authenticator: 1.4.0 -> 1.5.0 (tapis/authenticator, tapis/authenticator-migrations)](https://github.com/tapis-project/authenticator/blob/dev/CHANGELOG.md]
- [ Streams: 1.4.0 -> 1.5.0 (tapis/streams-api)](https://github.com/tapis-project/streams-api/blob/prod/CHANGELOG.md)
- Other 1.4.x Tapis containers versions will be updated to 1.5.0

## 1.4.3

### Services Updated 

- This release contains several bugfixes & improvements for the Docker flavor of Tapis Deployer. 
- [ Systems: 1.4.1 to 1.4.2 (tapis/systems)](https://github.com/tapis-project/tapis-systems/blob/1.4.2/CHANGELOG.md)
- [ Apps: 1.4.1 to 1.4.2 (tapis/apps)](https://github.com/tapis-project/tapis-apps/blob/1.4.2/CHANGELOG.md)
- [ Notifications: 1.4.0 to 1.4.1 (tapis/notifications, notifications-dispatcher)](https://github.com/tapis-project/tapis-notifications/blob/1.4.1/CHANGELOG.md)
- [ Files: 1.4.2 to 1.5.0 (tapis/tapis-files, tapis/tapis-files-workers)](https://github.com/tapis-project/tapis-files/blob/dev/CHANGELOG.md)
- [ Jobs: 1.4.2 to 1.5.0 (tapis/jobsworker, jobsmigrate, jobsapi)](https://github.com/tapis-project/tapis-jobs/blob/dev/tapis-jobsapi/CHANGELOG.md)
- [ Globus-Proxy: 1.4.2 to 1.4.3 (tapis/globus-proxy)](https://github.com/tapis-project/globus-proxy/blob/dev/CHANGELOG.md)



### Breaking Changes for Deployer Admins

- This is ONLY for Docker Tapis installs updating; it is NOT applicable to Kubernetes installs: Some components' Postgres directory volume mounts have moved within the `tapisdatadir` and may need to be moved on disk before starting the containers. Each component should now follow a similar structure, e.g. for authenticator: `tapisdatadir/authenticator/postgres/data` should contain the Postgres data, such as the `PG_VERSION` file, `pg_wal` directory, etc. 


## 1.4.2

### Services Updated

- [Files: 1.4.1 to 1.4.2 (tapis/tapis-files, tapis/tapis-files-workers)](https://github.com/tapis-project/tapis-files/blob/dev/CHANGELOG.md)
- [Jobs: 1.4.1 to 1.4.2 (tapis/jobsworker, jobsmigrate, jobsapi)](https://github.com/tapis-project/tapis-jobs/blob/dev/tapis-jobsapi/CHANGELOG.md)

## 1.4.1

### Services Updated

- [Systems: 1.4.0 to 1.4.1 (tapis/systems)](https://github.com/tapis-project/tapis-systems/blob/1.4.1/CHANGELOG.md)
- [Apps: 1.4.0 to 1.4.1 (tapis/apps)](https://github.com/tapis-project/tapis-apps/blob/1.4.1/CHANGELOG.md)
- [Files: 1.4.0 to 1.4.1 (tapis/tapis-files, tapis/tapis-files-workers)](https://github.com/tapis-project/tapis-files/blob/dev/CHANGELOG.md)
- [Jobs: 1.4.0 to 1.4.1 (tapis/jobsworker, jobsmigrate, jobsapi)](https://github.com/tapis-project/tapis-jobs/blob/dev/tapis-jobsapi/CHANGELOG.md)

## 1.4.0

### Services Updated

- All Tapis components will be updated from versions 1.3.x to 1.4.0.
  - [Workflows](https://github.com/tapis-project/tapis-workflows/blob/release-1.4.0/CHANGELOG.md)
  - [Pods](https://github.com/tapis-project/pods_service/blob/prod/CHANGELOG.md#140---2023-07-06)
  - [Systems](https://github.com/tapis-project/tapis-systems/blob/1.4.0/CHANGELOG.md) 
  - [Apps](https://github.com/tapis-project/tapis-apps/blob/local/CHANGELOG.md)
  - [Files](https://github.com/tapis-project/tapis-files/blob/dev/CHANGELOG.md)
  - [Jobs](https://github.com/tapis-project/tapis-jobs/blob/dev/tapis-jobsapi/CHANGELOG.md)
  - [Authenticator](https://github.com/tapis-project/authenticator/blob/staging/CHANGELOG.md)
  - [Meta](https://github.com/tapis-project/tapis-meta/blob/dev/CHANGELOG.md)
  - [Tenants](https://github.com/tapis-project/tenants-api/blob/dev/CHANGELOG.md)
  - [Tokens](https://github.com/tapis-project/tokens-api/blob/dev/CHANGELOG.md)
  - [Notifications](https://github.com/tapis-project/tapis-notifications/blob/dev/CHANGELOG.md)
  - [Globus-Proxy](https://github.com/tapis-project/globus-proxy/blob/dev/CHANGELOG.md)
  - [Security](https://github.com/tapis-project/tapis-security/blob/dev/tapis-securityapi/CHANGELOG.md)
- Nginx locations for individual components have been split into their own location files. Should not cause a breaking change or interrupt routing. 

### Breaking Changes for Services / Tapis Users

- For Systems and Apps: Environment variables beginning with _tapis are no longer valid in the envVariables attribute. (This matches existing Jobs service behavior.) If you are a Tapis user who creates or maintains Systems or Apps resources, creating a resource that specifies an environment variable starting with _tapis will now result in the resource creation to be rejected. If such a resource already exists, future jobs that use it will fail.
- Authenticator:
  - The DELETE /v3/oauth2/clients endpoint now returns the standard 5-stanza Tapis response. Previously, it returned an empty HTTP response. Applications that use this endpoint should be updated to handle a non-empty response.
  - The POST /v3/oauth2/tokens endpoint has been changed in the case of the device_code grant to require only the client_id as a POST parameter. Previously, the client_id and client_key were erroneously both required to be passed using an HTTP Basic Auth header. Client applications that utilized the device code grant type and passed the client credentials as part of the HTTP Basic Auth header must be updated to pass only the client id as part of the POST payload. The OA3 spec has been updated to reflect this new requirement. See issue #32.
- Globus-Proxy:
  - In order for a primary or associate site to support Tapis systems of type GLOBUS, a Globus project must be created and registered. This yields a Globus client ID that must be configured as part of the Tapis environment. For more information please see:
https://tapis.readthedocs.io/en/latest/deployment/deployer.html#configuring-support-for-globus (This is not a breaking change per se, but is required for Globus-Proxy to function.)

### Deployer Updates

- Nginx locations for individual components have been split into their own location files. This should not cause a breaking change or interrupt routing.

### Breaking Changes for Deployer Admins

- None

## 1.3.8

- Added java heap max and min options for apps, systems, and notifications when using Docker compose.
- [Jobs: 1.3.4 to 1.3.5 (tapis/jobsworker, jobsmigrate, jobsapi)](https://github.com/tapis-project/tapis-jobs/blob/dev/tapis-jobsapi/CHANGELOG.md)
- [Systems: 1.3.2 to 1.3.3 (tapis/systems)](https://github.com/tapis-project/tapis-systems/blob/1.3.3/CHANGELOG.md)
- [Files: 1.3.5 to 1.3.6 (tapis/tapis-files, tapis/tapis-files-workers)](https://github.com/tapis-project/tapis-files/blob/dev/CHANGELOG.md)
- [Pods: 1.3.0 to 1.3.1 (tapis/pods-api)](https://github.com/tapis-project/pods_service/blob/prod/CHANGELOG.md#131---2023-06-06)
- [Abaco: 1.3.0 to 1.3.1 (abaco/core-v3)](https://github.com/TACC/abaco/blob/prod-v3/CHANGELOG.md#131---2023-06-06)
- Refactored deployment scripts for files and added a script to create the files db if it doesn't exist
- Docker Flavor update:  
  - Added verification scripts for more core components
  - Changed secrets to using a python script for parsing instead of bash scripting 
  - Added a DB init script for files
  - Removed hard-coded urls in proxy
  - General cleanup & bugfixes

### Breaking Changes

- There is a breaking change related to how Files and Systems interact for systems of type IRODS. Please see the [CHANGELOG](https://github.com/tapis-project/tapis-files/blob/dev/CHANGELOG.md) for the Files service for more information.

## 1.3.7

- [Authenticator: 1.3.3 to 1.3.4 (authenticator & authenticator-migrations)](https://github.com/tapis-project/authenticator/blob/prod/CHANGELOG.md)
- [Notifications: 1.3.3 to 1.3.4 (notifications, notifications-dispatcher)](https://github.com/tapis-project/tapis-notifications/blob/1.3.4/CHANGELOG.md)
- [Globus Proxy: 1.3.0 to 1.3.1 (globus-proxy)](https://github.com/tapis-project/globus-proxy/blob/dev/CHANGELOG.md)
- Added optional `skadmin_sk_privileged_sa` var to skadmin component to enable Kubernetes privilege separation.
- Beta release: A new way of deploying Tapis using Docker instead of Kubernetes is now in Beta. By setting `tapisflavor: docker` in the Ansible config, Deployer uses a different set of templates to create the Docker-based Tapis installation scripts. So far only a subset of the components are functional. 

## 1.3.6

- [Authenticator: 1.3.0 to 1.3.3 (authenticator & authenticator-migrations)](https://github.com/tapis-project/authenticator/blob/prod/CHANGELOG.md)
- [Jobs: 1.3.2 to 1.3.4 (tapis/jobsapi, tapis/jobsmigrate, tapis/jobsworker)](https://github.com/tapis-project/tapis-jobs/blob/dev/tapis-jobsapi/CHANGELOG.md)
- [SK 1.3.1 to 1.3.2 (tapis/securitymigrate, tapis/securityexport, tapis/securityadmin, tapis/securityapi)](https://github.com/tapis-project/tapis-security/blob/dev/tapis-securityapi/CHANGELOG.md)
- [Systems: 1.3.1 to 1.3.2 (tapis/systems)](https://github.com/tapis-project/tapis-systems/blob/1.3.2/CHANGELOG.md)
- [Apps: 1.3.2 to 1.3.3 (tapis/apps)](https://github.com/tapis-project/tapis-apps/blob/1.3.3/CHANGELOG.md)
- [Notifications: 1.3.1 to 1.3.3 (tapis/notifications, notifications-dispatcher)](https://github.com/tapis-project/tapis-notifications/blob/1.3.3/CHANGELOG.md)


## 1.3.5

**Breaking Changes**

Previous versions of Tapis Deployer have placed important vault configs in ~/vault, ~/vault-token. These files are now moved to a configurable directory set by the `tapisdatadir` variable. This should be set to the directory on your deployment machine that contains data for your installation and should

**If you migrating from an existing Tapis deployement** be sure to copy:
- create the `tapisdatadir`/vault directory
- copy ~/vault file to `tapisdatadir`/vault/vault-init file
- copy ~/vault-token file to `tapisdatadir`/vault/vault-token file


Other changes:

Image updates for:

- Systems: 1.3.0 to 1.3.1 (tapis/systems)
- Apps: 1.3.1 to 1.3.2 (tapis/apps)
- Notifications: 1.3.0 to 1.3.1 (tapis/notifications,notifications-dispatcher)
- Jobs: 1.3.1 to 1.3.2 (tapis/jobsworker, jobsmigrate, jobsapi)
- SK: 1.3.0 to 1.3.1 (tapis/securitymigrate, securityexport, securityadmin, securityapi)
- Files: 1.3.2 to 1.3.3 (tapis/tapis-files and tapis/tapis-files-workers)


## 1.3.4

- Vault config (vault.hcl) fixes

## 1.3.3

- Updated security images to 1.3.1 

## 1.3.2

- Updated several image minor release versions. 
- Added VERSION file to reflect which version of tapis-deployer was used.

**Breaking Changes**

- If you have an existing Tapis deployment, you may be using the "file" storage type for vault. In the future the default will use "raft" storage type. For new installs, no action is required. Follow Migration steps below to migrate from file to raft storage.

### Migration from 1.2.x steps 

- Check your existing vault for storage type. Exec into the container and get storage type

    kubectl exec -it deploy/vault vault status | grep "Storage Type"
    Storage Type    file

If your storage type if "file", include this in your host_vars:

    vault_raft_storage: false

If your storage type is "raft", no further action required. Ensure that "vault_raft_storage" var is undefined in your host_vars.

## 1.3.0 

**Breaking Changes**

- Tapis Deployer 1.3.0 differs greatly from 1.2.x. Please refer to the documentation https://tapis.readthedocs.io/en/latest/technical/index.html for migration guide.  
- The template generation backend was redone using Ansible.
- The input generator is deprecated.

### Migration from 1.2.x steps 

- Remove "tokens_tenants" var from the tokens section of your input file. Is now set to ["*"] by default, meaning tokens will get a list of tenants from tenants service.
- Remove "authenticator_service_tenants" var from the authenticator section of your input file. Is now set to ["*"] by default, meaning authenticator will get a list of tenants from tenants service.
- Update your host_vars (deployer input file) to include the following new variables. (see inventory_examples for reference):

    # Choose where your deployment files should be created.
    tapisdir: '{{ ansible_env.HOME }}/tmp/{{ inventory_hostname }}'
    tapisdatadir: '{{ ansible_env.HOME }}/tmp/{{ inventory_hostname }}-data'


## 1.2.x - 2023-01-06 

- Docker flavor: Proxy/Nginx: Moved each location stanza to its own file.


## 1.2.0 - 2022-05-31

This is the initial release of Tapis Deployer components.

It attempts to reconcile differences between input files and generator checks.

### Breaking Changes:
- None.

### New features:
- Created input generator.
- Add more checks to ensure the vault is running before starting other services.
- Add workflows service.
- Add container-registry service.
- Add globus-proxy service.


### Bug fixes:
- None.


## 0.9.1 - 2022-01-13

-

## 0.9.0 - 2022-01-12

Initial pre-release of Tapis Deployer for generating Tapis deployment YAML & scripts.

### Breaking Changes:

- Initial release.

### New features:

 - Initial release.

### Bug fixes:

- None.
