# Welcome to the string-memory-operations wiki!

## What is this project about?

The program contains 5 choices: ‘0’ to exit, ‘1’ to enter character sequence that operations will be done on, ‘2’ to get a sub string by indexes, ‘3’ to remove a sub string by begin and end indexes, ‘4’ to insert a string beginning from begin index entered by user, ‘5’ to replace a string with another one. The program prints CCS (Current Character Sequence) and result strings that come from operations.

The program asks user to select character sequence operations from the printed menu. First of all, the user must select ‘1’ to enter CCS before selecting another operation. When an operation done, the program prints operation menu to ask another operation. If operation ‘2’ is selected, the program ask for begin and indexes which are both inclusive to get a sub string from CCS, then prints the sub string. The other operation choice is ‘3’ which asks user for begin and end indexes which are  both inclusive to remove a sub string beginning from the begin and index and ending at end index. The fourth option is ‘4’ which inserts a string in CCS. It asks for the string that will be inserted and begin index where insertion will start from, then inserts the string beginning from the begin index. Final option is ‘5’ which replace a string with another one. It asks for the string ‘find’ that wanted to be replaced and another string ‘replace’ which will take place of the ‘find’ string. The program replace every found ‘find’ strings with ‘replace’ string. User can enter ‘0’ to exit the program, then program says goodbye. 

The program handles all cases such as entered negative or out of bound indexes entered while an operation selected which requires begin and/or end index. The program must check if CCS is set before do other operation, otherwise it gives an error. Another case that program must handle is to check the entered operations are valid or not.

 The program uses dynamic memory allocation that prevents it from using more memory than needed or causing memory leaks. Before asking for a string, program allocates size of 80 characters memory for that string. After user enters a string, program re-allocates the memory used by the string by its new length. It helps to avoid using more memory than needed. If a string is no longer needed, program frees the memory used by the string to avoid memory leaks.


**Ugurcan Polat**

