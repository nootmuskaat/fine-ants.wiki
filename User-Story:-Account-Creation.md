# Account Creation

## The Story
"As a user, I want to quickly import my first set of transactions, so that I can see the breakdown of my expenditures"

## Step by Step Breakdown
After a user has gone through creating their profile, they will be greeted with an empty page and a large button that reads "Upload Your First Set of Transactions". 

Upon clicking the button a form will appear prompting them to upload their first transaction file. 

After selecting their file and clicking "Upload" the backend will process the file and attempt to determine how many separate accounts are included. 

The system will then show the user a list of all the accounts that have been detected. 

The system will ask the user to confirm the accounts detected, and if the accounts are not correct, the system will ask the user to clarify how many accounts should be created. 

Once the number of accounts has been confirmed the user will be prompted to fill out a form for each account, one by one, giving it a name and other important information. 

After providing information for the account the user will be prompted to create an import map. 

The system will show all the fields available for a transaction, e.g. name, date, amount and so on, and then allow the user to drag the detected columns from the file into the available transaction fields thereby creating an import map for the uploaded file of transactions.

Once the user has finished creating the import map, the system will prompt the user to create a name for the import map, most likely the name of the financial institution associated with the account. 

After naming the import map the user will click a button called "Save Import Map". 

If there are multiple accounts that need to be created the system will save the import map and display the account creation form for the next account that was detected. 

The user will repeat the previous steps until all accounts and import maps have been created. 

When the last import map has been created and saved, the system will display all the accounts and import maps created thus far and also display another large button that says "Import All Transactions". 

The system will process the uploaded file as instructed and save all transactions to the newly created account(s).

After processing the file the system will display the list of transactions on the page for the user. 

If multiple accounts were created, the first account page and its related transactions will be shown. 

The other accounts will be listed in the side bar.