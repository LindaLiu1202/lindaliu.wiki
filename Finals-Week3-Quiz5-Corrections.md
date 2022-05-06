**Score: 40/50**

**Q4 What can be represented with a single binary digit** <br>
Which of the following can be represented by a single binary digit?

Select two answers.

My Answer: B - The remainder when dividing a whole number by 2 & D - The volume of a car radio <br>
Correct answer: B & C - The value of a Boolean variable 

Explanation: D is incorrect because the volume of a car radio can have many possible values between the lowest possible setting and the highest
possible setting. Binary digits can only store two possible values: 0 or 1. C is correct because the value of a Boolean variable is either “true” or “false.” These two possible values can be represented by the binary digits 0 or 1.

<br>

**Q8 True statement about compression** <br>
A programmer is developing software for a social media platform. The programmer is planning to use compression when users send attachments to other users. Which of the following is a true statement about the use of compression?

My Answer: B - Lossless compression of an image file will generally result in a file that is equal in size to the original file. <br>
Correct answer: C - Lossy compression of an image file generally provides a greater reduction in transmission time than lossless compression does.

Explanation: Although fewer bits may be stored, information is not necessarily lost when lossy compression is applied to an image.

<br>

**Q9 The table below shows the time a computer syste...** <br>
![image](https://user-images.githubusercontent.com/89223976/167087330-81c75615-3d40-46e7-9fc0-971c7d9a6dd6.png)
Based on the information in the table, which of the following tasks is likely to take the longest amount of time when scaled up for a very large company of approximately 100,000 customers?

My Answer: C - Searching through data <br>
Correct answer: D - Sorting data

<br>

**Q8 True statement about compression** <br>
![image](https://user-images.githubusercontent.com/89223976/167088060-230a6107-1c34-490f-aff6-27fa004925ea.png) 
![image](https://user-images.githubusercontent.com/89223976/167088163-c2c4d9df-c301-4f28-a17d-11e7dc340241.png) <br>
Which of the following best compares the values displayed by programs A and B?

My Answer: B - Program A and program B display the same values in different orders. <br>
Correct answer: C - Program A and program B display the same number of values, but the values differ.

Explanation: The programs each display ten values, but each value displayed by program B is one greater than the
corresponding value from program A. Program A displays 1 2 3 4 5 6 7 8 9 10 and program B displays  2 3 4 5 6 7 8 9 10 11.

<br>

**Q24 Controlling an elevator in a building** <br>
An office building has two floors. A computer program is used to control an elevator that travels between the two floors. Physical sensors are used to set the following Boolean variables. <Br>
![image](https://user-images.githubusercontent.com/89223976/167088965-859123ba-fd83-4a39-94fc-606fefe76a22.png) <br>
The elevator moves when the door is closed and the elevator is called to the floor that it is not currently on. Which of the following Boolean expressions can be used in a selection statement to cause the elevator to move?

My Answer: C - (onFloor1 OR callTo2) AND (onFloor2 OR callTo1) <br>
Correct answer: B - (onFloor1 AND callTo2) OR (onFloor2 AND callTo1)

<br>

**Q27 Demonstrate a problem is undecidable** <br>
A student wants to determine whether a certain problem is undecidable. Which of the following will demonstrate that the problem is undecidable?

My Answer: D - Show that for one instance of the problem, an algorithm that runs in unreasonable time can be written that is capable of providing a correct yes-or-no answer. <br>
Correct answer: B - Show that for one instance of the problem, no algorithm can be written that is capable of providing a correct yes-or-no answer.

Explanation: This statement does not provide enough information to conclude that the problem is undecidable. This states that for one instance of the problem, the algorithm runs in an unreasonable amount of time. If it could be shown that an algorithm can be constructed that is always capable of providing a correct yes-or-no answer for all other instances of this problem, whether the algorithms run in a reasonable or unreasonable amount of time, then this problem would be decidable.

<br>

**Q28 Discount at movie theater** <br>
The following code segment is used to determine whether a customer is eligible for a discount on a movie ticket.

val1 ← (NOT (category = "new")) OR (age ≥ 65)

val2 ← (category = "new") AND (age < 12)

If category is "new" and age is 20, what are the values of val1 and val2 as a result of executing the code segment?

My Answer: B - val1 = true, val2 = false <br>
Correct answer: D - val1 = false, val2 = false

Explanation: The variable val1 is assigned false because NOT (category = "new") is false and age ≥ 65 is false. The variable val2 is assigned false because age < 12 is false.

<br>

**Q30 Error in wordList traversal ** <br>
A student wrote the following program to remove all occurrences of the strings "the" and "a" from the list wordList.

Line 1: index ← LENGTH (wordList) <br>
Line 2: REPEAT UNTIL (index < 1) <br>
Line 3: { <br>
Line 4:    IF ((wordList[index] = "the") OR (wordList[index] = "a")) <br>
Line 5:    { <br>
Line 6:       REMOVE (wordList, index) <br>
Line 7:    } <br>
Line 8: } <br>

While debugging the program, the student realizes that the loop never terminates. Which of the following changes can be made so that the program works as intended?

My Answer: C - Inserting index  ←  index - 1 between lines 6 and 7 <br>
Correct answer: D - Inserting index  ←  index - 1 between lines 7 and 8

Explanation: The program traverses wordList starting at the end of the list and moving to the start of the list, removing any elements that are equal to "the" or "a" along the way. Inserting this statement between lines 7 and 8 decrements index after checking each list element, ensuring that all elements are checked.

<br>

**Q45 Comparing code segments to compute average from list** <br>
A student wants to determine whether a certain problem is undecidable. Which of the following will demonstrate that the problem is undecidable?
The two code segments below are each intended to display the average of the numbers in the list One word, num List. Assume that One word, num List contains more than one value.

![image](https://user-images.githubusercontent.com/89223976/167092156-9b9ca154-b0be-425b-ada9-f3f28319381c.png) 
![image](https://user-images.githubusercontent.com/89223976/167092195-dc7605a0-be6d-4107-b99e-8be64cef80e1.png) <br>
Which of the following best describes the two code segments?

My Answer: B - Code segment II displays the correct average, but code segment I does not. <br>
Correct answer: C - Both code segments display the correct average, but code segment I requires more arithmetic operations than code segment II.

Explanation: Both code segments display the correct average. Code segment I requires more arithmetic operations because it performs the operation sum divided by LENGTH, open parenthesis, num List, close parenthesis within the loop, while code segment II performs the same operation only once.

<br>

**Q48 Role of certificate authorities** <br>
Which of the following best explains how a certificate authority is used in protecting data?

My Answer: C - A certificate authority maintains a secure database that maps all Web domain names to the IP addresses of the servers where the sites are hosted. <br>
Correct answer: D - A certificate authority verifies the authenticity of encryption keys used in secured communications.

Explanation: Domain names are translated into IP addresses using the domain name system. This does not fall into the realm of activities performed by certificate authorities. Certificate authorities are entities that issue digital certificates, which are used to certify the ownership of public keys.










