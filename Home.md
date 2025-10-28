Welcome to the ATM_Banking_Application wiki!

**Steps for withdrawal of cash**
Insert card
Check if card is in the database
Enter pin
Validate pin against card (using Encrypted class if we get that far)
Retrieve account
Offer options to user, user selects Withdraw - possibly restrict if certain cashboxes are empty, example if ATM normally holds 20's and 50's and there are no 20's left then only allow multiples of 50 to be withdrawn
Check if the user account is >= amount, check if value can be made up from what's in the cashboxes using canPayFromBoxes(amount). Return to withdrawal amount screen if its not possible.
Enter transaction in the database
Remove from users account using increaseBalance(-amount)
Remove from cashboxes using payFromBoxes(amount)
Eject card, return to terminal default screen

**Steps for lodging cash**
Insert card
Check if card is in the database
Enter pin
Validate pin against card (using Encrypted class if we get that far)
Retrieve account
Offer options to user, user selects Lodge Cash
Enter amount
Enter transaction in the database
Add to users account using increaseBalance(amount)
Add to stacker using cashInserted(value)
Eject card, return to terminal default screen
