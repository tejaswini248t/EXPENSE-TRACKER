# EXPENSE-TRACKER
An expense tracker is a tool or application designed to record, categorize, analyze personal or business spending to improve financial management
import java.util.Scanner;
public class SimpleExpenseTracker {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        double totalExpense = 0;
        int choice;
        do {
            System.out.println("\n--- Expense Tracker ---");
            System.out.println("1. Add Expense");
            System.out.println("2. View Total Expense");
            System.out.println("3. Exit");
            System.out.print("Enter your choice: ");
            choice = sc.nextInt();
            switch (choice) {
                case 1 : System.out.print("Enter expense amount: ");
                    double amount = sc.nextDouble();
                    totalExpense = totalExpense + amount;
                    System.out.println("Expense Added Successfully!");
                    break;
                case 2 : System.out.println("Total Expense: ₹" + totalExpense);
                    break;
                case 3 : System.out.println("Thank you for using Expense Tracker");
                    break;
                default : System.out.println("Invalid choice");
            }
        } while (choice != 3);
        sc.close();
    }
}
