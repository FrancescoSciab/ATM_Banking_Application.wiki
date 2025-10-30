Welcome to the ATM_Banking_Application wiki!

**Steps for withdrawal of cash**<br/>
Insert card<br/>
Check if card is in the database<br/>
Enter pin<br/>
Validate pin against card (using Encrypted class if we get that far)<br/>
Retrieve account<br/>
Offer options to user, user selects Withdraw - possibly restrict if certain cashboxes are empty, example if ATM normally holds 20's and 50's and there are no 20's left then only allow multiples of 50 to be withdrawn<br/>
Check if the user account is >= amount, check if value can be made up from what's in the cashboxes using canPayFromBoxes(amount). Return to withdrawal amount screen if its not possible.<br/>
Enter transaction in the database<br/>
Remove from users account using increaseBalance(-amount)<br/>
Remove from cashboxes using payFromBoxes(amount)<br/>
Eject card, return to terminal default screen<br/>

**Steps for lodging cash**<br/>
Insert card<br/>
Check if card is in the database<br/>
Enter pin<br/>
Validate pin against card (using Encrypted class if we get that far)<br/>
Retrieve account<br/>
Offer options to user, user selects Lodge Cash<br/>
Enter amount<br/>
Enter transaction in the database<br/>
Add to users account using increaseBalance(amount)<br/>
Add to stacker using cashInserted(value)<br/>
Eject card, return to terminal default screen<br/>
