# Account Creation

## The Story
"As a user, I want to quickly import my first set of transactions, so that I can see the breakdown of my expenditures"

## Step by Step Breakdown
After a user has gone through creating their profile, they will be greeted with an empty page and a large button that reads "Upload Your First Set of Transactions". 

Upon clicking the button a form will appear prompting them to upload their first transaction file. 

After selecting their file and clicking "Upload" the backend will process the file and will launch the user into the import mapping process. 

The system will walk through each expected field and ask the user to choose the related column(s) from the imported file. In certain cases like the account number, we may allow them to choose none and simply provide the information manually in the case that the data does not exist in the imported file.

Once the guided import mapping process has been completed the system will show a preview of the mapping and will ask the user to confirm. If something is wrong, the user can click on the incorrect column and they will be sent back into the guided process at that point. Then they can click confirm and it will send them back to the preview again to confirm.

The system will ask the user to confirm the account(s) details e.g. name, currency.

The system will process the uploaded file as instructed and save all transactions to the newly created account(s).

After processing the file the system will display the list of transactions on the page for the user. 

If multiple accounts were created, the first account page and its related transactions will be shown. 

The other accounts will be listed in the side bar.