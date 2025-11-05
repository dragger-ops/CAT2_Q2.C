#include <stdio.h>

int main() {
    // Declare variables
    float hours_worked, hourly_wage;
    float gross_pay, taxes, net_pay;
    float overtime_hours, regular_hours;
    float taxable_amount;

    // Get input from user
    printf("=== Payroll Calculator ===\n");
    printf("Enter hours worked this week: ");
    scanf("%f", &hours_worked);
    
    printf("Enter your hourly wage: $");
    scanf("%f", &hourly_wage);

    // Calculate gross pay with overtime
    if (hours_worked > 40) {
        regular_hours = 40;
        overtime_hours = hours_worked - 40;
        // Overtime pay = time and a half (1.5 times normal rate)
        gross_pay = (regular_hours * hourly_wage) + (overtime_hours * hourly_wage * 1.5);
    } else {
        regular_hours = hours_worked;
        overtime_hours = 0;
        gross_pay = hours_worked * hourly_wage;
    }

    // Calculate taxes (15% of first $600, 20% of the rest)
    if (gross_pay <= 600) {
        taxes = gross_pay * 0.15;  // 15% tax
    } else {
        taxes = (600 * 0.15) + ((gross_pay - 600) * 0.20);  // 15% on first $600, 20% on remainder
    }

    // Calculate net pay
    net_pay = gross_pay - taxes;

    // Display results in a clear, formatted way
    printf("\n=== PAYROLL SUMMARY ===\n");
    printf("Hours worked: %.1f hours\n", hours_worked);
    printf("Hourly wage: $%.2f\n", hourly_wage);
    
    if (overtime_hours > 0) {
        printf("Regular hours: %.1f\n", regular_hours);
        printf("Overtime hours: %.1f (at time and a half)\n", overtime_hours);
    }
    
    printf("Gross pay: $%.2f\n", gross_pay);
    printf("Taxes: $%.2f\n", taxes);
    printf("Net pay: $%.2f\n", net_pay);
    printf("=======================\n");

    return 0;
}
