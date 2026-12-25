TWO-FILE LINE COMPARATOR

1. Project Description :-
The Two-File Line Comparator is a C program used to compare two text files line by line. It opens both files simultaneously and reads their contents using fgets().
The program compares corresponding lines using strcmp(). If any differences are found, it displays the line number along with the contents of both files. It also identifies and displays extra lines present in any of the file.

2. Objectives :-
* To open two text files simultaneously.  
* To read files line by line using fgets().  
* To compare lines using strcmp().  
* To identify and display different lines.  
* To display extra lines present in either file.  
3. Technologies Used :-
* Programming Language: C  
* Operating System: macOS  
4. Files Included :-
* pra.c – Main C source code.  
* file1.txt – First input text file.  
* file2.txt – Second input text file.  
* README.md – Project description and instructions.  
5. How to Compile :-
Open the Terminal and navigate to the project folder.

Enter the following command:
gcc pra.c

This command compiles the C program and creates an executable file named a.out.

6. How to Run :-

Execute the following command in Terminal:
./a.out


Make sure both input text files are present in the same project folder.

8. Sample Input :-

(file1.txt):

Hello

Welcome

Good Morning



(file2.txt):

Hello

Welcome

Good Morning!

Good Bye!

10. Sample Output :-

Difference at line 3:

File 1: Good Morning

File 2: Good Morning!

File 2 has extra line 4: Good Bye!

File comparison completed.

11. Functions Used :-

* fopen() – Used to open both text files in read mode.  
* fgets() – Used to read one line at a time from the files.  
* strcmp() – Used to compare two strings and identify differences.  
* printf() – Used to display the output.  
* fclose() – Used to close both files.  
10. Conclusion :-
This program checks two text files one line at a time. It finds lines that do not match, shows their line numbers, and tells you if one file has extra lines. By doing this project, I learned how to open files and compare words in C programming.
