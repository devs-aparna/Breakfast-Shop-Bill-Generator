# Breakfast-Shop-Bill-Generator
 A simple C program that calculates and prints the total bill for a breakfast shop based on user-selected menu items and their quantities so as to automate billing and reduce manual errors in order processing.

    #include<stdio.h>
     int main()
    {
    int Cust_Id;
    char Cust_Name[30];
    int Cust_Tel;
    int Coffee;
    int Sandwich;
    int Tea;
    float Total;
    
    printf("Enter the Customer Id:\n");
    scanf("%d",&Cust_Id);
    printf("Enter the Customer Name:\n");
    scanf("%s",&Cust_Name);
    printf("Enter the Customer Telephone No.:\n");
    scanf("%d",&Cust_Tel);
    printf("Enter the Quantity of the following Items\n");
    printf("1.Tea (Rs.15)\n");
    scanf("%d",&Tea);
    printf("2.Coffee (Rs.30)\n");
    scanf("%d",&Coffee);
    printf("3.Sandwich (Rs.50)\n");
    scanf("%d",&Sandwich);
    
    Total=Tea*15+Coffee*30+Sandwich*50;
    
    printf("_____________________________________________________\n");
    printf("               Breakfast Shop\n");
    printf("                  Food Bill\n");
    printf("_____________________________________________________\n");
    printf("Tea:         %dx15=%d\n",Tea,Tea*15);
    printf("Coffee:      %dx30=%d\n",Coffee,Coffee*30);
    printf("Sandwich:    %dx50=%d\n",Sandwich,Sandwich*50);
    printf("_____________________________________________________\n");
    printf("Total Amount:%.2f\n",Total);
    printf("_____________________________________________________\n");
    return 0;
    }
    
    
