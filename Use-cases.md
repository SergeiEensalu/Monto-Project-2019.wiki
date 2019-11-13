## UC-1 Adding an expense

**Primary actor** <br>
User

**Preconditions** <br>
User is logged in

**Main scenario**
1. User clicks on "Transactions" tab
2. User clicks on "-" button
3. User writes a title for expense
4. User selects the category type from a drop-down list
5. User selects the date from a calendar
6. User writes a sum for expense
7. User clicks on "Save" button
8. Committed expense is displayed in the table "Transaction list"

**Alternative scenarios**
* If user clicks on "Cancel" button instead of "Save" button, expense will not be saved, the user will be redirected to home page.
* If user clicks on the specific tab then user will be redirected to this specific tab.

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/issues?utf8=%E2%9C%93&q=label%3AUC-1+)

**Wireframes**

[Transactions](https://ibb.co/y4WqvzK), [Expense form](https://ibb.co/26qHFnt)


## UC-2 Logging in

**Primary actor** <br>
User

**Preconditions** <br>
Login page is displayed

**Main scenario**
1. User enters username
2. User enters password
3. User clicks on "Login" button
4. User is redirected to home page

**Alternative scenarios**
* If user enters wrong login credentials, notification message will appear that incorrect data has been entered, so the user will not be redirected to the home page.

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/labels/UC-2)

**Wireframes**

[Homepage](https://ibb.co/nfd1VNS), [Login](https://ibb.co/cNxSBh8)


## UC-3 Adding an income

**Primary actor** <br>
User

**Preconditions** <br>
User is logged in

**Main scenario**
1. User clicks on "Transactions" tab
2. User clicks on "-" button
3. User writes a title for income
4. User selects the category type from a drop-down list
5. User selects the date from a calendar
6. User writes a sum for income
7. User clicks on "Save" button
8. Committed income is displayed in the table "Income list"

**Alternative scenarios**
* If user clicks on "Cancel" button instead of "Save" button, income will not be saved, the user will be redirected to home page.
* If user clicks on specific tab then user will be redirected to this specific tab. 

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/issues?utf8=%E2%9C%93&q=label%3AUC-3)

**Wireframes**

[Transactions](https://ibb.co/y4WqvzK), [Income form](https://ibb.co/26qHFnt)


## UC-4 Viewing dashboard

**Primary actor** <br>
User

**Preconditions** <br>
User is logged in

**Main scenario**
1. User clicks on "Dashboard" tab
2. User sees different graphs based on his spendings and incomes
3. If user clicks on "Income" button in the "Dashboard" page then only graphs based on incomes are displayed.
4. If user clicks on "Expense" button in the "Dashboard" page then only graphs based on expenses are displayed.

**Alternative scenarios**
* If user clicks on specific tab then user will be redirected to this specific tab.

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/issues?utf8=%E2%9C%93&q=+label%3AUC-4+)

**Wireframes**

[Dashboard](https://ibb.co/nfd1VNS)


## UC-5 Monto registration

**Primary actor** <br>
User

**Preconditions** <br>
Monto landing page is displayed

**Main scenario**
1. User clicks on "Sign Up" tab
2. User enters email
3. User enters password two times
4. User clicks register
5. User is redirected to home page

**Alternative scenarios**
* If user enters already existing email, different passwords or password with length less than 8 then user will not be registered.

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/labels/UC-5)

**Wireframes**

[Landing page](https://ibb.co/svhy86h), [Register](https://ibb.co/W6QWRSD)


## UC-6 Editing an expense

**Primary actor** <br>
User

**Preconditions** <br>
User is logged in

**Main scenario**
1. User clicks on "Transactions" tab
2. User clicks on "Edit" button next to expense, the data of which he wants to change
3. A window opens showing the data of the selected expense
4. User edits expense data
5. User clicks on "Save" button
6. Edited expense is displayed in the table "Transactions list"

**Alternative scenarios**
* If user clicks on "Cancel" button instead of "Save" button, selected expense will not be saved, the user will again see a list of all expenses.

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/issues?utf8=%E2%9C%93&q=label%3AUC-6+)

