## Database Certificate
In the environment configuration we initially deployed our database as an insecure cluster, but we'll want to use a secure cluster so we can insert connection management between the application components and our database using a tool called pgbouncer.

1) Create directories to hold our self-signed certificate ```mkdir -p certs``` and ```mkdir -p my-safe-directory```
1) Then run the cockroach commands to generate the certs.
```
cockroach cert create-ca --certs-dir=certs --ca-key=my-safe-directory/ca.key
cockroach cert create-node localhost 127.0.0.1 $(hostname) --certs-dir=certs --ca-key=my-safe-directory/ca.key
cockroach cert create-client root --certs-dir=certs --ca-key=my-safe-directory/ca.key
```

Copy the client certs into the default location for postgres on Mac
```
cp certs/client.root.crt ~/.postgresql/root.crt
cp certs/client.root.key ~/.postgresql/postgresql.key
```
Or on Windows
```
cp certs\client.root.crt $env:APPDATA\.postgresql\root.crt
cp certs\client.root.key $env:APPDATA\.postgresql\postgresql.key
```

Then restart your single node instance with the new certs.
```
cockroach start-single-node --certs-dir=./certs --store=./data
```

And create a new admin user for your cluster.  **Note**: with Windows PowerShell use two pairs of double quotes around me, i.e. ``` ""me"" ```
```
cockroach sql --certs-dir ./certs --url "postgresql://localhost:26257/defaultdb?sslmode=verify-full" -e """
CREATE ROLE "me" WITH LOGIN PASSWORD 'secret';
GRANT admin TO me;
"""
```
Now you can log into the cockroachdb console for your secure cluster using the credentials you provided above at https://localhost:8080/

## Database Configuration
To create the change feed in cockroachdb you'll need the connection string to your database, as well as an organization with a temporary license, which we'll provide for the workshop.  We'll store this information as variables in the terminal shell window.  On Mac variables are assigned like ```my_var="example"``` and on Windows we proceed the variable assignment with a $ symbol ```$my_var="example"```.
```
conn_str="postgresql://localhost:26257/defaultdb?sslmode=require&sslcert=certs%2Fclient.root.crt&sslkey=certs%2Fclient.root.key&sslrootcert=certs%2Fca.crt"
organization="Workshop"
license="willBeProvided"
```

Next we can configure our cluster to enable CDC using the variables provided above.
```
cockroach sql --url "$conn_str" -e """
SET CLUSTER SETTING cluster.organization = '$organization';
SET CLUSTER SETTING enterprise.license = '$license';
SET CLUSTER SETTING kv.rangefeed.enabled = true;
"""
```

Then we'll execute the sql to create a single credit card transaction table and other objects.  We'll preemptively split the ranges by UUID into 16 proportional buckets.  And also enable range feeds on the cluster to publish transaction data downstream to a storage bucket.
```
cockroach sql --certs-dir ./certs --url "postgresql://localhost:26257/defaultdb?sslmode=verify-full" -f transaction.sql
```

## Connection Pool
TBD