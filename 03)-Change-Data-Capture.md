## Local Storage Bucket
First we need to create a directory for our local storage bucket and configure the credentials for Minio.  On **Mac** we can define the configuration with the following:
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

Then we can start the Minio service for our local storage bucket using docker.  For **Mac**:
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

The Minio admin console can be accessed with the credentials you defined above.  Execute the commands below after confirming that Minio is running at http://localhost:9001.
```
mc alias set myminio http://localhost:9000 ${username} ${password}
mc mb myminio/${bucket}
```