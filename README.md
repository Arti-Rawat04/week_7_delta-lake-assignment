This project demonstrates incremental data processing using Delta Lake. First, a master customer dataset is loaded into a Delta table after handling missing values and removing duplicate records. A second dataset representing incremental changes is then created. Using Delta Lake's MERGE operation, existing customer records are updated while new customer records are inserted. Finally, validation checks are performed to verify row counts, ensure there are no duplicate customer IDs, and display the final dataset.

Objective: Incremental data processing using Delta Lake.
Tools Used: Python, PySpark, Delta Lake, Jupyter Notebook.
Steps Performed: Load data, clean data, create Delta table, simulate incremental data, perform MERGE, validate results.
Output: Final merged Delta table with updated and inserted records.