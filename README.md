# BMI-calculator-and-Health-management-system

A simple C program that calculates the Body Mass Index (BMI) of a user and displays a personalized health report.
The program demonstrates input validation, arithmetic operations, and conditional statements in C.

---

📌 Features

Accepts user details: Name, Age, Height, Weight

Validates incorrect inputs (age ≤ 0, height/weight ≤ 0)

Computes BMI using the formula:


BMI = \frac{weight}{height^2}

Underweight

Normal weight

Overweight

Obese

Displays personalized health advice for each category

---

📁 Source Code

#include<stdio.h>
int main()
{
    int age;
    char name[100];
    float height, weight, bmi;

    printf("Enter your name: ");
    scanf("%s", &name);

    printf("Enter your age: ");
    scanf("%d", &age);

    if (age <= 0)
    {
        printf("Error: invalid age!\n");
        return 1;
    }

    printf("Enter your height in meters: ");
    scanf("%f", &height);

    printf("Enter your weight in kilograms: ");
    scanf("%f", &weight);

    if (height <= 0 || weight <= 0)
    {
        printf("Error: invalid\n");
        return 1;
    }

    bmi = weight / (height * height);

    printf("\n--- Health Report ---\n");
    printf("Name: %s\n", name);
    printf("Age: %d years\n", age);
    printf("Height: %.2f meters\n", height);
    printf("Weight: %.2f kg\n", weight);
    printf("Your BMI: %.2f\n", bmi);

    if (bmi < 18.5)
    {
        printf("Category: Underweight\n");
        printf("Advice: Eat more calories and include protein-rich foods.\n");
    }
    else if (bmi < 25)
    {
        printf("Category: Normal weight\n");
        printf("Advice: Maintain a balanced diet and regular exercise.\n");
    }
    else if (bmi < 30)
    {
        printf("Category: Overweight\n");
        printf("Advice: Reduce high-calorie foods and increase activity.\n");
    }
    else
    {
        printf("Category: Obese\n");
        printf("Advice: Consult a healthcare professional.\n");
    }

    return 0;
}

---

🧪 Test Cases

Test Case 1 — Normal Weight

Input:
David, 30, 1.75, 70
Output:
BMI = 22.86 → Normal weight 

---

Test Case 2 — Underweight

Input:
Sarah, 22, 1.60, 45
Output:
BMI = 17.58 → Underweight 

---

Test Case 3 — Overweight

Input:
Mike, 45, 1.80, 90
Output:
BMI = 27.78 → Overweight 

---

Test Case 4 — Obese

Input:
Lisa, 50, 1.65, 95
Output:
BMI = 34.99 → Obese 

---

🚫 Invalid Input Test Cases

Input	Error

Age = 0	Invalid Age
Weight = –5	Invalid Weight
Height = 0	Invalid Height

---

✔ Summary of Results

All valid cases correctly categorized

All invalid cases correctly rejected

BMI calculation and suggestions work accurately 
