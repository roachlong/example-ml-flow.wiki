## Local Storage Bucket
First we need to create a directory for our local storage bucket and configure the credentials for MinIO.  On **Mac** we can define the configuration with the following:
```
datadir=$(pwd)/data/minio
settings=$(pwd)/settings
bucket=transactions
username=minio
password=changeme
mkdir -p ${datadir}
mkdir -p ${settings}
cp minio-config.env ${settings}/.
sed -i "" "s/%USERNAME%/me/g" ${settings}/minio-config.env
sed -i "" "s/%PASSWORD%/secret/g" ${settings}/minio-config.env
```
And on **Windows** we can use:
```
$datadir=(Get-Location).Path + "\data\minio"
$settings=(Get-Location).Path + "\settings"
$bucket="transactions"
$username="minio"
$password="changeme"
mkdir -p ${datadir}
mkdir -p ${settings}
cp minio-config.env ${settings}\.
(Get-Content ${settings}\minio-config.env).Replace('%USERNAME%', ${username}) | Set-Content ${settings}\minio-config.env
(Get-Content ${settings}\minio-config.env).Replace('%PASSWORD%', ${password}) | Set-Content ${settings}\minio-config.env
```

Then we can start the MinIO service for our local storage bucket using docker.  For **Mac**:
```
docker run -dt \
    -p 9000:9000 -p 9001:9001 \
    -v ${datadir}:/mnt/data \
    -v ${settings}/minio-config.env:/etc/config.env \
    -e "MINIO_CONFIG_ENV_FILE=/etc/config.env" \
    --name "myminio" \
    minio/minio server --console-address ":9001"
```
Or for **Windows**:
```
docker run -dt `
    -p 9000:9000 -p 9001:9001 `
    -v ${datadir}:/mnt/data `
    -v ${settings}\minio-config.env:/etc/config.env `
    -e "MINIO_CONFIG_ENV_FILE=/etc/config.env" `
    --name "myminio" `
    minio/minio server --console-address ":9001"
```

The MinIO admin console can be accessed with the credentials you defined above.  Execute the commands below after confirming that MinIO is running at http://localhost:9001.
```
mc alias set myminio http://localhost:9000 ${username} ${password}
mc mb myminio/${bucket}
```

## Local Change Feed
Now we can connect our local CockroachDB database with our local MinIO storage bucket so that we can stream changes from our tables into CDC files into a managed filesystem.  We will be using the resolved component of our change feed to consolidate entity data across tables when we read the CDC files for analysis.  This timestamp guarantees referential consistency of our data when related tables are updated independently with isolated transactions.

If we want higher throughput for a high volume change feed then we should use larger durations for the resolved setting.  However, if we want lower latency then we should consider smaller durations for the resolved setting.  One point to note; change feed events are emitted at a rate determined by the minimum checkpoint frequency, which defaults to 30sec.  If we want our resolved setting to be less than 30sec then we'll need to change the minimum checkpoint frequency to be less than or equal to the resolved setting.

For the purposes of this workshop we will be generating credit card transactions for a small number of customers in rapid succession.  Therefore we'll set the resolved duration arbitrarily low in order to avoid consistency gaps with customer and merchant updates, but we'll also make it a multiple of the minimum checkpoint frequency to guarantee multiple files are written between resolutions.  We'll store these settings as variables in the terminal shell window.  On Mac variables are assigned like ```my_var="example"``` and on Windows we proceed the variable assignment with a $ symbol ```$my_var="example"```.
```
resolved=3
min_checkpoint_frequency=1
conn_str="postgresql://localhost:26257/defaultdb?sslmode=require&sslcert=certs%2Fclient.root.crt&sslkey=certs%2Fclient.root.key&sslrootcert=certs%2Fca.crt"
```

Then we can configure our cluster to enable CDC using the variables provided above.
```
cockroach sql --url "$conn_str" -e """
CREATE CHANGEFEED FOR TABLE address, city_loc, customer, merchant, transaction
INTO 's3://${bucket}?AWS_ACCESS_KEY_ID=${username}&AWS_SECRET_ACCESS_KEY=${password}&AWS_ENDPOINT=http://localhost:9000&AWS_REGION=us-east-1'
WITH
    diff,
    envelope='wrapped',
    format='json',
    initial_scan='no',
    mvcc_timestamp,
    resolved='${resolved}s',
    min_checkpoint_frequency='${min_checkpoint_frequency}s',
    updated
;
"""
```