**Wireframes**

[Transactions](https://ibb.co/y4WqvzK), [Edit](https://ibb.co/26qHFnt)


## UC-7 Deleting an expense

**Primary actor** <br>
User

**Preconditions** <br>
User is logged in

**Main scenario**
1. User clicks on "Transactions" tab
2. User clicks on "Delete" button next to expense, the data of which he wants to delete
3. Deleted expense is removed from the table "Transactions list"

**Alternative scenarios**
* Are absent.

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/issues?utf8=%E2%9C%93&q=label%3AUC-7+)

**Wireframes**

[Transactions](https://ibb.co/y4WqvzK)


## UC-8 Uploading bank statements

**Primary actor** <br>
User

**Preconditions** <br>
User is logged in

**Main scenario**
1. User clicks on "Upload file" tab
2. User clicks on "Choose File" button
3. File upload window opens
4. User selects CSV or XLS file
5. User clicks on "Open" button
6. Bank statements window appears with all transactions that were in the file
7. User notes which transaction relates to expenses and which to incomes
8. User clicks on "Save" button
9. Notification window appears with message "Bank statements are saved successfully."
10. Bank statements will be saved in database

**Alternative scenarios**
* If user selects file not in CSV or XLS format, then notification window appears with message "This file format is not supported.". No data will be saved in database.
* If user clicks on "Cancel" button instead of "Save" button, bank statements will not be saved, the user will again see a "File upload" page. No data will be saved in database.

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/issues?utf8=%E2%9C%93&q=label%3AUC-8+)


## UC-9 Editing an income

**Primary actor** <br>
User

**Preconditions** <br>
User is logged in

**Main scenario**
1. User clicks on "Transactions" tab
2. User clicks on "Edit" button next to income, the data of which he wants to change
3. A window opens showing the data of the selected income
4. User edits incomes data
5. User clicks on "Save" button
6. Edited income is displayed in the table "Transactions list"

**Alternative scenarios**
* If user clicks on "Cancel" button instead of "Save" button, selected income will not be saved, the user will again see a list of all incomes.

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/issues?utf8=%E2%9C%93&q=label%3AUC-9+)

**Wireframes**

[Transactions](https://ibb.co/y4WqvzK), [Edit](https://ibb.co/26qHFnt)


## UC-10 Deleting an income

**Primary actor** <br>
User

**Preconditions** <br>
User is logged in

**Main scenario**
1. User clicks on "Transactions" tab
2. User clicks on "Delete" button next to income, the data of which he wants to delete
3. Deleted income is removed from the table "Transactions list"

**Alternative scenarios**
* Are absent.

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/issues?utf8=%E2%9C%93&q=+label%3AUC-10+)

**Wireframes**

[Transactions](https://ibb.co/y4WqvzK)


## UC-11 Changing income categories

**Primary actor** <br>
User

**Preconditions** <br>
User is logged in

**Main scenario**
1. User clicks on "Transactions" tab.
2. User clicks on "+" or "-" button.
3. User clicks on "Edit" button next to categories dropdown list.
4. User decides to add new category "Sport", so he/she types into "Name" field "Sport".
5. User chooses "type" "Income" or "Income and expense".
6. User clicks "Save" button.
7. User sees new category "Sport" in dropdown list and decides to rename it to "Sports".
8. User clicks on "Edit" button next to categories dropdown list.
9. User types into "Name" field "Sports" and clicks "Save"
10. User sees updated category "Sports" in dropdown list and decides to delete, because sports is for losers.
11. User clicks on "Edit" button next to categories dropdown list.
12. User finds category "Sports" in the list of categories.
13. User clicks on "Delete" button next to the category.
14. Category "Sports" gets deleted and no longer appears in the list.

**Alternative scenarios**
* Are absent.

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/issues?utf8=%E2%9C%93&q=+label%3AUC-11+)

