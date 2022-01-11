AP CSP MCQ Practice Exam Corrections

Problem                                                  My Ans             Correct Ans     Explanation 
14
C
B
Answer B is correct because the algorithm will repeatedly perform integer division on number, printing the remainder (the rightmost digit) until number is 0.
15
C
A
C is incorrect while the two programs initialize i to different values, the same values are printed inside the loop because program A prints i and then increments it and program B increments i and then prints it.
16
C
D
C is incorrect because  inserting this statement between lines 6 and 7 means that index is only decremented when an occurrence of "the" or "a" is found. Instead, index should be decremented after each element is checked.
22
C
D
C is incorrect because this code segment simulates a spinner in which there is a 6/8 chance of "Lose a turn", a 1/8 chance of "Move 2 spaces", and a 1/8 chance of "Move 1 space". However, the given spinner has a 6/8 chance of "Move 1 space", a 1/8 chance of "Move 2 spaces", and a 1/8 chance of "Lose a turn".
24
A
B
A is incorrect because the value of val starts at 0 and is incremented by 2 a total of ten times, so the last value added to sum is 20, not 10.
33
B
A
A is correct because without knowing the individual assignment scores, the administrator is unable to determine any of the student’s individual scores other than the lowest score.
46
B
A
Every device connected to the Internet is assigned an IP address, which is used to enable communication using the Internet protocol.
47
D
C
In order for a binary search on a list to work as intended, the list must be sorted. D is incorrect because if target is -1, the procedure will work as intended. It will return an index where -1 appears in the list or -1 if it does not appear in the list.
50
B
D
For an algorithm to run in reasonable time, it must take a number of steps less than or equal to a polynomial function. Algorithm I accesses elements 2n times (twice for each of n elements), which is considered reasonable time. Algorithm II accesses n^2 elements (n times for each of n elements), which is considered reasonable time. Algorithm III accesses 10 elements, which is considered reasonable time.
53
D
C
D is wrong because this system sends a message to many individuals, but does not enlist their help in finding a lost pet. C is correct because this system uses an application to enlist the services of a large number of people to help find a lost pet.
54
D
C
D is incorrect because the given code segment inserts even elements from oldList at the beginning of newList, causing the elements to appear in reverse order. C is correct because by changing line 5 to APPEND (newList, number), even values are added to the end of newList, ensuring that they will appear in the same relative order as they did in originalList.
56
A
D
Version I calls the GetPrediction procedure once for each element of idList, or four times total. Since each call requires 1 minute of execution time, version I requires approximately 4 minutes to execute. Version II calls the GetPrediction procedure twice for each element of idList, and then again in the final display statement. This results in the procedure being called nine times, requiring approximately 9 minutes of execution time.
58
A
C
A is incorrect because for this set of inputs, the IF condition x = y evaluates to false, so the body of the ELSE statement is executed. The expression y = z evaluates to false, so false is returned as intended. C is correct because for this set of inputs, false is returned even though two of the inputs are equal in value. The IF condition x = y evaluates to false, so the body of the ELSE statement is executed. The expression y = z evaluates to false, so false is returned.
60
A
D
D creates newList1, containing the unique elements from list1, and newList2, containing the unique elements from list2. These two lists are combined to form bothList. Any elements that appear in both lists are removed from bothList to form uniqueList. The correct count is the difference between the lengths of bothList and uniqueList. For example, assume that list1 contains [10, 10, 20, 30, 40, 50, 60] and list2 contains [20, 20, 40, 60, 80]. The first line of code creates newList1, which contains [10, 20, 30, 40, 50, 60]. The second line of code creates newList2, which contains [20, 40, 60, 80]. The third line of code creates bothList, which contains [10, 20, 30, 40, 50, 60, 20, 40, 60, 80]. The fourth line of code creates uniqueList, which contains [10, 20, 30, 40, 50, 60, 80]. Since bothList contains 10 elements and uniqueList contains 7 elements, the correct result 3 is assigned to count.
64
B&C
B&D
C is incorrect because for these values, the procedure repeatedly adds -2 to result five times, resulting in the intended product -10. D is correct since y is initially negative, the loop condition count ≥ y is initially true, so the body of the loop is never executed and 0 is returned.
67
A&D
A&B
D is incorrect because for this code segment, count is initialized to 0. Since "spruce" does not appear in the list, the procedure returns the intended result 0. B is correct because for this code segment, count is increased to 1 the first time "maple" is encountered in the list. However, count is reset to 0 when the code segment moves to the next list element. This causes the procedure to return 0 instead of the intended result 1.


