---
sidebar_label: EMR Serverless ✨
---

# EMR Serverless

Amazon EMR Serverless runs Apache Spark and Apache Hive jobs without a cluster. You create an application, submit job runs to it, and EMR Serverless adds and removes workers as each job needs them. This chapter describes what changes when a workload moves from an on-premises Hadoop cluster or from Amazon EMR on EC2 to EMR Serverless. It also lists the settings to decide before the first production job.

Each section links to the page of the [Amazon EMR Serverless User Guide](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/emr-serverless.html) that has the full procedure. The release numbers and limits on this page come from the User Guide as of December 2026. Check the linked pages for current values.

## Workload Fit

An EMR Serverless application has one of two types, Spark or Hive. EMR Serverless fits the following workloads.

- Spark and Hive batch jobs that run on a schedule or on demand.
- Jobs with variable or infrequent schedules. By default an application stops after 15 idle minutes, and a stopped application runs no workers.
- Spark Structured Streaming jobs, on release 7.1.0 and higher.
- Interactive Spark work from EMR Studio notebooks, an Apache Livy endpoint, or Spark Connect sessions.
- Teams that need separate environments, releases, or capacity limits and do not want to run one cluster for each team.

EMR Serverless does not fit the following workloads. The chapter [How Deployment Options Affect Segmentation](../cluster-segmentation/deployment-options.md) compares it with EMR on EC2 and EMR on EKS for these cases.

