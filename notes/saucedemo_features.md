## Odd features as standard_user

1. postal code took letters instead of numbers only 

2. first and last name took numbers and special chars 

3. when removing all the items from the cart then finishing the payment process it continues instead of handling this case to refuse payment 

4. when i clicked finish one more time it logged me out "Epic sadface: You can only access '/checkout-complete.html' when you are logged in."

5. the option of ordering more than 1 item from the same item is not available

6. the name of a certain item is shown like this in the shopping list "Test.allTheThings() T-Shirt (Red)" 

7. when resetting the app state the cart number tag is gone but the selected items are still selected 

## Odd features as problem_user

1. the photos of the items are all the same thing

2. when using the full window the photos are cut out a little 

3. the filter is not working at all

4. when adding an item then remove it, it will not be removed 

5. there are 3 items that can't be even added to the cart 

6. in dynamic catalog it took more time than any other one but the photos are correct

7. in the slider some of the photos are cropped

8. when resetting the app state the cart number is reset but the item is not removed from the shopping list at once u must go in another page and go back again in order to take effect

9. the about page is not found 


10. at checkout, when writing the first name then click continue it sends me back to the cart but not always

11. can't write anything in the last name slot

12. when writing in the last name it overrides the first name with only 1 letter ( the last letter clicked)

13. from the cart some items is removable and some are'nt 


## Chapter 4 

- EP (equivalence partitioning) Usage Example:
    1. Checkout 
        - First/Last name partitions: only chars acceptable
            1. letters --> valid --> accepted
            2. numbers +ve/-ve --> invalid --> rejected
            3. special chars --> invalid --> rejected (assumption)
            4. empty --> invalid --> rejected
            5. letters + numbers --> invalid --> rejected

        - Zip/Postal Code partitions: only +ve numbers acceptable
            1. letters --> invalid --> rejected
            2. numbers +ve --> valid --> accepted
            3. numbers -ve --> invalid --> rejected
            4. special chars --> invalid --> rejected
            5. empty --> invalid --> rejected
            6. letters + numbers --> invalid --> rejected

- BVA (Boundary Value Analysis) Usage Example:
    - number of items in cart assuming checkout should be allowed only with 1 to 6 items:
        * since that 3 partitions is required to test this then there are 2 boundaries to test

        1. checking 1 and its both neighbors 0 and 2 only 0 refused
        2. checking 6 and its both neighbors 5 ans 7 only 7 refused
            