**Wireframes**

[Transactions](https://ibb.co/y4WqvzK), [Categories](https://ibb.co/gVR653s)


## UC-12 Registration via Facebook and Google

**Primary actor** <br>
User

**Preconditions** <br>
Monto landing page is displayed

**Main scenario**
1. User clicks on "Sign Up" tab
2. User clicks on "Sign up with Facebook" or "Sign up with Google"
3. User is redirected to Google/Facebook form.
4. ...
5. User is redirected to home page

**Alternative scenarios**
* If user enters already existing email, different passwords or password with length less than 8 then user will not be registered.

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/issues?utf8=%E2%9C%93&q=+label%3AUC-12+)

**Wireframes**

[Landing page](https://ibb.co/svhy86h), [Register](https://ibb.co/W6QWRSD)


## UC-13 Logging in with Facebook or Google

**Primary actor** <br>
User

**Preconditions** <br>
Login page is displayed

**Main scenario**
1. User clicks on "Login with Facebook" or "Login with Google" button.
2. User is redirected to Facebook or Google login form.
3. User enters Facebook or Google credentials.
4. User clicks "Login" button.
5. User is redirected to Monto home page.

**Alternative scenarios**
* If user enters wrong login credentials, notification message will appear that incorrect data has been entered, so the user will not be redirected to the home page.

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/issues?utf8=%E2%9C%93&q=+label%3AUC-13+)

**Wireframes**

[Login](https://ibb.co/cNxSBh8)


## UC-14 Adding an account (asset)

**Primary actor** <br>
User

**Preconditions** <br>
User is logged in

**Main scenario**
1. User clicks on "Transactions" tab.
2. User clicks on "+" or "-" button.
3. User clicks on "Edit" button next to accounts dropdown list.
4. User decides to add new account "Swedbank", so he/she types into "Name" field "Swedbank".
6. User types chooses "Personal" in "type" field, because this account is for personal transactions.
7. User clicks "Save" button.
8. User sees new account "Swedbank" in dropdown list.

**Alternative scenarios**
* Are absent.

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/issues?utf8=%E2%9C%93&q=+label%3AUC-14+)

**Wireframes**

[Transactions](https://ibb.co/y4WqvzK), [Accounts](https://ibb.co/6mm2N2y)


## UC-15 Adding transactions under different accounts

**Primary actor** <br>
User

**Preconditions** <br>
User is logged in, saved accounts "a" and "b"

**Main scenario**
1. User clicks on "Transactions" tab
2. User clicks on "+" button.
3. User writes a title for income
4. User selects the category type from a drop-down list
5. User selects the date from a calendar
6. User writes a sum for income
7. User chooses account "a" from accounts dropdown list.
8. User clicks on "Save" button
9. Committed income is displayed in the table "Transactions list" with account "a"
10. User clicks on "+" button.
11. User completes all the fields except account.
12. User chooses account "b" from accounts dropdown list.
13. User clicks on "Save" button
14. Committed income is displayed in the table "Transactions list" with account "b"

**Alternative scenarios**
* If user clicks on "Cancel" button instead of "Save" button, income will not be saved, the user will be redirected to home page.
* If user clicks on specific tab then user will be redirected to this specific tab. 

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/issues?utf8=%E2%9C%93&q=+label%3AUC-15+)

**Wireframes**

