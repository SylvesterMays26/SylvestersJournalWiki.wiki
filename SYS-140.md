01/20/23: Reading Journal 1

Number Systems:
Regardless of what base you use, the rules for numbering systems remain the same. Once you exhaust your characters for each place, set the exhausted place to 0 and add one to the place to the left. When all places are exhausted of characters, set all place values to 0 and create a new place value to the left and set it as 1.

Examples:
Base 10 (Decimal): 9 → 10, 99 → 100, 999 → 1000
Base 2 (Binary): 1 → 10, 11→ 100, 111→ 1000
Base 16 Hexadecimal): F → 10 → FF → 100, FFF → 1000

Base:
Base refers to how many characters (including 0) are available for counting in each place. In base 10 these characters are (0, 1, 2, 3, 4, 5, 6, 7, 8, 9), in base 2 these are (0, 1), and in base 16 these are (0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F). Place values move up in powers of the base. This means that the value of the character, X, in the third place in base 10 is equal to X103, while in base 2 value would be X23, and in base 16 it would be X163.


Binary and Hexadecimal Relationships:
	Four places of base 2 are equal to one place of base 16. 

Examples:
1001 = 9
1101 0011 = D 3 
0001 1010 1111 = 1 A F

In the case that the total number of places in base 2 is not divisible by 4, frontload the base 2 number with 0s.

Words:
	A word is a string of bits that the computer’s CPU can process all at once. Many computers now can process 64-bit (or 64 places of binary) words. The leftmost place holds the word’s most significant bit, while the rightmost place holds the word’s least significant bit.

Negative Binary Numbers:
	To define numbers as either negative or positive in a binary system, computers often use two’s complement encoding. Using this system, if the leftmost place contains a 1, then the number is negative and if it contains a 0, then the number is positive. Because the leftmost place is reserved for determining the sign of binary numbers, a computer can use up to one less than all of the places in a word for numerical storage. If a word is in unsigned coding it is not declared as positive or negative. These numbers can use all their places for numerical storage.

Extensions:
	To convert an unsigned word into a word with more places, such as converting from 16bit to 32bit, fill the unused places to the left with 0s. This process is known as zero extension. To convert a signed number, change all 1s to 0s and all 0s to 1s, then add one. Then fill in the unused places with the number’s corresponding sign.

~ ~ ~ ~ ~ ~ ~ ~ ~ ~

