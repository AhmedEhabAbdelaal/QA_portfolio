
# Login 
* Priority determination:
    1. The impact of this feature if it breaks. 
    2. The probability of this feature to be used by the user or the system? (likelihood and frequency)

| ID | Title | Steps | Expected | Priority | Technique |
|---|---|---|---|---|---|
|TC-01|Valid login|1. Open https://www.saucedemo.com<br> 2. Enter username`standard_user`<br>3. enter password`secret_sauce`<br>4. click login|Products page opens|High|Decision Table|
|TC-02|Login with empty username|open the site and leave username empty then click login|error message "Epic sadface: Username is required"|Low|Decision Table|
|TC-03|Login with empty password|1. enter username`standard_user`<br>2. click login|Epic sadface: Password is required
|Low|Decision table|
|TC-04|invalid user|1. enter invalid username`osama`<br>2. enter invalid password`Msaes@#$`<br>3. click login|Epic sadface: Username and password do not match any user in this service |High|EP (Unknown user)|
|TC-05|entering Wrong password|1. enter correct username`standard_user`<br>2. enter wrong password`masd#@$`<br>3. click login|Epic sadface: Username and password do not match any user in this service|High|Decision table|
|TC-10|Locked-out user|enter the credentials of the locked out user provided by saucedemo username`locked_out_user`, password`secret_sauce`|Epic sadface: Sorry, this user has been locked out.|Medium|Decision table|


# Cart
* Login as standard_user

| ID | Title | Steps | Expected | Priority | Technique |
|---|---|---|---|---|---|
|TC-06|Adding item to cart|after login, 1. choose an item from the product list<br>2. click on the cart icon|the item is shown in the cart menu|High|State Transition|
|TC-07|Checkout with empty cart is refused|login, add one item, remove it, open the cart, click Checkout|checkout is refused`(assumption)`|High|BVA|
|TC-08|Allowed items in cart|add any 4 products|the exact items must be shown in the cart and the total number is shown as number on the cart symbol|Medium|EP|
|TC-09|going from cart to products list|login and add a product click continue shopping from your cart window|go back to products list while holding the items in cart|Medium|State transition|


# Checkout
* Login as standard_user
- assumptions:
    1. first name accepts letters only
    2. last name accepts letters only
    3. postal code accept numbers only

