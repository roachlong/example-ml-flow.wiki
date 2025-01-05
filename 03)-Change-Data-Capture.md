## Local Storage Bucket
First we need to create a directory for our local storage bucket and configure the credentials for Minio.  On Mac we can define the directory path as
```
datadir=$(pwd)/data/minio
mkdir -p ${datadir}
mkdir -p settings
cp minio-config.env settings/.
sed -i "" "s/%USERNAME%/me/g" settings/minio-config.env
sed -i "" "s/%PASSWORD%/secret/g" settings/minio-config.env
```
And on Windows we can use
```
$datadir=(Get-Location).Path + "\data\minio"
mkdir -p ${datadir}
mkdir -p settings
cp minio-config.env settings\.
(Get-Content settings\minio-config.env).Replace('%USERNAME%', 'me') | Set-Content settings\minio-config.env
(Get-Content settings\minio-config.env).Replace('%PASSWORD%', 'secret') | Set-Content settings\minio-config.env
```