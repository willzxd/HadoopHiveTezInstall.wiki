
    Installing Hive

    Running Hive

        Thrift application -> Hive Thrift Client -> Hive server -> Driver -> (Metastore -> Metastore database) && (FileSystem -> Hadoop cluster) && (Execution Engine -> Hadoop cluster)

        JDBC driver -> Hive JDBC Driver -> ...

        ODBC driver -> HIVE ODBC Driver -> ...

        cli (default)

        hiveserver2

        beeline

        hwi: Hive Web Interface

        jar

        Metastore

        running in a standalone (remote) process, setting listening port (default 9083)

        % $HIVE_HOME/bin/hive

        set HIVE_CONF_DIR

        configuring hive-site.xml (cp from hive-default.xml)

        SET command > -hiveconf option > hive-site.xml, hdfs-site.xml, mapred-site.xml, yarn-site.xml > Hive defaults and Hadoop defaults.

        setting execution engines: hive.execution.engine=tez/mr

        setting logging dir: hive.log.dir='/tmp/${user.name}'

        Configuration

        Shell

        Services 
        Relationship between Hive clients and Hiveserver2

    Metastore

        javax.jdo.option.ConnectionURL='jdbc:mysql://localhost:3306/hive?createDatabaseIfNotExist=true'

        javax.jdo.option.ConnectionDriverName=com.mysql.jdbc.Driver

        javax.jdo.option.ConnectionUserName
        javax.jdo.option.ConnectionPassword
        put JDBC driver JAR file on Hive's classpath

        Embedded metastore / Local metastore / Remote metastore (see 3.6)

        Using MysSQL to store the metadata

    Comparison with Traditional Databases

        Cloudera Impala

        Hortonworks Hive on Tez

        Spark SQL

        Presto

        Apache Drill

        support INSERT INTO TABLES / UPDATE / DELETE

        Changes are stored in small delta files. They are periodically merged into base table files by MR jobs that are run in the background by the metastore.

        support table- and partition-level locking

        speed up using indexes. Two indexes types: compact (store HDFS block numbers of each value) and bitmap (use compressed bitsets to store rows that a particular value appears in, they are usually appropriate for low-cardinality columns such as gender or country)

        Hive is schema-on-read

        Schema on Read vs Schema on Write

        Updates, Transactions, and Indexes

        SQL-on-Hadoop Alternatives

    HiveQL
        high-level comparison of SQL and HiveQL
        Data Types
            Primitive: numeric, Boolean, string, timestamp
            Complex type: ARRAY, MAP, STRUCT, UNION
        Operators and Functions
            relational operators / arithmetic operators / logical operators
            built-in fuctions: mathematical / statistical / string / date / conditional /aggregate fuctions, and functions for XML (xpath function) and JSON
            in shell, typing SHOW FUNCTIONS
            in shell, typing DESCRIBLE FUNCTION length; will return the usage of function length.
            Any numeric type can be implicitly converted to a wider type, or to a text type.
            All the text types can be implicitly converted to another text type, also can be converted to DOUBLE or DECIMAL.
            BOOLEAN types cannot be converted to any other type.
            TIMESTAMP and DATE can be implicitly converted to a text type.
            using CAST. e.g. CAST('1' AS INT). If fails, returns NULL. e.g. CAST('X' AS INT).

    Tables
        Managed Tables and External Tables
            create a table in hive and moving the data into its warehouse dir. When DROP the table, metadata and its data is deleted.
            create an external table with EXTERNAL keyword and referring the data outside its warehouse dir . When DROP the table, only metadata is deleted.
            if you only use HIVE, use managed tables. If you use Hive and other tools on the same dataset, use external tables.

        Partitions and Bucket
            Hive organizes tables into partitions. Tables or partitions may be subdivided into buckets. The purpose is making query more efficiently.
            using partition by using keyword: PARTITIONED BY
            two reasons of using bucket: 1. query efficiency; 2 sampling efficiency
            using bucket by using keyword: CLUSTERED BY (id) INTO n BUCKETS
            bucket feature can be used in the map-side join.
                the number of buckets of two tables are the same or multiples of each other.
                SORTED BY(id ASC)
            To use bucketing, hive.enforce.bucketing=true
            sampling the table using the TABLESAMPLE(BUCKET 1 OUT OF 4 ON id)
        Storage Formats
            Two dimensions: the row format and the file format. The row formate dictates how rows and the fields in a particular row are stored. The file format dictates the container format for fields in a row.
            default storage format: Delimited text. default row delimiter is Ctrl-A. The default collection item (i.e. ARRAY or STRUCT, or in key-value pares in a MAP) delimiter is Ctrl-B. The default map key delimiter is a Ctrl-C, used to delimit the key and value in a MAP. Rows in a table a re delimited by a newline character. Nested types and the level of the nesting determines the delimiter
            hive.default.fileformat
            SerDe: https://cwiki.apache.org/confluence/display/Hive/SerDe
            Using  binary storage format: sequence files, Avro datafiles, Parquet files, RCFiles, and ORCFiles
                row-oriented: Avro and sequence
                    when queries access only a small number of columns
                    general, splittable, compressible

                column-oriented: Parquet, RCFile, ORCFile
                    when queries access a large number of columns of a single row
            Using a custom SerDe
            Storage handlers
        Importing Data
            LOAD DATA
            CTAS: CREATE TABLE ... AS SELECT.
            INSERT OVERWRITE TABLE / INSERT INTO TABLE
            Multitable insert: Put FROM clause first
        Altering Tables: updating metadata
            ALTER TABLE source RENAME TO target; rename a table
            ALTER TABLE target ADD COLUMNS (col3 STRING); add a column
            More reference: https://cwiki.apache.org/confluence/display/Hive/LanguageManual+DDL

        Dropping Tables
            DROP TABLE
            TRUNCATE TABLE my_table; delete all the data but keep the table definition, only works for managed tables.
            CREATE TABLE new_table LIKE existing_table;

    Querying Data
        Sorting and Aggregating
            ORDER BY
            SORT BY
            DISTRIBUTE BY
            CLUSTER BY: combination of SORT BY and DISTRIBUTE BY
        MR Scripts
            ADD FILE to register the script with Hive
            TRANSFORM
            MAP
            REDUCE
        Joins
            inner joins: JOIN...ON
            outer joins: table_1 LEFT OUTER JOIN table_2 ON... / ... RIGHT OUTER JOIN ... ON ... / ... FULL OUTER JOIN ... ON ...
            semi joins
            map joins
                If one talbe small enough to fit in memory
                can take advantage of bucketed tables. SET hive.optimize.bucketmapjoin=true;
        Subqueries
        only allowed in the FROM clause of a SELECT statement, or in the WHERE clause in certain cases
        Views (read only)
        CREATE VIEW new_view AS SELECT ...
    User-Defined Functions
        UDF: operate on a single roo and produces a sigle row
        UDAF: multiple input rows and creates a single output row
        UDTF: a single input row and multiple output rows - a table
        LATERAL VIEW: http://bit.ly/lateral_view
        Write a UDF
            at least one evaluate() method
            mvn package the cmpiled Java class in a JAR file
            CREATE FUCTION ... AS '... ' USING JAR '...'
            DROP FUCTION
            CREATE TEMPORARY FUNCTION
            set auxiliary JAR files path
                hive --auxpath /path/to/hive-examples.jar
                set HIVE_AUX_JARS_PATH environment variable
        Write a UDAF
            extends UDAF class
            one or more nested class implementing org.apache.hadoop.hive.ql.exec.UDAFEvaluator
            five methods
                init(): initializes the evaluator and resets its internal state.
                iterate(): called every time there is a new value to be aggregated
                terminatePartial(): called when Hive wants a result for the partial aggregation
                merge(): called when Hive decides to combine one partial aggregation with another
                terminate(): called when the final result of the aggregation is needed.
            a more complex UDAF: find mean of the collection of double values

    Further Reading
    Programming Hive by Edward Capriolo 