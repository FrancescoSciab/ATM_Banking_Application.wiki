### Class API

**Importing:**<br/>
add "from API import API" to your file<br/>

**Initialising:**<br/>
a = API()<br/>
Check if the API == None to ensure that the connection was properly established<br/>

**Methods to be called directly from the API object:**<br/>
getAccountHolders(@id)<br/>
- leaving @id blank will return all Account Holders, setting a value will retrieve only the account holder with the matching "id" from table "accountHolder"<br/>
- return type is a list of type AccountHolder<br/>
<br/>
getAccountByID(@id)<br/>
- leaving @id blank will return all Accounts, setting a value will retrieve only the account with the matching "accountID" from table "accounts"<br/>
- return type is a list of type Account<br/>
<br/>
getAccountByHolderID(@id)<br/>
- leaving @id blank will return all Accounts, setting a value will retrieve only the account with the matching "accountHolderID" from table "accounts"<br/>
- return type is a list of type Account<br/>
<br/>
getATMCards(@id)<br/>
- leaving @id blank will return all ATM Cards, setting a value will retrieve only the card with the matching "cardNumber" from table "atmCards"<br/>
- return type is a list of type ATMCard<br/>
<br/>

**Methods that are called from the individual classes:**<br/>
setPin(@cardNumber,@newPin)<br/>
- returns true if the pin was successfully updated on the server, or false if it wasn't<br/>
<br/>
increaseFailedTries(@cardNumber,@failedTries)<br/>
- returns true if the number of failed tries was successfully updated on the server, or false if it wasn't<br/>
<br/>
resetFailedTries(@cardNumber)<br/>
- returns true if the number of failed tries was successfully reset to 0 on the server, or false if it wasn't<br/>
<br/>
increaseBalance(@accountID,@amount)<br/>
- returns true if the balance of the account on the server if modified by the amount selected, or false if it wasn't<br/>