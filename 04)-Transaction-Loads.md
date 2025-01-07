We'll use the dbworkload utility with a custom Python script to simulate credit card transaction loads.  We can run the transaction load simulator as many times as we want to generate multiple data batches, but below describes how to execute the simulation for a constant stream of credit card transactions over a given duration.  As the simulation runs we will see change data files appear in our local storage bucket according to the minimum checkpoint frequency along with files for our configured resolved timestamp duration.

## DB Workload Configuration
The number of connections we want to use during the simulation is a function of the number of database nodes and the number of vCPUs per node.  Below assumes a dual core processor running a single node instance for the workshop.  We'll store the configuration as variables in the terminal shell window.  On Mac variables are assigned like ```my_var="example"``` and on Windows we proceed the variable assignment with a $ symbol ```$my_var="example"```.
```
nodes=1
vCPUs_per_node=2
num_connections=$(( ${nodes} * ${vCPUs_per_node} * 4 ))
conn_str="postgresql://root@localhost:26257/defaultdb?sslmode=require&sslcert=certs%2Fclient.root.crt&sslkey=certs%2Fclient.root.key&sslrootcert=certs%2Fca.crt"
```

The process will execute a number of iterations based on the duration of the simulation, which is the total number of minutes you want credit card transactions to be generated.  Each iteration will simulate transactions for a set number of customers over a set number of days, each having a minimum of 10 according to the Sparkov data generation.  We also included an update frequency for the percentage of transactions that should include a change to customer and/or merchant data.  Finally, transactions are batched together in a multi-value insert statement to increase throughput to the database, which is controlled by the batch size parameter.
```
duration=10
customers=256
days=10
update_freq=10
batch_size=128
```

## DB Workload Execution
Now we can execute the simulation using the above configuration.  But we also need to let the dbworkload utility know where the Sparkov data generation tool is located and where generated data should be temporarily stored before it is loaded to the database.  On **Mac** we can define the execute the following commands:
```
generator_location=$(pwd)/Sparkov_Data_Generation
data_folder=$(pwd)/data/generated
dbworkload run -w transactionmac.py -c ${num_connections} --uri "$conn_str" -d $(( ${duration} * 60 )) \
    --args "{
        \"customers\": ${customers},
        \"days\": ${days},
        \"update_freq\": ${update_freq},
        \"batch_size\": ${batch_size},
        \"generator_location\": \"${generator_location}\",
        \"data_folder\": \"${data_folder}\"
    }"
```
And on **Windows** we can use:
```
$generator_location=(Get-Location).Path + "\Sparkov_Data_Generation"
$data_folder=(Get-Location).Path + "\data\generated"
dbworkload run -w transactionwin.py -c ${num_connections} --uri "$conn_str" -d $(( ${duration} * 60 )) `
    --args "{
        ""customers"": ${customers},
        ""days"": ${days},
        ""update_freq"": ${update_freq},
        ""batch_size"": ${batch_size},
        ""generator_location"": ""${generator_location}"",
        ""data_folder"": ""${data_folder}""
    }"
```

Once you've finished executing the workload and the CDC data files are available in MinIO you may want to pause the job to avoid generating arbitrary RESOLVED files every second.  Look in https://localhost:8080/#/jobs?type=5 to find the job id for your change feed, i.e. 1035550059781554177
```
cockroach sql --url "$conn_str" -e "pause job 1035550059781554177;"
```
And then you can resume the change feed if you want to simulate another batch of transactions.
```
cockroach sql --url "$conn_str" -e "resume job 1035550059781554177;"
```