[Transactions](https://ibb.co/y4WqvzK), [Add transaction](https://ibb.co/26qHFnt)


## UC-16 Changing expense categories

**Primary actor** <br>
User

**Preconditions** <br>
User is logged in

**Main scenario**
1. User clicks on "Transactions" tab.
2. User clicks on "+" or "-" button.
3. User clicks on "Edit" button next to categories dropdown list.
4. User decides to add new category "Streaming", so he/she types into "Name" field "Streaming".
5. User chooses "type" "Expense" or "Income and expense".
6. User clicks "Save" button.
7. User sees new category "Streaming" in dropdown list and decides to rename it to "Netflix".
8. User clicks on "Edit" button next to categories dropdown list.
9. User types into "Name" field "Netflix" and clicks "Save"
10. User sees updated category "Netflix" in dropdown list and decides to delete, because Netflix is for losers.
11. User clicks on "Edit" button next to categories dropdown list.
12. User finds category "Netflix" in the list of categories.
13. User clicks on "Delete" button next to the category.
14. Category "Netflix" gets deleted and no longer appears in the list.

**Alternative scenarios**
* Are absent.

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/issues?utf8=%E2%9C%93&q=+label%3AUC-16+)

**Wireframes**

[Transactions](https://ibb.co/y4WqvzK), [Categories](https://ibb.co/gVR653s)


## UC-17 Checking statistics

**Primary actor** <br>
User

**Preconditions** <br>
User is logged in

**Main scenario**
1. User clicks on "Dashboard" tab.
2. User decides to check statistics for current month/.
3. User clicks "Filter" option and chooses "This month".
4. User sees income amount and expense amount for current month.
5. User also sees how much money was saved this month.
6. User scrolls down and sees average monthly saved money amount.
7. User scrolls down and sees average monthly expense amount.

**Alternative scenarios**
* Are absent.

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/issues?utf8=%E2%9C%93&q=+label%3AUC-17+)

**Wireframes**

[Dashboard](https://ibb.co/nfd1VNS)


## UC-18 Deleting an account (asset)

**Primary actor** <br>
User

**Preconditions** <br>
User is logged in, account "SEB" is created

**Main scenario**
1. User clicks on "Transactions" tab.
2. User clicks on "+" or "-" button.
3. User clicks on "Edit" button next to accounts dropdown list.
4. User decides to delete account "SEB", because he/se doesn't use it.
6. User clicks on "Delete" button next to "SEB" account.
7. User clicks on "Cancel" button.
8. Account "SEB" no longer appears in dropdown list.

**Alternative scenarios**
* Are absent.

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/issues?utf8=%E2%9C%93&q=+label%3AUC-18+)

**Wireframes**

[Transactions](https://ibb.co/y4WqvzK), [Accounts](https://ibb.co/6mm2N2y)



## UC-19 Change user password 

**Primary actor** <br>
User

**Preconditions** <br>
User is logged in

**Main scenario**
1. User clicks on "Settings" tab.
2. User clicks on "change password" button.
3. User writes a current password.
4. User writes a new password.
6. User writes a new password second time.
7. User clicks on "Change password" button.
8. Message "Password changed successfully." is displayed to the user.
9. User clicks on "Ok" button.

**Alternative scenarios**
* If user writes an incorrect current password and tries to save a new password then the message "Entered credentials are invalid." is displayed to the user. Password will not be changed.
* If user chooses a new password that is less than 8 characters long then message "Password must be at least 8 characters long" is displayed to the user. Password will not be changed.

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/issues?utf8=%E2%9C%93&q=+label%3AUC-19)


## UC-20 Delete user

**Primary actor** <br>
User

**Preconditions** <br>
User is logged in

**Main scenario**
1. User clicks on "Settings" tab.
2. User clicks on "Delete user" button.
3. User enters current password.
4. User clicks on "Delete" button.
6. User is deleted, message "User deleted successfully" is displayed.
7. User is logged out.

**Alternative scenarios**
* Are absent.

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/issues?utf8=%E2%9C%93&q=+label%3AUC-20)


## UC-21 recover password

**Primary actor** <br>
User

**Preconditions** <br>
User is logged out

**Main scenario**
1. User clicks on "Forgot password" tab.
2. User enters email address.
3. User check email and on the mail see the new automated generated password.
4. User copys this password and logs into the web application.

**Alternative scenarios**
* Are absent.

[Tasks](https://github.com/SergeiEensalu/Monto-Project-2019/issues?utf8=%E2%9C%93&q=+label%3AUC-21)

