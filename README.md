# EX-01 Program to Print "LINUX" n Number of Times

## AIM:
To write a C program that reads a number n from the user and prints the string "LINUX" n number of times.

## ALGORITHM:
1. Start
2. Declare an integer variable n to store the number of repetitions.
3. Prompt the user to enter the value of n.
4. Read the value using scanf.
5. Use a for loop that runs from 1 to n.
6. Inside the loop, print the string "LINUX" each time.
7. Stop

## PROGRAM:
```
#include <stdio.h>

int main()
{
    int N;
    printf("Enter the number of times it should print: ");
    scanf("%d",&N);
    for(int i = 1;i<=N;i++)
    {
        printf("LINUX\n");
    }
    return 0;
}
```

## OUTPUT:

<img width="654" height="244" alt="image" src="https://github.com/user-attachments/assets/256ae80a-9fbe-4cfe-9833-d85511388475" />


## RESULT:

The program successfully reads the number n from the user and prints the string "LINUX" the specified number of times using a loop.
