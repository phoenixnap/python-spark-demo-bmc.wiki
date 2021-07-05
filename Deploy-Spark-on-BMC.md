Once you have the `credentials.conf` and `server-settings.conf` files ready, execute the `bmc-spark.py` script with the following command:

```
python3 bmc-spark.py
```

## Script overview

The script contains download and installation instructions as well as the environment configuration needed to prepare the cluster for use.

Once the servers are deployed, the Python script will establish an SSH connection and install Spark on the servers along with JDK, Scala, and Git on all servers.

The first server to be provisioned is assigned the Spark Master node role. The other two servers will be added as worker nodes.

To set up the master and worker nodes, the `bmc-spark.py` script will automatically call three shell scripts: `all_hosts.sh`, `master_host.sh`, and `worker_host.sh`. 

## Accessing Spark

Upon successful execution, the script will generate a link which you will use to access the Spark cluster. 

![Apache Spark Dashboard](https://phoenixnap.com/kb/wp-content/uploads/2021/04/apache-spark-dashboard.png)

