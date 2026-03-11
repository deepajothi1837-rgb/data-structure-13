 Stack ADT using
single linked list
Plate Stack in a Hotel
Concept: Last plate added is
removed first (LIFO – Last
In First Out).
PROGRAM
#include <stdio.h>
#include <stdlib.h>
Struct Node{
Int data;
Struct Node* next;
};
Struct Node* top = NULL;
Void push(int value){
Struct Node* newNode =
(struct
Node*)malloc(sizeof(struct
Node));
newNode->data = value;
newNode->next = top;
top = newNode;
}
Void display(){
Struct Node* temp = top;
While(temp!=NULL){
Printf(“%d -> “,temp-
>data);
Temp=temp->next;
}
Printf(“NULL”);
}
Int main(){
Push(1);
Push(2);
Push(3);
Printf(“Plate Stack:\n”);
Display();
Return 0;
}
OUTPUT
Plate Stack:
3 -> 2 -> 1 -> NULL
