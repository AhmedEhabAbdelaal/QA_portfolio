
# Login 
* Priority determination:
    1. how bad is it if this feature breaks? (impact)
    2. how likely is this to break, or how often do users use it? (likelihood and frequency)

| ID | Title | Steps | Expected | Priority | Technique |
|---|---|---|---|---|---|
|TC-01|Valid login|1. Open https://www.saucedemo.com<br> 2. Enter username<br>3. enter password<br>4. click login|Products List|High|Decision Table|
|TC-02|Empty username|click login|error message saying empty username|Low|Decision Table|
|TC-03|Empty password|1. enter username<br>2. click login|error message saying empty password|Low|Decision table|
|TC-04|invalid user|1. enter invalid username<br>2. enter invalid password<br>3. click login|error message saying no user match |High|Decision table|
|TC-05|Wrong password|1. enter correct username<br>2. enter wrong password<br>3. click login|error message saying no user match or wrong password|High|Decision table|

# cart

| ID | Title | Steps | Expected | Priority | Technique |
|---|---|---|---|---|---|
|Tc-06|Adding item to cart|after login, 1. choose an item from the product list<br>2. click on the cart icon|the item is shown in the cart menu|High|State Transition|
|TC-07|Empty Cart|remove all items from cart|checkout button is locked the cart number holds nothing|High|BVA|
|TC-08|Allowed items in cart|add any number of item from 1 to 6|the exact items must be shown in the cart and the total number is shown as number on the cart symbol|medium|EP|
|TC-09|from cart to products list|click continue shopping from your cart window|go back to products list while holding the items in cart|medium|State transition|
