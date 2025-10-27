import java.util.Scanner;

class Car {
    String name;
    int rate;

    Car(String name, int rate) {
        this.name = name;
        this.rate = rate;
    }
}

public class CarRentalDynamic {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter number of cars to add: ");
        int n = sc.nextInt();
        sc.nextLine(); // consume newline

        Car[] cars = new Car[n];

        // User defines cars
        for (int i = 0; i < n; i++) {
            System.out.print("\nEnter car name: ");
            String name = sc.nextLine();
            System.out.print("Enter rate per day: ");
            int rate = sc.nextInt();
            sc.nextLine(); // consume newline
            cars[i] = new Car(name, rate);
        }

        // Display cars
        System.out.println("\nAvailable Cars:");
        for (int i = 0; i < n; i++) {
            System.out.println((i + 1) + ". " + cars[i].name + " - $" + cars[i].rate + "/day");
        }

        // Rent logic
        System.out.print("\nSelect car (1-" + n + "): ");
        int choice = sc.nextInt();
        System.out.print("Enter number of rental days: ");
        int days = sc.nextInt();

        if (choice >= 1 && choice <= n) {
            int total = cars[choice - 1].rate * days;
            System.out.println("\nYou chose " + cars[choice - 1].name + " for " + days + " days.");
            System.out.println("Total cost: $" + total);
        } else {
            System.out.println("Invalid selection.");
        }

        sc.close();
    }
}