| ID | Title | Steps | Expected | Priority | Technique |
|----|----|----|----|----|---|
|TC-11|First name empty|1. login as standard_user<br>2. choose any product from products list<br>3. Click on the cart button<br> 4. Click checkout button<br>5. Leave first name empty<br>6. Click continue|Error message "Error: First Name is required"|Medium|Decision Table|
|TC-12|Last name empty|1. login as standard_user<br>2. choose any product from products list<br>3. Click on the cart button<br> 4. Click checkout button<br>5. enter first name`Ali`<br>6. leave last name empty<br>7. Click continue|Error message "Error: Last Name is required"|Medium|Decision table|
|TC-13|Postal Code empty|1. login as standard_user<br>2. choose any product from products list<br>3. Click on the cart button<br> 4. Click checkout button<br>5. enter first name`Ali`<br>6. enter last name `ahmed`<br>7. Leave Postal code empty<br>8. click continue |Error message "Error: Postal Code is required"|Medium|Decision table|
|TC-14|transition from Checkout:information to Checkout:Overview|1. login as standard_user<br>2. choose any product from products list<br>3. Click on the cart button<br> 4. Click checkout button<br>5. enter first name`Ali`<br>6. enter last name`ahmed`<br>7. enter Postal code`1234`<br>8. click continue|Checkout:Overview Page loads successfully|High|State transition|
|TC-15|First name numbers only input|1. login as standard_user<br>2. choose any product from products list<br>3. Click on the cart button<br> 4. Click checkout button<br>5. enter first name in numbers only`1234`, Last name `Ahmed`, Postal code`113411`<br>6. Click continue|A validation error is shown (text not specified) and the user stays on the "Your Information" page.|Medium|EP|
|TC-16|First name special chars only input|1. login as standard_user<br>2. choose any product from products list<br>3. Click on the cart button<br> 4. Click checkout button<br>5. enter first name in special chars only`!@$%`, Last name`Ahmed`, Postal code`11311`<br>6. Click continue|A validation error is shown (text not specified) and the user stays on the "Your Information" page.|Medium|EP|
|TC-17|Last name numbers only input|1. login as standard_user<br>2. choose any product from products list<br>3. Click on the cart button<br> 4. Click checkout button<br>5. enter first name`Ali`<br>6. enter last name in numbers only`1234`, Postal code `11311`<br>7. Click continue|A validation error is shown (text not specified) and the user stays on the "Your Information" page.|Medium|EP|
|TC-18|Last name special chars only input|1. login as standard_user<br>2. choose any product from products list<br>3. Click on the cart button<br> 4. Click checkout button<br>5. enter first name`Ali`<br>6. enter last name in special chars only`!@#$`, Postal Code`11311`<br>7. Click continue|A validation error is shown (text not specified) and the user stays on the "Your Information" page.|Medium|EP|
|TC-19|Postal code special chars only input|1. login as standard_user<br>2. choose any product from products list<br>3. Click on the cart button<br> 4. Click checkout button<br>5. enter first name`Ali`<br>6. enter last name `Ahmed`<br>7. Enter postal code in special chars only`!@#$`<br>8. Click continue|A validation error is shown (text not specified) and the user stays on the "Your Information" page.|Medium|EP|
|TC-20|Postal code letters only input|1. login as standard_user<br>2. choose any product from products list<br>3. Click on the cart button<br> 4. Click checkout button<br>5. enter first name `Ali`<br>6. enter last name`Ahmed`<br>7. Enter postal code in letters only`abcd`<br>8. Click continue|A validation error is shown (text not specified) and the user stays on the "Your Information" page.|Medium|EP|
| TC-21 | Re-enter checkout info after returning from the overview page | 1. Log in as `standard_user`<br>2. Add one product and open the cart<br>3. Click Checkout<br>4. Enter first name `John`, last name `Smith`, postal code `12345` and click Continue (the Overview page opens)<br>5. Go back to the "Your Information" page using the browser's back button<br>6. Enter the same details again and click Continue | The Overview page opens again. The user stays logged in. | High | State transition |
|TC-22|Canceling the order from Checkout:overview page using cancel button|1. Log in as `standard_user`<br>2. Add one product and open the cart<br>3. Click Checkout<br>4. Enter first name `John`, last name `Smith`, postal code `12345` and click Continue (the Overview page opens)<br>5. Click the cancel button|Go back to products list page|Medium|State transition|
|TC-23|Going from Checkout: Your Information page to your cart page after clicking the cart button|1. login as standard_user<br>2. choose any product from products list<br>3. Click on the cart button<br> 4. Click checkout button<br>5. Click on the cart button again|your cart page loads|Medium|State transition|
|TC-24|Going from Checkout: Your Information page to your cart page after clicking the browser's back button|1. login as standard_user<br>2. choose any product from products list<br>3. Click on the cart button<br> 4. Click checkout button<br>5. Click on the browser's back button|your cart page loads|High|State transition|
|TC-25|Cancel button usage from the Checkout: Your information page|1. login as standard_user<br>2. choose any product from products list<br>3. Click on the cart button<br> 4. Click checkout button<br>5. Click the cancel button|The your cart page loads|High|State transition|
|TC-26|Complete Checkout|1. Login as username:`standard_user`, password:`secret_sauce`<br>2. Choose a product<br>3. Go to Your Cart page<br>4. proceed with the checkout<br>5. enter first name:`Ahmed`, last name`Ehab` and postal code:`11311` then click continue<br>6. Click Checkout<br>7. Click Finish|checkout:Complete! page and Thank you for your order!|High|State transition|
