# Chapter 4 Notes

# Keywords 

- acceptance criteria 
- acceptance test-driven dev.

- black-box testing technique --> no code access technique to test a specific behavior

- boundary value analysis --> tests the boundary between partitions (max & min)

- branch coverage 
- checklist-based testing 
- collaboration-based test approach
- coverage item
- decision table testing

- equivalence partitioning --> dividing data into parts each part is treated the same by    the system

- error guessing 

- experience-based test technique --> testing base on the experience of the tester

- exploratory testing 
- state transition testing
- statement coverage 

- test technique --> helps the tester in test analysis and test design 

- white-box test technique --> code/structure accessed technique to test the internal integrity of the test object


## Test technique Overview

- test techniques helps the tester in test analysis(what to test) and in test design(how to test), They help build a small, sufficient and systematic test cases 

- Types of test techniques:
    - Black-box test (specification-based technique):
        - it focuses on the specified behavior of the test object without having access or knowledge of how the code is implemented so the test cases are independent on the code and therefore when the implementation changes if the behavior still the same then these test cases are still useful

    - White-box test (structure-based technique):
        - it focuses on the test object's internal structure and implementation so the test cases are dependent on how the software is designed 

    - experience-based test:
        - it depends on the knowledge and experience of the tester where it defects can be detected because of that experience. this technique is complementary to white/black-box testing 


## Black-box Test Techniques


1. Equivalence partitioning:
    - this technique divides data into partitions(parts) based on the expectation of how this partition is expected to behave, only 1 test case satisfy the targeted partition (no need for several test cases in the same partition to avoid exhaustive testing) as every value in the same partition is treated the same way by the system. A partition can contain valid or invalid values depending on what the test object is designed to do. The partitions must not overlap and must be non-empty sets.
    - Example: an age field accepts 18 to 60 
        - partitions:
            - below 18 --> invalid partition
            - between 18 and 60 (18 and 60 included) --> valid partition
            - above 60 --> invalid partition
        * each partition can be covered by one test case as all the values in the same partition is treated the same way from the system 
        
        * overlapping partitions:
            - below 18
            - between 15 and 20
            * this makes 15,16,17 overlapping in 2 partitions

2. Boundary Value Analysis(BVA):
    - this test technique focus on the boundary values (maximum and minimum values), it can only be used for ordered partitions.
    - types of BVA:
        1. 2-value BVA: it test the boundary and its next neighbor in the other partition
            - the age field example:
                - below 18 --> the BVA test will be on 17 and 18 
                - between 18 and 60 --> no boundary 
                - above 60 --> the BVA test will be on 60 and 61

        2. 3-value BVA: it test the boundary and both neighbors, this type is more aggressive and can find more bugs than 2-value BVA
            - the age field example:
                - below 18 --> the BVA test will be on 17 and 18 and 19
                - between 18 and 60 --> no boundary 
                - above 60 --> the BVA test will be on 60 and 59 and 61  
            * As shown 2 values fall inside the same partition and one on the next
        * Example of why 3-value BVA is better than 2-value BVA:
            - Imagine the developer wrote the upper limit wrongly as age == 60 instead of age <= 60:
                - 2-value tests 60 (accepted, looks fine) and 61 (rejected, looks fine). The bug is missed.
                - 3-value also tests 59. It should be accepted, but the code rejects it. The bug is found.

* Difference between EP and BVA: 
    - EP checks the obvious conditions (like age field between 18 to 60)
    - BVA checks the joints where the conditions meet 


## Practice 
- Age field 18 to 60 using 3-value BVA :

| Value | Partition | Valid or invalid | Boundary? | Expected result |
|---|---|---|---|---|
| 17 | too young | invalid | yes | rejected |
| 18 | allowed | valid | yes | accepted |
| 19 | allowed | valid | yes | accepted |
| 59 | allowed | valid | yes | accepted |
| 60 | allowed | valid | yes | accepted |
| 61 | too old | invalid | yes | rejected |
| empty | not a number | invalid | no | rejected |
| char | not a number | invalid | no | rejected |
| -ve num | too young | invalid | no | rejected |


## The Discount Example 
- buy 1 item same price, buy 2 items 10% sale, buy 4 items 25% sale or buy 8<=items 40% sale :
* the numbers of items in the gap fall under the previous discount
* 

| items | Partition | Valid or invalid | Boundary? | Expected result |
|---|---|---|---|---|
| 0 | invalid | invalid | yes | rejected |
| 1 | 0% discount | valid | yes | accepted |
| 2 | 10% discount | valid | yes | accepted |
| 3 | 10% discount | valid | yes | accepted |
| 4 | 25% discount | valid | yes | accepted |
| 5 | 25% discount | valid | no | accepted |
| 6 | 25% discount | valid | no | accepted |
| 7 | 25% discount | valid | yes | accepted |
| 8 | 40% discount | valid | yes | accepted |
| 8< | 40% discount | valid | no | accepted |