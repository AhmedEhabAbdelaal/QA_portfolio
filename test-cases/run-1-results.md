* logged in as standard_user, Chrome browser, 29/12/2026

* Question for the product owner: the session ends 10 minutes after login, even while the user is active. A user in the middle of checkout is sent to the login page. Is this intended, or should activity extend the session?
    - Steps: 1. Log in as standard_user. 2. Add a product and keep using the site for more than 10 minutes. 3. Click Continue on the checkout form.

    - Actual: login page with "You can only access '/checkout-step-two.html' when you are logged in."
# Test Cases Run Results
| Test Case ID |Result|Notes|
|---|---|---|
|TC-01|Pass|N/A|
|TC-02|Pass|N/A|
|TC-03|Pass|N/A|
|TC-04|Pass|N/A|
|TC-05|Pass|N/A|
|TC-06|Pass|N/A|
|TC-07|Fail|The page proceeded to Checkout|
|TC-08|Pass|N/A|
|TC-09|Pass|N/A|
|TC-10|Pass|N/A|
|TC-11|Pass|N/A|
|TC-12|Pass|N/A|
|TC-13|Pass|N/A|
|TC-14|Fail|Epic sadface: You can only access '/checkout-step-two.html' when you are logged in.|
|TC-14|Pass (rerun)|First run failed: logged out because the session expired 10 minutes after login.|
|TC-15|Fail|Proceeded to Cart when it shouldn't and give an error msg "against assumption"|
|TC-16|Fail|Proceeded to Cart when it shouldn't and give an error msg "against assumption"|
|TC-17|Fail|Proceeded to Cart when it shouldn't and give an error msg "against assumption"|
|TC-18|Fail|Proceeded to Cart when it shouldn't and give an error msg "against assumption"|
|TC-19|Fail|Proceeded to Cart when it shouldn't and give an error msg "against assumption"|
|TC-20|Fail|Proceeded to Cart when it shouldn't and give an error msg "against assumption"|
|TC-21|Pass|N/A|
|TC-22|Pass|N/A|
|TC-23|Pass|N/A|
|TC-24|Pass|N/A|
|TC-25|Pass|N/A|
|TC-26|Pass|N/A|



