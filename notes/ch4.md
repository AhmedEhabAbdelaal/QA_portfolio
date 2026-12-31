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
                - Lower edge (18):  17, 18 
                - Upper edge (60):  60, 61

        2. 3-value BVA: it test the boundary and both neighbors, this type is more aggressive and can find more bugs than 2-value BVA
            - the age field example:
                - Lower edge (18): 17, 18, 19
                - Upper edge (60): 59, 60, 61

            * As shown 2 values fall inside the same partition and one on the next
        * Example of why 3-value BVA is better than 2-value BVA:
            - Imagine the developer wrote the upper limit wrongly as age == 60 instead of age <= 60:
                - 2-value tests 60 (accepted, looks fine) and 61 (rejected, looks fine). The bug is missed.
                - 3-value also tests 59. It should be accepted, but the code rejects it. The bug is found.

* Difference between EP and BVA: 
    - EP checks the obvious conditions (like age field between 18 to 60)
    - BVA checks the joints where the conditions meet 

3. State Transition Testing:
    - this testing technique focus on how the SW behaves between states and their transitions 
    - words that define this technique:
        1. State: the current situation of the system
        
        2. Event: something the user did(an entry)
        
        3. Transition: The movement between transition based on an event

        4. Action: What the system does along this transition

        5. State Diagram: a diagram that models the system's behavior and shows all possible states and transitions

        6. State table: equivalent to state diagram, rows represent states, columns represent events and table entries represent transitions.




    - types of coverage criteria in state transition testing:
        1. All states coverage:
            - to get 100% coverage all states must be exercised
            - coverage measuring: num of exercised states over total num of states

        2. Valid transition coverage (0-switch coverage):
            - valid transition a transition that exist in the system flow
            - coverage measuring: num of exercised valid transitions over total num of valid transitions
        
        3. all transitions coverage:
            -  test cases must exercise all the valid transitions and attempt to execute invalid transitions. 
            - coverage measuring: num of exercised valid + invalid transitions over total num of valid + invalid transitions
    
    * invalid transition a transition that is not allowed by the system flow     

    * all state coverage is weaker than all transitions coverage because transitions automatically visit every state but defects hides in the transitions 

    * number of transitions > states

    * order of strength All transitions > valid transitions > all states.
    
    * at all states fewer tests, but weaker checking 

4. Decision Table Testing:
    - it is used  for testing the implementation of requirements that specify how different combinations of conditions result in different outcomes.
    - The coverage is measured by number of rules tested divided by the total rules
    
    - a decision table is organized as follows:
        - rows: represent the conditions and the resulting actions
        - columns: represent the rule 

    - Decision Table Testing is powerful in providing systematic approach to see all the combination of conditions and their outcome but all the combinations can be time consuming so a minimized decision table or a risk-based approach may be used. 

    - Example (login):

| Condition | R1 | R2 | R3 | R4 | R5 |
|---|---|---|---|---|---|
| C1 Username entered | F | T | T | T |T|
| C2 Password entered | - | F | T | T |T|
| C3 Credentials match | - | - | F | T |T|
| C4 Locked-out user | - | - | - | F |T|
| Result | Username is required | Password is required | Do not match | Product list opens |Locked-out user|

## White-box Test Technique 
* white-box strength is in the full access over the software implementation therefore the detection of defects is easier even if the software specification is vague, outdated or incomplete.
* White-box testing doesn't mean "Code-based testing",it's "structure-based testing" (where the code is a part of this structure)
* This technique is popular and simple to use, the focus of this part is statement testing and branch testing.
* API testing is considered a white-box testing (higher test levels)
* Neuron coverage in neural network testing (coverage not related to code)     

1. Statement Testing: (did every line run?)
    - it's a white-box testing technique where the tests are designed to run the lines of code, and measure how many have run at least once.
    - Statement coverage = statements executed by the tests / total statements
    - It does not check every decision outcome, so 100% statement coverage can still miss the False path of an if with no else, which may lead to hidden or undetected defect.

