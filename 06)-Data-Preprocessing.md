Guidance on how to use Snowflake for ML can be found in their [quick starts](https://quickstarts.snowflake.com/), namely this one on using [notebooks with python](https://quickstarts.snowflake.com/guide/intro_to_machine_learning_with_snowpark_ml_for_python/index.html?index=..%2F..index#0)

## Data Consolidation
First we need to upload the notebook we'll use to resolve our CDC data into a single table.
1. From the Snowflake Projects > Notebooks screen click the **+ Notebook** dropdown in the upper-righthand corner
1. Select the Import .ipynb file option
1. Then choose the snowflake-cdc-analysis.sql file in example-ml-flow folder of this repository

<img height="150" alt="image" src="https://github.com/user-attachments/assets/27f50726-ee91-41b3-a55b-05e56c4fd145" />
<img height="150" alt="image" src="https://github.com/user-attachments/assets/c84ac6eb-262d-4b69-967e-ed2cb464c8c9" />
<img height="150" alt="image" src="https://github.com/user-attachments/assets/b31777de-3fa7-4409-a285-61b671e8815c" />

Then click create and follow the instructions in the notebook.  At the end we'll have a new table in our snowflake database that represents all transactions resolved to the latest versions of any related entity data.

<img height="350" alt="image" src="https://github.com/user-attachments/assets/7f5b933a-a8f1-41f1-a6f2-8ccabdfab66f" />
<img height="350" alt="image" src="https://github.com/user-attachments/assets/460257ea-3bf2-4e46-a06d-56d67af7ec20" />

## Feature Engineering
TBD