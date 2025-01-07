Now that we can load the data into a storage bucket we'll continue with the next step to pull the data into Snowflake.  First we'll need to sign up for a trial enterprise account for AWS US West (Oregon) at https://signup.snowflake.com/?utm_cta=website-learn-snowflake-university_dlkw.  They will send an email to register your trial account.

## Register
<img height="250" alt="image" src="https://github.com/user-attachments/assets/0b2ae7c2-7bb7-4e5e-8f15-6c6c3a9449ed" />
<img height="250" alt="image" src="https://github.com/user-attachments/assets/9795fe03-4253-401b-8756-94a1d14b7b8a" />
<img height="250" alt="image" src="https://github.com/user-attachments/assets/ca6f61ea-2820-4388-83e4-fea1fbf0f486" />
<!--img height="250" alt="image" src="https://github.com/user-attachments/assets/e110b3fc-cb49-4010-8e50-786122a76ffc" />
<img height="250" alt="image" src="https://github.com/user-attachments/assets/95d1718d-78a7-4904-a692-5cb64c2ef122" /-->
<img height="250" alt="image" src="https://github.com/user-attachments/assets/3c52aaca-c489-419a-9729-c90e2584d107" />


## Activate
An email similar to the following from **Snowflake Computing** should arrive in your inbox.  Click the button to activate the trial account.

<img height="350" alt="image" src="https://github.com/user-attachments/assets/566fe620-16b1-41c1-b7a2-3a1b51c2a84e" />
<img height="350" alt="image" src="https://github.com/user-attachments/assets/d24adf5a-f1df-446c-99e2-740b03fd8e20" />

## Quick Start
After activating your account you should see a screen similar to below where you can select to start loading files from your local storage bucket, which will provide you with a quick start to upload local files.  **However**, we're not going to use the quick start, instead we will use a worksheet to setup our CDC stage and auto-ingest the files, **see the next section to continue**.

<img height="250" alt="image" src="https://github.com/user-attachments/assets/f276bfe8-6448-49fc-bccc-6344c89a428d" />
<img height="250" alt="image" src="https://github.com/user-attachments/assets/7892a780-c72f-48c2-8639-a375032d12e3" />

## Stage Data
First we need to upload the worksheet we'll use to configure our Snowflake objects.
1. From the Snowflake Projects > Worksheets screen click the ellipses in the upper-righthand corner 
1. Select the Create Worksheet from SQL File option
1. Then choose the snowflake-cdc-config.sql file in example-ml-flow folder of this repository
1. And select ACCOUNTADMIN and COMPUTE_WH from the context menu above the worksheet
<img height="100" alt="image" src="https://github.com/user-attachments/assets/f5ac920e-6a1f-47c0-b5c4-1033d7425f36" />
<img height="100" alt="Screenshot 2025-01-06 at 12 38 29 PM" src="https://github.com/user-attachments/assets/52397b8e-ff62-473e-bfb6-70f2b7ffcec5" />
<img height="100" alt="image" src="https://github.com/user-attachments/assets/007cc4ea-7688-41bb-90fd-ce5822837cf7" />
<img height="100" alt="image" src="https://github.com/user-attachments/assets/491758f3-207e-41c9-8fbc-01313bdba04d" />

Then execute the statements in the worksheet line by line
1. Create and use the payments database
1. Create cdc_stage, a named stage for local files
1. Then follow the steps to upload files to the stage

But first we need to use the [MinIO object browser](http://localhost:9001/browser/transactions) to download and extract CDC files from your transactions bucket.

<img height="150" alt="image" src="https://github.com/user-attachments/assets/defebf68-bb3f-43eb-a194-ef56da94c7d2" />
<img height="150" alt="image" src="https://github.com/user-attachments/assets/15ba608f-9129-497e-a313-0541f678f63d" />
<img height="150" alt="image" src="https://github.com/user-attachments/assets/5932d6f0-c8a4-4a00-9214-7b22f6df866b" />


Now we can navigate back to the CDC_STAGE in Snowflake and click the **+ Files** button in the upper-right hand corner.

<img height="100" alt="image" src="https://github.com/user-attachments/assets/26df6119-15e2-44dc-9e04-381fb76421df" />
<img height="100" alt="image" src="https://github.com/user-attachments/assets/40a36e33-36bf-460a-b5cb-44a5471554fd" />
<img height="100" alt="image" src="https://github.com/user-attachments/assets/8e056c9f-6447-447c-ac12-3ae8f21caa2b" />

Drag the extracted files from your Downloads folder into the stage dialog and upload the files.

<img height="250" alt="image" src="https://github.com/user-attachments/assets/7d7f470b-dd56-4aa1-a483-3c8497618bd2" />
<img height="250" alt="image" src="https://github.com/user-attachments/assets/4ea5df8b-b07c-4ad5-8f27-75ed169b9419" />

## Data Ingestion
Now we can continue with the investigation in the worksheet to explore the data stage, however, if you have more than a few thousand transaction records then running some of the queries in stage could take a very long time.  So we'll first ingest the data into a SQL table.
1. Create the cdc_data table to hold raw record data from our files
1. Create a pipe into cdc_data with a query from cdc_stage
1. Then refresh the pipe to start ingesting data into the table
1. And run a few queries to inspect the data
