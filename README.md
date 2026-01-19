#include<stdio.h>
int main()
{ 
    int *pc,c;
    c=5;
    pc=&c;
    *pc=1; 
    printf("%d\n",*pc); //output=1
    printf("%d\n",c); //output=1
    return 0;
    }
