# Chapter 4 Notes

# Keywords 

- acceptance criteria 
- acceptance test-driven dev.
- black-box testing technique 
- boundary value analysis 
- branch coverage 
- checklist-based testing 
- collaboration-based test approach
- coverage item
- decision table testing 
- equivalence partitioning
- error guessing 
- experience-based test technique 
- exploratory testing 
- state transition testing
- statement coverage 
- test technique 
- white-box test technique 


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
            * this makes 15,16,17,18 overlapping in 2 partitions

2. Boundary Value Analysis(BVA):
    - this test technique focus on the boundary values (maximum and minimum values), it can only be used for ordered partitions.
    - types of BVA:
        1. 2-value BVA: it test the boundary and its next neighbor in the other partition
            - the age field example:
                - below 18 --> the BVA test will be on 17 and 18 
                - between 18 and 60 --> 
                - above 60 --> the BVA test will be on 60 and 61

        2. 3-value BVA: it test the boundary and its next two neighbors, this type is more aggressive than 2-value BVA
            - the age field example:
                - below 18 --> the BVA test will be on 17 and 18 and 19
                - between 18 and 60 --> 
                - above 60 --> the BVA test will be on 60 and 59 and 61  
            * As shown 2 values fall inside the same partition and one on the next 


## Practice 
- Age field 18 to 60 :

| Value | Partition | Valid or invalid | Boundary? | Expected result |
|---|---|---|---|---|
| 17 | too young | invalid | yes | rejected |
| 18 | allowed | valid | yes | accepted |
| 19 | allowed | valid | no | accepted |
| 59 | allowed | valid | yes | accepted |
| 60 | allowed | valid | yes | accepted |
| 61 | too old | invalid | yes | rejected |
| empty | not allowed | invalid | no | rejected |
| char | not allowed | invalid | no | rejected |
| -ve num | not allowed | invalid | no | rejected |


