# bill-generator
Design a C program to generate the online shopping bill.
#include <stdio.h>
int main() {
    char N[50];
    int cust_tel;
    int id;
    int choice, quantity;
    float price, total, discount = 0.0;

    printf("Welcome to Online Shopping!\n"); 
    printf("Enter Customer ID:\n");
    scanf("%d",&id);
    printf("Enter the Name of Customer:\n");
    scanf("%s",&N);
    printf("Enter the Customer Telephone NO.\n");
    scanf("%d",&cust_tel);
    printf("Select a product:\n");
    printf("1. T-shirt - Rs. 500\n");
    printf("2. Jeans   - Rs. 1200\n");
    printf("3. Shoes   - Rs. 2000\n");
    printf("Enter your choice (1-3): ");
    scanf("%d",&choice);

    printf("Enter quantity: ");
    scanf("%d",&quantity);

    if (choice == 1) {
        price = 500;
    } else if (choice == 2) {
        price = 1200;
    } else if (choice == 3) {
        price = 2000;
    } else {
        printf("Invalid product choice.\n");
        return 0;
    }

    total = price * quantity;
    if (total > 3000) {
        discount = total * 0.10; // 10% discount
        total = total - discount;
    }

    printf("\n----- Bill Summary -----\n");
    printf("Name of the Customer:%s\n",N);
    printf("Customer Telephone No:%cust_tel\n");
    printf("Customer ID:%id\n");
    printf("Product Price: Rs. %.2f\n", price);
    printf("Quantity     : %d\n", quantity);
    printf("Discount     : Rs. %.2f\n", discount);
    printf("Total Amount : Rs. %.2f\n", total);
    printf("------------------------\n");

    return 0;
}

