## Software Testing
> Is a dynamic validation activity to detect defects and undesirable behavior in the software being tested, and demonstrate that the software satisfies it's requirements and restraints.

### 20.2: Why test
1. Knowing that the content will be tested developers are more conscious about developing error free code.
2. Adopting cost effective software testing methods will improve software quality.
3. Adds another layer of quality assurance.

### 20.4.1: Basis Path testing
> Generates test cases to exercise the independent control paths called **basis paths**, of the component under testing.
> #### Basis paths
> Path from beginning node to end node and exercises a directed cycle at most once.  

### 20.4.2: Cyclomatic Complexity   
> Number of basis paths of the CUT.
> 3 approaches can be used
1. Number of closed (cycles) + 1
2. Number of **edges** - number of **nodes** + 2.
3. Number of atomic binary conditions + 1. If the condition is not binary so, a switch statement it is cases of the switch statement - 1.

### 20.4.3: Flow Graph Testing

>- **Node coverage**:
>requires that each node be tested at least once. Does not then visit every edge.
>- **Edge coverage**:
>requires that each edge must be visited at least once by the test cases, every branch is tested at least once. However does not cover cases that test if case one is true and case true is false in nested condition statements.
>- **Basis Path coverage**:
>requires that every basis must be exercised at least once.
>- **All Path coverage**:
>requires that every possible path must be tested. practically impossible because nested loops could create excessive paths.

### 20.4.4 Testing loops

>- ** Testing simple loops**
>   1. skip the loop
>   2. 1 pass
>   3. 2 passes
>   4. 1 less than the maximum # of iterations  
>   5. maximum #
>-  **Nested**
>   1. Begin with innermost loop
>   2. test the inner most loop simmilarly to how you test a simple loop.
>   3. work outwards testing each outer loop as follows:
      - Set all outer loops at minimum values
      - Exercise all nested loops with typical values.
>   4. repeat until all loops are tested.


### 20.5 Test Coverage
 > defined as percentage of certain software items that are tested over the total number of items of the same kind.

### 20.6 Generic software testing Process
> 1. Create a test model from the specifications or implementation and determine a test coverage.
> 2. Generates test data to instantiate the test cases.
> 3. Analyze the test results. Debugging is not part of the testing process.
> 4. When all test cases pass the last step is to check test coverage. If not achieved then more test cases are needed.


### 20.7 Object-Oriented Software testing   
> #### Use Case-Base testing
> Derives test cases from the use case specifications.
> **Steps for use case testing**:
1. Identify actor input and actor actions
2. Determine input values
  - **Valid input**: input requirements such as data type
  - **Invalid Data**: input data outside requirements
  - **Exceptional cases**: Input that might cause unusual behavior
3. Generate test cases    
4. Generate concrete tests
5. Implement and run the tests
