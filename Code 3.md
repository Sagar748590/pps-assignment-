# C program   
  
#include <stdio.h>  
  
int main() {  
    int choice;  
    double num1, num2, result;  
  
    do {  
        // Display the menu  
        printf("1. Addition (+) ");  
        printf("2. Subtraction (-) ");  
        printf("3. Multiplication (*) ");  
        printf("4. Division (/) ");  
        printf("5. Modulus (%%) ");  
        printf("6. Exit\n");  
        printf("-------------------------\n");  
        printf("Enter your choice (1-6): ");  
        scanf("%d", &choice);  
  
        // If choice is an operation, read two numbers  
        if (choice >= 1 && choice <= 5) {  
            printf("Enter two numbers: ");  
            scanf("%lf %lf", &num1, &num2);  
        }  
  
        // Perform operation based on user choice  
        switch (choice) {  
            case 1:  
                result = num1 + num2;  
                printf("Result: %.2lf + %.2lf = %.2lf\n",  
                       num1, num2, result);  
                break;  
  
            case 2:  
                result = num1 - num2;  
                printf("Result: %.2lf - %.2lf = %.2lf\n",  
                       num1, num2, result);  
                break;  
  
            case 3:  
                result = num1 * num2;  
                printf("Result: %.2lf * %.2lf = %.2lf\n",  
                       num1, num2, result);  
                break;  
  
            case 4:  
                if (num2 != 0) {  
                    result = num1 / num2;  
                    printf("Result: %.2lf / %.2lf = %.2lf\n",  
                           num1, num2, result);  
                } else {  
                    printf("Error: Division by zero is not allowed!\n");  
                }  
                break;  
  
            case 5:  
                if ((int)num2 != 0) {  
                    result = (int)num1 % (int)num2;  
                    printf("Result: %d %% %d = %d\n",  
                           (int)num1, (int)num2, (int)result);  
                } else {  
                    printf("Error: Modulus by zero is not allowed!\n");  
                }  
                break;  
  
            case 6:  
                printf("Exiting the program. Goodbye!\n");  
                break;  
  
            default:  
                printf("Invalid choice! Please enter a number between 1 and 6.\n");  
        }  
  
    } while (choice != 6);  
  
    return 0;  
}  