2. Branch Testing:(did every branch run?)
    - it's a white-box testing technique where the tests are designed to run the branches of code, and measure how many have run at least once.

    - 100% branch coverage means 100% statement coverage but not vice-versa.

    - while 100% branch coverage is great but it doesn't mean that the code is defect free, some outputs depends on branches / decisions that build up together affecting the final outcome.

    - Coverage is measured as the number of branches exercised by the test cases divided by the total number of branches.

3. Experience-Based Test Techniques:
    1. Error guessing:
        * It's a technique that depends on the tester's knowledge and it's used to anticipate the occurrence of errors,defects and failures.

        * errors, defects, and failures may be related to input, output, computation, Logic, interface or data.

        * based on the experience and the knowledge of the tester and how the application worked in the past , a list of possible errors, defects and failures is made .

    2. Exploratory Testing:
        * it's a technique where the test design, execution and evaluation take place in parallel with learning the test object itself.

        * it's most useful when there is a time pressure on testing.

        * This technique will be more effective if the tester is experienced.
    
    3. Checklist-Based Testing:
        * This technique based on a checklist that is built based on experience, knowledge about the user's important parts or understanding of how and why this software fails, and accordingly the test design, implementation and execution take place.
    
    4. Collaboration-based test approach:
        1. Collaborative User Story Writing:
            * A user story represents a feature that will be valuable to either a user purchaser of a system or software. User stories have three critical aspects called the "3 C's":
                * Card: short description of a user story
                * Conversation: explains how the software/system will be used (can be a documentation or verbal explanation)
                * Confirmation: the acceptance criteria 
            
            * User story format: 
                1. define the role
                2. explain the goal needed to accomplish 
                3. explain the resulting value for this role
                4. followed by acceptance criteria 
            
            * Collaborative authorship of the user story can use techniques such as brainstorming and mind mapping, this allows the team to obtain shared vision of the goal needed to reach by taking into consideration: business, development and testing.
        
        2. Acceptance Criteria:
            * it's the state of a user story that when met then it's accepted by stakeholders
            
            * ways to write acceptance criteria:
                - scenario-oriented (Given/When/then format)
                - Rule-oriented (e.g., bullet point verification list)
        
        3. Acceptance Test-driven Development (ATDD)
            * test cases are created before the implementation of the user story. The test cases are created by the team members with different point of views such as: Customers, developers and testers. Acceptance criteria is discussed and set by the team members. Positive testing is done first to make sure the behavior is correct then negative testing take place, after that non-functional quality should be covered.
        

## Practice 
- Age field 18 to 60 using 3-value BVA :

| Value | Partition | Valid or invalid | Boundary? | Expected result |
|---|---|---|---|---|
| 17 | too young | invalid | yes | rejected |
| 18 | allowed | valid | yes | accepted |
| 19 | allowed | valid | no | accepted |
| 59 | allowed | valid | no | accepted |
| 60 | allowed | valid | yes | accepted |
| 61 | too old | invalid | yes | rejected |
| empty | not a number | invalid | no | rejected |
| char | not a number | invalid | no | rejected |
| -ve num | too young | invalid | no | rejected |


## The Discount Example 
- buy 1 item same price, buy 2 items 10% sale, buy 4 items 25% sale or buy 8 or more 40% sale :
* the numbers of items in the gap fall under the previous discount

| items | Partition | Valid or invalid | Boundary? | Expected result |
|---|---|---|---|---|
| 0 | invalid | invalid | yes | rejected |
| decimal| invalid | invalid | no | rejected |
| text| invalid | invalid | no | rejected |
| empty| invalid | invalid | no | rejected |
| 1 | 0% discount | valid | yes | same price |
| 2 | 10% discount | valid | yes | 0.9 * price |
| 3 | 10% discount | valid | yes | 0.9 * price |
| 4 | 25% discount | valid | yes | 0.75 * price |
| 5 | 25% discount | valid | no | 0.75 * price |
| 6 | 25% discount | valid | no | 0.75 * price |
| 7 | 25% discount | valid | yes | 0.75 * price |
| 8 | 40% discount | valid | yes | 0.6 * price |
| more than 8 | 40% discount | valid | no | 0.6 * price |
