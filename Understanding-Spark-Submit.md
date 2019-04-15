### What happens after submit a Spark application via spark-submit
Spark version: 2.2.0
<code>spark-2.2.0/core/src/main/scala/org/apache/spark/deploy/SparkSubmit.scala</code>


The submit process:

1. prepare the launch environment by setting up the appropriate class path, system properties, and application arguments for running the child main class based on the cluster manager and the deploy mode.

<code> --sparkProperties </code>

<code> --packages </code>
Mavin coordinates

<code> --files </code>
upload a custom log4j.properties using spark-submit, by adding it to the --files list of files to be uploaded with the application.

2. use the launch environment to invoice the main method of the child main class.
