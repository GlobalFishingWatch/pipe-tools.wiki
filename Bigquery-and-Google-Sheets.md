Helpful getting started for using data from google sheets directly in bigquery

https://cloud.google.com/blog/big-data/2017/09/how-to-crunch-your-business-data-from-sheets-in-bigquery

## Authentication Issues
Some lessons learned from setting up the following
  - Google sheet with some data
  - Bigquery external table that pulls from the google sheet
  - Query the table using `bq query "select * from [TABLE]"  from my local machine and from a gce instance


If you create a bigquery table that uses a google sheet as an external data source, you have to make sure that the account that wants to query the table has access to the underlying sheet.  When you are using the browser interface to Bigquery, this just works because you are using your personal credentials, but when you are authenticating using the command line `bq` tool, you need to do a little work.

In order to connect, you need:
  - Scopes to access bigquery
  - Permission to access and the underlying google sheet
  - Gdrive scope `https://www.googleapis.com/auth/drive`

The `bq` tools does *NOT* request GDRIVE scope using the default authentication mode, and the `--enable_gdrive` flag is ignored unless you also provide explicit authentication parameters like an explicit service account

Here is how I got it to work

### Bigquery external table
Create a bigquery table and point it to the the google sheet.  Test in the browser to make sure that you can query it there. 
Now try to query it from the command line, and you should get an error like this
```console
$ bq query "select mmsi from [PROJECT_ID:pipe_reference.test]"
Waiting on bqjob_r7fddd0ed9a41db82_0000016120f64fa0_1 ... (0s) Current status: DONE   
BigQuery error in query operation: Error processing job
'world-fishing-827:bqjob_r7fddd0ed9a41db82_0000016120f64fa0_1': Access Denied:
BigQuery BigQuery: No OAuth token with Google Drive scope was found.
```

### Service Account
Create a GCP service account that will be used to run the GCE instance.  Make sure to enable `Enable G Suite Domain-wide Delegation` for the service account, and enable the bigquery scopes.

### Google group for authentication
Create a google group and share read access to your google sheet with that group.
Add the service account email to the group

### Using the service account locally
There is probably a better way to do this, but here is how I got it to work
- create and download a p12 key for your service account
- run bq using the service account like this
```console
#!/bin/bash

QUERY="select mmsi from [PROJECT_ID:pipe_reference.test]"

bq query \
  --service_account=SERVICE_ACCOUNT@PROJECT_ID.iam.gserviceaccount.com \
  --service_account_credential_file=bq_credential \
  --service_account_private_key_file=PRIVATE_KEY.p12 \
  "${QUERY}"
```
You can also make it the default auth for all gcloud actions including `bq` with something like
```console
gcloud auth activate-service-account SERVICE_ACCOUNT@PROJET_ID.iam.gserviceaccount.com --key-file=PRIVATE_KEY.p12
```

### GCE instance 
For a GCE instance, set up the instance to use the service account described above, and then you need to add the gdrive scope to the instance.  You can do it like this

```console 
gcloud beta compute  instances set-scopes SERVERNAME \
  --scopes https://www.googleapis.com/auth/drive,https://www.googleapis.com/auth/cloud-platform
```

Then when you ssh in and run 
```console
bq query "select * from [TABLE]"
```
it should work

