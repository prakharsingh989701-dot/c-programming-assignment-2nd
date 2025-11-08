Q1. What do you mean by Structures?
Ans. Input 
#include <stdio.h>

// Define structure
struct Student {
    int roll;
    char name[20];
    float marks;
};

int main() {
    struct Student s1 = {101, "Riya", 89.5};

    printf("Roll No: %d\n", s1.roll);
    printf("Name: %s\n", s1.name);
    printf("Marks: %.2f\n", s1.marks);

    return 0;
}
Output
Roll No: 101
Name: Riya
Marks: 89.50
Q2. What do you mean by Array and Pointers Array?
Ans. Input
#include <stdio.h>

int main() {
    int arr[3] = {10, 20, 30};  // Normal array
    int *ptr[3];                // Array of pointers

    // Store address of each element
    for (int i = 0; i < 3; i++) {
        ptr[i] = &arr[i];
    }

    // Print values using pointer array
    for (int i = 0; i < 3; i++) {
        printf("Value of arr[%d] = %d\n", i, *ptr[i]);
    }

    return 0;
}
output
Value of arr[0] = 10
Value of arr[1] = 20
Value of arr[2] = 30
Q3. Compare Two Structure Variables (== or !=)?
Ans. Input
#include <stdio.h>
#include <string.h>

struct Student {
    int roll;
    char name[20];
};

int main() {
    struct Student s1 = {101, "Riya"};
    struct Student s2 = {102, "Riya"};

    if (s1.roll == s2.roll && strcmp(s1.name, s2.name) == 0)
        printf("Both structures are Equal\n");
    else
        printf("Structures are Not Equal\n");

    return 0;
}
output
Structures are Not Equal
Q4. Perform Arithmetic Operations on Structures?
Ans. Input
#include <stdio.h>

struct Point {
    int x;
    int y;
};

int main() {
    struct Point p1 = {10, 20};
    struct Point p2 = {5, 15};
    struct Point sum;

    // Adding corresponding members
    sum.x = p1.x + p2.x;
    sum.y = p1.y + p2.y;

    printf("Sum of Points: x = %d, y = %d\n", sum.x, sum.y);

    return 0;
}
output
Sum of Points: x = 15, y = 35