- Workloads that use HBase, Flink, Trino, or another framework that is not Spark or Hive.
- Workloads that depend on HDFS. EMR Serverless has no HDFS, and worker disks hold temporary data such as shuffle files.
- Workloads that depend on a custom AMI, bootstrap actions, or operating system configuration. A [custom image](#dependencies) can carry libraries and runtime dependencies.
- Jobs that must start within seconds at any time of day, unless you keep [pre-initialized capacity](#pre-initialized-capacity) running. Pre-initialized workers are billed while the application is started, including when no job is running.

## Concept Mapping

The following table maps what a job uses on an on-premises Hadoop cluster or on EMR on EC2 to its counterpart on EMR Serverless.

| On-premises Hadoop or EMR on EC2 | EMR Serverless |
|---|---|
| A cluster with one release and a set of installed frameworks | An application, which has one release and one type (Spark or Hive) |
| `spark-submit`, a Hive script, or an EMR step | A job run, submitted with the `StartJobRun` API |
| YARN containers on cluster nodes | Workers, each with a vCPU, memory, and disk size that the job sets |
| Cluster size or YARN queue capacity | The application's maximum capacity in vCPU, memory, and disk |
| Managed scaling or an automatic scaling policy | Workers that EMR Serverless adds and removes for each job, up to the maximum capacity |
| A cluster that stays up so that jobs start without delay | Pre-initialized capacity |
| An idle timeout that terminates the cluster | Auto-stop, which is on by default |
| HDFS | Amazon S3 |
| A Hive metastore service | The AWS Glue Data Catalog, or an external Hive metastore reached through a VPC |
| The EC2 instance profile or the Kerberos principal that a job runs as | A job runtime role, which is an IAM role passed with each job run |
| Bootstrap actions or a custom AMI | A custom image, a Python virtual environment archive, or `--jars` and `--py-files` |
| YARN log aggregation and the Spark History Server | Logs in managed storage, Amazon S3, or Amazon CloudWatch, with the Spark UI and Spark History Server opened from the EMR Studio console |

The User Guide defines application, job run, worker, and pre-initialized capacity on the [What is Amazon EMR Serverless](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/emr-serverless.html) page.

## Release Selection

EMR Serverless supports Amazon EMR release 6.6.0 and higher. The [release versions](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/release-versions.html) page lists two release lines. The following table shows the newest release in each line as of December 2026.

| Release line | Release label | Versions in this release |
|---|---|---|
| Amazon EMR | `emr-7.14.0` | Spark 3.5.8, Hive 3.1.3, Tez 0.10.2 |
| AWS runtime for Apache Spark | `emr-spark-8.2.0` | Spark 4.1.3, Iceberg 1.11.0, Delta Lake 4.2.0, Hudi 1.1.1 |

A job must be compatible with the Spark or Hive version in the release. If the Spark version on the source cluster is older, plan the Spark upgrade as part of the migration. The [Spark Agents](../spark-agents/introduction.md) chapter describes the Apache Spark Upgrade Agent and the EMR Serverless releases that it supports.

To compare two releases, create one application on each release and run the same job on both.

Some features need a minimum release. The following table lists the minimum release for the features that this chapter mentions.

| Feature | Minimum release |
|---|---|
| [Custom images](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/application-custom-image.html) | 6.9.0 |
| [Java 17 runtime](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/using-java-runtime.html) | 6.11.0 |
| [EMR Studio notebooks](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/interactive-workloads.html) and [Apache Livy endpoints](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/interactive-workloads-livy-endpoints.html) | 6.14.0 |
| [Encryption between workers](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/interworker-encryption.html) and [Amazon S3 Access Grants](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/access-grants.html) | 6.15.0 |
| [Job concurrency and queuing](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/applications-concurrency-queuing.html) | 7.0.0, and on by default from 7.3.0 |
| [Streaming jobs](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/jobs-streaming.html), [job retries](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/jobs-resiliency.html), [shuffle-optimized disks](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/jobs-shuffle-optimized-disks.html), and [Amazon Managed Service for Prometheus](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/monitor-with-prometheus.html) | 7.1.0 |
| [Lake Formation fine-grained access control](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/emr-serverless-lf-enable.html) for read operations | 7.2.0 for Hive and Iceberg tables, 7.6.0 for Delta Lake and Hudi tables |
| [Trusted identity propagation](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/emr-serverless-tip-simplified.html) | 7.8.0 |
| [Job cancellation with a grace period](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/job-cancellation-grace-period.html) | 7.9.0 |
| [Serverless storage](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/jobs-serverless-storage.html), and Lake Formation fine-grained access control for write operations on Hive, Iceberg, and Delta Lake tables | 7.12.0 |
| [Spark Connect sessions](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/spark-connect.html) | 7.13.0 |
| Application and job Spark configuration [merged instead of replaced](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/release-version-7140.html) | 7.14.0 |

## Application Design

### Number of Applications

Each application has its own release, type, network configuration, and maximum capacity. IAM policies control which users and roles can use it. Jobs in different applications are isolated from each other at the network level. The User Guide suggests separate applications in the following cases.

- Different frameworks, or different versions of the same framework.
- A new release under test beside the current release.
- Test and production environments.
- Teams that need their own cost controls and usage tracking.
- Different lines of business.
- Jobs that run untrusted code. This case comes from the [security best practices](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/security-best-practices.html) page.

### Start and Stop Behavior

By default an application starts when a job is submitted and stops after 15 minutes without activity. You can change the idle time or turn off either behavior. The [application behavior](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/app-behavior.html) page describes both settings.

You can change the maximum capacity [while the application is started](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/updating-running-applications.html). The same page describes when a custom image can be updated without a stop, which is not supported on applications with pre-initialized capacity. You can change pre-initialized capacity and the auto-start and auto-stop settings only when the application is in the CREATED or STOPPED state.

### Maximum Capacity and Account Quotas

The workers that run at the same time are limited by the application's maximum capacity and by an account quota.

**Maximum capacity** is set on the application as vCPU, memory in GB, and disk in GB. The User Guide recommends that you multiply the number of workers by the worker size. For example, 100 workers with 4 vCPU, 30 GB of memory, and 20 GB of disk give a maximum capacity of 400 vCPU, 3,000 GB of memory, and 2,000 GB of disk. When an application is at its maximum capacity, new job runs and worker requests can fail with an error that names `maximumCapacity`. The [troubleshooting](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/jobs-troubleshoot.html) page lists these errors.

**The account quota** is named `Max concurrent vCPUs per account`. It applies to all applications in the account in one Region. The default is 16 vCPU and you can request an increase. The [service quotas](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/endpoints-quotas.html) page states that new accounts start with lower quotas and that EMR Serverless raises them automatically based on usage. Compare this quota with the peak concurrent vCPU of the workload that you plan to move, and request an increase in Service Quotas before the cutover. EMR Serverless publishes quota usage to the `AWS/Usage` namespace in CloudWatch every minute. Workers that run on Flex count against a separate quota, `Max concurrent Flex vCPUs per account`, which also defaults to 16 vCPU.

### Worker Sizes

A job sets the size of its driver and executors. The following table lists the [supported worker sizes](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/app-behavior.html).

| vCPU | Memory |
|---|---|
| 1 | 2 GB to 8 GB, in 1 GB steps |
| 2 | 4 GB to 16 GB, in 1 GB steps |
| 4 | 8 GB to 30 GB, in 1 GB steps |
| 8 | 16 GB to 60 GB, in 4 GB steps |
| 16 | 32 GB to 120 GB, in 8 GB steps |
| 32 | 60 GB, 120 GB, or 244 GB |

Each worker has 20 GB to 200 GB of temporary disk.

Spark adds a memory overhead to each driver and executor. The default overhead is 10 percent of the container memory, with a minimum of 384 MB. The container memory plus the overhead must fit in the worker. For example, an executor with 27 GB of memory needs 29.7 GB with the overhead, which fits a worker with 4 vCPU and 30 GB. When you carry over `spark.executor.cores` and `spark.executor.memory` from a YARN cluster, choose values that fit one of these sizes.

### Pre-initialized Capacity

[Pre-initialized capacity](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/pre-init-capacity.html) keeps a set number of workers running while the application is started. A job that fits these workers starts on them and does not wait for new workers. For a Spark application you set a count and a size for drivers and for executors. For a Hive application you set them for Hive drivers and for Tez task workers.

- Pre-initialized workers are billed while the application is started, including when no job is running. Keep auto-stop on. A stopped application releases the workers.
- A job uses a pre-initialized worker only if the memory of the worker is larger than the memory that the job requests plus the Spark overhead. A job that requests half the size of the worker uses half of what the worker provides.
- A job that needs more workers than the pool holds gets additional workers on demand, up to the maximum capacity.
- Executors of job runs that use Flex, and job runs that use serverless storage, do not use pre-initialized workers.
- A job on an application with Lake Formation fine-grained access control uses two Spark drivers. The User Guide suggests twice the number of pre-initialized drivers for these applications.

### Job Concurrency and Queuing

On release 7.0.0 and higher, an application can limit the number of job runs that execute at the same time and hold the others in the QUEUED state. It is enabled by default on release 7.3.0 and higher. Use it where a YARN queue limited the number of applications that ran at once on the source cluster.

| Setting | Range | Notes |
|---|---|---|
| `maxConcurrentRuns` | 1 to 1,000 | You can change it while the application is started. |
| `queueTimeoutMinutes` | 15 to 720 | A job run that is still queued after this time times out. |

An account can have up to 2,000 job runs in the QUEUED state. [Concurrency and queuing](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/applications-concurrency-queuing.html) applies to batch and streaming job runs and does not apply to interactive workloads.

### Processor Architecture

An application runs on x86_64 by default. The [arm64 architecture](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/architecture.html) uses AWS Graviton processors and has a lower price for each vCPU and GB than x86_64. Before you choose arm64, confirm that third-party libraries and Python packages with compiled code are available for arm64. To change an existing application, stop it, update the architecture, and start it again.

The following command creates a Spark application on arm64 with a maximum capacity, auto-stop, and a concurrency limit.

```bash
aws emr-serverless create-application \
  --name orders-etl \
  --type SPARK \
  --release-label emr-7.14.0 \
  --architecture ARM64 \
  --maximum-capacity '{"cpu": "400vCPU", "memory": "3000GB", "disk": "2000GB"}' \
  --auto-stop-configuration '{"enabled": true, "idleTimeoutMinutes": 15}' \
  --scheduler-configuration '{"maxConcurrentRuns": 20, "queueTimeoutMinutes": 60}'
```

## Job Submission

A `spark-submit` command or an EMR step becomes a [`StartJobRun`](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/jobs-spark.html) request. The request names the application, the job runtime role, the script or JAR in Amazon S3, and the Spark parameters.

```bash
aws emr-serverless start-job-run \
  --application-id <application-id> \
  --execution-role-arn <job-runtime-role-arn> \
  --name orders-daily \
  --execution-timeout-minutes 120 \
  --retry-policy '{"maxAttempts": 2}' \
  --job-driver '{
    "sparkSubmit": {
      "entryPoint": "s3://amzn-s3-demo-bucket/jobs/orders_daily.py",
      "entryPointArguments": ["--run-date", "2026-12-01"],
      "sparkSubmitParameters": "--conf spark.driver.cores=4 --conf spark.driver.memory=14g --conf spark.executor.cores=4 --conf spark.executor.memory=27g --conf spark.dynamicAllocation.maxExecutors=50"
    }
  }' \
  --configuration-overrides '{
    "monitoringConfiguration": {
      "s3MonitoringConfiguration": {"logUri": "s3://amzn-s3-demo-logging-bucket/emr-serverless/"}
    }
  }'
```

The request returns a job run ID after EMR Serverless accepts the job. The job run then moves through the [job run states](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/job-states.html) SUBMITTED, PENDING, SCHEDULED, and RUNNING, and ends in SUCCESS, FAILED, or CANCELLED. It waits in QUEUED when the application is at its concurrency limit. An orchestrator reads the state with `GetJobRun` or receives it as an [Amazon EventBridge event](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/using-eventbridge.html).

The default API limit for `StartJobRun` is 1 request per second with a burst of 25 for each account and Region. An orchestrator that submits many jobs at once needs to retry throttled requests. Send the same client token on a retry so that the retry does not start a second job run.

### Spark Configuration

The following table lists [Spark defaults](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/jobs-spark.html) on EMR Serverless to compare with the settings on the source cluster.

| Property | Default on EMR Serverless |
|---|---|
| `spark.driver.cores` and `spark.executor.cores` | 4 |
| `spark.driver.memory` and `spark.executor.memory` | 14G for workers smaller than 32 vCPU |
| `spark.dynamicAllocation.enabled` | true |
| `spark.dynamicAllocation.initialExecutors` | 3 |
| `spark.dynamicAllocation.maxExecutors` | No limit on release 6.10.0 and higher, 100 on earlier releases |
| `spark.emr-serverless.driver.disk` and `spark.emr-serverless.executor.disk` | 20G |

- Set an upper bound on executors with `spark.dynamicAllocation.maxExecutors` or with the application's maximum capacity. On release 6.10.0 and higher a job has no executor limit of its own.
- Set driver and executor cores and memory in the `StartJobRun` request, either in `sparkSubmitParameters` or in the `spark-defaults` classification. EMR Serverless can provision workers before the script runs, so values set inside the script are read too late.
- Spark properties apply in this order, from highest to lowest priority: values that EMR Serverless sets when it creates the Spark session, `--conf` values in `sparkSubmitParameters`, the job's `configurationOverrides`, the application's `runtimeConfiguration`, the Amazon EMR defaults for the release, and the open source defaults.
- Starting with release `emr-7.14.0`, EMR Serverless merges the Spark properties that the application and the job set, and the job's value is used when both set the same property. On earlier releases, a classification such as `spark-defaults` that the job sends replaces the same classification on the application. Classifications that the job does not send still come from the application. The [default configuration](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/default-configs.html) page has an example.
- A [scaling profile](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/scaling-profiles.html) sets how fast a job adds and releases executors. The property `spark.emr-serverless.scalingProfile` takes `performance-optimized`, `balanced`, or `cost-optimized`. On `emr-spark-8.2.0` and higher a job uses `balanced` unless you set the property. On earlier releases a job uses the Apache Spark dynamic allocation defaults unless you set the property.
- When you submit a job with the AWS CLI or an SDK, set `spark.hadoop.hive.metastore.client.factory.class` as shown in the [Metastore](#metastore) section to use the AWS Glue Data Catalog.

### Hive Configuration

A [Hive job](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/jobs-hive.html) takes a query file in Amazon S3. Two properties in the `hive-site` classification are mandatory, and both are Amazon S3 locations.

| Property | Purpose |
|---|---|
| `hive.exec.scratchdir` | The location for temporary files that the job creates. |
| `hive.metastore.warehouse.dir` | The location of databases for managed tables. |

### Timeouts and Retries

- A job run times out after 12 hours by default. Set `executionTimeoutMinutes` on the job run to change the timeout. A value of 0 means that the job run does not time out, which is the setting for a streaming job.
- On release 7.1.0 and higher a job run can have a [retry policy](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/jobs-resiliency.html). A batch job is not retried by default, because `maxAttempts` defaults to 1. The maximum is 10. A retried batch job starts again from the beginning, so the job must be safe to run twice. A retry can run in a different Availability Zone.
- A streaming job is retried without a limit on the number of attempts and resumes from its checkpoint in Amazon S3. `maxFailedAttemptsPerHour` stops the retries after a set number of failures in one hour. The default is 5.
- On release 7.9.0 and higher, a cancel request can include a [grace period](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/job-cancellation-grace-period.html) for the job to clean up before it stops.

## Storage for Shuffle and Intermediate Data

Input and output data is in Amazon S3. Jobs that wrote intermediate or staging data to HDFS on the source cluster need to write it to Amazon S3. The following table lists the three options for shuffle and spill data.

| Option | Setting | Size | Storage billing |
|---|---|---|---|
| Standard disk | `spark.emr-serverless.executor.disk` | 20 GB to 200 GB for each worker | Billed above 20 GB for each worker |
| [Shuffle-optimized disk](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/jobs-shuffle-optimized-disks.html), on release 7.1.0 and higher | `spark.emr-serverless.executor.disk.type=shuffle_optimized` | Up to 2 TB for each worker | Billed for the full configured size |
| [Serverless storage](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/jobs-serverless-storage.html), on release 7.12 and higher | `spark.aws.serverlessStorage.enabled=true` | Up to 200 GB or 1 TB of intermediate data for each job run | No storage charge |

Serverless storage has the following limits.

- It is available for Spark jobs, in the Regions that the User Guide lists.
- The limit for intermediate data is 200 GB for each job run on `emr-7.12`, `emr-7.13`, and `emr-spark-8.0`. It is 1 TB on `emr-7.14` and higher, including `emr-spark-8.1`, except in the Regions that the User Guide lists with a 200 GB limit.
- The job run timeout must be 24 hours or less.
- It does not support streaming jobs, interactive workloads, or workers with 1 or 2 vCPU.
- Job runs that use it do not use pre-initialized workers.

## Metastore

The [AWS Glue Data Catalog](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/metastore-config.html) is the metastore that the User Guide recommends when the metastore must persist or be shared across applications, services, or accounts. It is the default for Hive applications and for Spark jobs that are submitted from EMR Studio. For a Spark job that is submitted with the AWS CLI or an SDK, add the following parameter.

```text
--conf spark.hadoop.hive.metastore.client.factory.class=com.amazonaws.glue.catalog.metastore.AWSGlueDataCatalogHiveClientFactory
```

A job can read a Data Catalog in another account. The same page describes the resource policy and the `spark.hadoop.hive.metastore.glue.catalogid` property for that case.

A job can also connect to an [external Hive metastore](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/external-metastore.html) on Amazon RDS or Amazon Aurora. This requires an application with VPC access and a security group rule that allows the connection to the database.

The [Data Catalog Migration](../data-catalog-migration/choosing-a-catalog-strategy.md) chapter describes the catalog options for an on-premises Hive metastore.

## Networking

Without a VPC configuration, a job can reach some AWS services in the same Region. The [considerations](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/considerations.html) page names Amazon S3, AWS Glue, AWS Lake Formation, Amazon CloudWatch Logs, AWS KMS, AWS Security Token Service, Amazon DynamoDB, and AWS Secrets Manager. A job that connects to a data store in a VPC, such as an Amazon RDS database or an Amazon Redshift cluster, or to a service outside AWS needs an application with [VPC access](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/vpc-access.html).

- Traffic is outbound only. EMR Serverless blocks inbound connections to workers.
- Choose subnets in more than one Availability Zone. The subnets set the Availability Zones that the application can use.
- Each worker uses one IP address in its subnet. The User Guide example is an application that scales to 4,000 vCPU with 4 vCPU workers. It needs up to 1,000 network interfaces, so each subnet needs a /22 mask or a larger address range.
- In a private subnet, add an Amazon S3 gateway endpoint. Without it, traffic to Amazon S3 goes through the NAT gateway and incurs NAT gateway charges.
- An application in a public subnet cannot use Lake Formation.
- EMR Serverless does not create, update, or start an application whose security groups have ports open to the public internet on 0.0.0.0/0 or ::/0.

## Security

**Job runtime role.** Each job run names an IAM role that the job uses to reach Amazon S3, the Data Catalog, and other services. Different job runs on one application can use different roles. The role trusts the service principal `emr-serverless.amazonaws.com`. Grant each role only the permissions that its job needs. The [job runtime roles](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/security-iam-runtime-role.html) page has sample policies, and the [getting started](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/getting-started.html) page has the trust policy.

**Lake Formation.** Set `spark.emr-serverless.lakeformation.enabled=true` in the application's `spark-defaults` classification to apply [Lake Formation](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/lake-formation-section.html) table, row, column, and cell permissions. That page lists the minimum release for each table format and operation. Read operations start at release 7.2.0 for Hive and Iceberg tables. Write operations on Hive, Iceberg, and Delta Lake tables start at release 7.12.0. A job on such an application runs a second driver, called the system driver, and incurs additional charges. Encryption between workers is on by default. RDDs, Spark streaming, custom data sources, and additional JARs for Spark extensions are among the features that are [not supported](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/emr-serverless-lf-enable-considerations.html) with fine-grained access control.

A job whose runtime role has full table permissions in Lake Formation can use [full table access](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/lake-formation-unfiltered-access.html), which does not have these limits. Full table access and fine-grained access control cannot run on the same application, so use an application that does not have the Lake Formation setting.

**Trusted identity propagation.** On release 7.8.0 and higher, EMR Serverless can pass the identity of a workforce user to Lake Formation, Amazon S3 Access Grants, and S3 table grants. The [simplified setup](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/emr-serverless-tip-simplified.html) covers Spark batch jobs, Apache Livy sessions, and Spark Connect sessions.

**Encryption.** EMR Serverless encrypts worker disks with service-owned keys by default, and you can supply a symmetric [AWS KMS customer managed key](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/disk-encryption-cmk.html). On release 6.15.0 and higher, `spark.ssl.internode.enabled=true` turns on [mutual TLS between workers](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/interworker-encryption.html). Logs in managed storage, Amazon S3, and CloudWatch can be [encrypted with your own KMS key](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/jobs-log-encryption.html).

**Secrets.** A configuration value can reference a secret in [AWS Secrets Manager](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/secrets-manager.html) with the `EMR.secret@` annotation. The User Guide example is the password of an external Hive metastore.

The [Authorization](../securing-resources/authorization.md) page of this guide describes Lake Formation and the other authorization mechanisms on Amazon EMR.

## Dependencies

EMR Serverless has no bootstrap actions. A job gets its libraries in one of the following ways.

| Method | Use | Notes |
|---|---|---|
| `--jars` and `--py-files` in `sparkSubmitParameters` | JARs and Python files | The files are in Amazon S3. |
| [Python virtual environment archive](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/using-python-libraries.html) | Python packages, including packages with compiled code | Build the archive with the Python version that the release uses and for the architecture of the application. The [Python version](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/using-python.html) page states Amazon Linux 2023 as the build environment for release 7.0.0 and higher, and Amazon Linux 2 for release 6.15.0 and lower. |
| [Custom image](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/application-custom-image.html) | Libraries and a runtime environment packaged in one container | Available from release 6.9.0. Start from the EMR Serverless base image for the same release, and store the image in an Amazon ECR repository in the same Region. On release 7.14.0, EMR Serverless rejects an image whose base image release does not match the release of the application. |
| [Java 17](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/using-java-runtime.html) | Jobs that need Java 17 | Available from release 6.11.0. |

When a job uses a custom image, billing starts when EMR Serverless begins to download the image.

## Cost

EMR Serverless bills for the vCPU, memory, and storage of each worker from the time the worker is ready until it stops. Billing is by the second with a 1-minute minimum. The [Amazon EMR pricing](https://aws.amazon.com/emr/pricing/) page lists the rates. The following settings control cost.

- **Upper bounds.** Set the application's maximum capacity and each job's `spark.dynamicAllocation.maxExecutors`.
- **Auto-stop.** Keep it on, in particular with pre-initialized capacity.
- **arm64.** The rates for arm64 are lower than for x86_64.
- **[Flex](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/jobs-flex-execution.html).** A Spark batch job run with `--flex-execution '{"enabled": true}'` runs its executors on spare capacity at a discounted rate that does not change with supply and demand. The driver runs on a Standard worker. The job run fails if no executor joins within 20 minutes, and EMR Serverless does not resubmit it on Standard. Flex does not support Hive, streaming, interactive workloads, or executors with 1 or 2 vCPU. Use it for jobs that can be rerun and that have no fixed completion time.
- **Scaling profiles.** The `balanced` and `cost-optimized` profiles request fewer executors than `performance-optimized`.
- **Dynamic allocation optimization.** The `dynamicAllocationOptimization` property in the `spark` classification aligns the rate of executor requests with the rate at which EMR Serverless creates and releases workers. The [User Guide](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/jobs-spark.html) states that it lowers cost for jobs with several stages.
- **Serverless storage.** Intermediate data has no storage charge.

The following settings attribute cost.

- [Job-level cost allocation](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/jobs-job-level-cost-allocation.html) is off by default. When you turn it on for an application, AWS Cost Explorer and the Cost and Usage Report can filter by job run ID and by job run tags.
- [Tags](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/tagging-resources.html) on an application do not propagate to its job runs. Tag each job run in the `StartJobRun` request.
- `GetJobRun` returns `billedResourceUtilization`, which is the vCPU, memory, and storage that were billed for the job run.

The [Cost Estimation and Optimization](../gathering-requirements/cost-estimation-and-optimization.md) page describes how to estimate Amazon EMR cost from on-premises cluster metrics for each deployment option.

## Logging and Monitoring

The following table lists where a job run's information is available.

| Information | Location | Notes |
|---|---|---|
| Driver and executor logs | [Managed storage, Amazon S3, or CloudWatch Logs](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/logging.html) | Managed storage is on by default and keeps logs for up to 30 days. Add Amazon S3 or CloudWatch to keep logs longer. By default only the driver's stdout and stderr go to CloudWatch. |
| Spark event logs | Managed storage or Amazon S3 | |
| Spark UI, Spark History Server, Hive Tez UI | EMR Studio console, or a URL requested with the AWS CLI | The User Guide suggests that you keep managed storage on, because the built-in UIs depend on it. |
| Application, job, and worker metrics | [CloudWatch](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/app-job-metrics.html), namespace `AWS/EMRServerless` | Sent every minute. Job runs that use Flex are counted in separate `*FlexJobs` metrics. |
| Apache Spark metrics | [Amazon Managed Service for Prometheus](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/monitor-with-prometheus.html) | Available from release 7.1.0. |
| Application and job run state changes | [Amazon EventBridge](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/using-eventbridge.html) | Use a rule to send failed job runs to a notification or a retry. |

## Interactive and Streaming Workloads

| Workload | Option | Minimum release |
|---|---|---|
| Notebooks | [EMR Studio](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/interactive-workloads.html) | 6.14.0 |
| Sessions from a client that uses the Livy REST API | [Apache Livy endpoint](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/interactive-workloads-livy-endpoints.html) | 6.14.0 |
| PySpark from an IDE or a self-managed notebook | [Spark Connect sessions](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/spark-connect.html) | 7.13.0 |
| Spark Structured Streaming | [Streaming job](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/jobs-streaming.html) with `--mode STREAMING` | 7.1.0 |

Streaming jobs read from Amazon Kinesis Data Streams, Amazon MSK, and self-managed Apache Kafka. Set `executionTimeoutMinutes` to 0 for a streaming job, and set a checkpoint location in Amazon S3 so that a retry resumes from the checkpoint.

## Orchestration

- **Apache Airflow and Amazon MWAA.** The Amazon provider package has [`EmrServerlessCreateApplicationOperator` and `EmrServerlessStartJobOperator`](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/using-airflow.html).
- **AWS Step Functions.** Step Functions has an [integration with EMR Serverless](https://docs.aws.amazon.com/step-functions/latest/dg/connect-emr-serverless.html). The Flex page states that the optimized integration does not support Flex and that the AWS SDK integration does.
- **Other schedulers.** Call `StartJobRun` from the AWS CLI or an SDK, and read the result with `GetJobRun` or an EventBridge rule.

## Migration Checklist

1. List the jobs by framework. Keep jobs that need HBase, Flink, Trino, or HDFS on EMR on EC2 or another service.
2. Move the data to Amazon S3 and the table definitions to the AWS Glue Data Catalog, or plan VPC access to an external Hive metastore.
3. Choose a release. If the Spark or Hive version changes, test the jobs on the new version.
4. Request an increase to `Max concurrent vCPUs per account` in the target Region for the peak concurrent vCPU of the workload.
5. Decide the applications by environment, team, and release. Set the maximum capacity, the architecture, and the concurrency settings for each one.
6. If jobs connect to resources in a VPC, choose subnets in more than one Availability Zone with enough IP addresses, and add an Amazon S3 gateway endpoint.
7. Create a job runtime role for each job or group of jobs, with the trust policy for `emr-serverless.amazonaws.com` and the minimum permissions.
8. Package dependencies as files in Amazon S3, a Python virtual environment archive, or a custom image.
9. Convert each `spark-submit` command or step to a `StartJobRun` request. Put driver and executor sizes in the request, and set `spark.dynamicAllocation.maxExecutors`, the timeout, and the retry policy.
10. Choose the log destinations, and add CloudWatch alarms and EventBridge rules for failed job runs.
11. Run each job on EMR Serverless beside the source cluster and compare the output, the run time, and `billedResourceUtilization`.
12. Turn on job-level cost allocation and tag job runs.
13. Point the orchestrator at EMR Serverless and retire the source jobs.

## Additional Resources

- [Amazon EMR Serverless User Guide](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/emr-serverless.html)
- [Getting started with Amazon EMR Serverless](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/getting-started.html)
- [Amazon EMR Serverless API Reference](https://docs.aws.amazon.com/emr-serverless/latest/APIReference/Welcome.html)
- [Other considerations](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/considerations.html), which lists the supported Regions
- [Amazon EMR pricing](https://aws.amazon.com/emr/pricing/)
- [EMR Serverless samples on GitHub](https://github.com/aws-samples/emr-serverless-samples)
- [Running Data Migration Workloads on AWS](../data-migration/emr-serverless-data-migration.md) in this guide
