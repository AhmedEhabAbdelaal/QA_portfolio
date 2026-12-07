
# Login 
* Priority determination:
    1. The impact of this feature if it breaks. 
    2. The probability of this feature to be used by the user or the system? (likelihood and frequency)

| ID | Title | Steps | Expected | Priority | Technique |
|---|---|---|---|---|---|
|TC-01|Valid login|1. Open https://www.saucedemo.com<br> 2. Enter username<br>3. enter password<br>4. click login|Products page opens|High|Decision Table|
|TC-02|Login with empty username|open the site and leave username empty then click login|error message "Epic sadface: Username is required"|Low|Decision Table|
|TC-03|Login with empty password|1. enter username<br>2. click login|error message saying empty password|Low|Decision table|
|TC-04|invalid user|1. enter invalid username<br>2. enter invalid password<br>3. click login|error message saying no user match |High|EP (Unknown user)|
|TC-05|entering Wrong password|1. enter correct username<br>2. enter wrong password<br>3. click login|error message saying no user match or wrong password|High|Decision table|
|TC-10|Locked-out user|enter the credentials of the locked out user provided by saucedemo|error message saying that this user is locked out|Medium|Decision table|


# Cart
* Login as standard_user

| ID | Title | Steps | Expected | Priority | Technique |
|---|---|---|---|---|---|
|TC-06|Adding item to cart|after login, 1. choose an item from the product list<br>2. click on the cart icon|the item is shown in the cart menu|High|State Transition|
|TC-07|Checkout with empty cart is refused|login, add one item, remove it, open the cart, click Checkout|checkout is refused|High|BVA|
|TC-08|Allowed items in cart|add 4 specific products|the exact items must be shown in the cart and the total number is shown as number on the cart symbol|Medium|EP|
|TC-09|going from cart to products list|click continue shopping from your cart window|go back to products list while holding the items in cart|Medium|State transition|
