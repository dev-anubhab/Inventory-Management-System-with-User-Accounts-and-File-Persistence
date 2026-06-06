# Inventory-Management-System-with-User-Accounts-and-File-Persistence
This Java system tracks inventory with file backup. Main.java handles user login and loop menus. Inventory.java processes hash map storage and CSV file read/write routines. Item.java defines product fields. The code uses encapsulation and serialization to ensure secure, real-time data tracking without runtime data loss.
""""""""""""""""""""""""""""""""""""""""
public class Item {
    private String id;
    private String name;
    private int quantity;
    private double price;

    public Item(String id, String name, int quantity, double price) {
        this.id = id;
        this.name = name;
        this.quantity = quantity;
        this.price = price;
    }

    public String getId() { return id; }
    public String getName() { return name; }
    public int getQuantity() { return quantity; }
    public void setQuantity(int quantity) { this.quantity = quantity; }
    public double getPrice() { return price; }
    public void setPrice(double price) { this.price = price; }

    @Override
    public String toString() {
        return String.format("ID: %s | Name: %-15s | Qty: %-5d | Price: $%.2f", id, name, quantity, price);
    }

    public String toCsv() {
        return String.format("%s,%s,%d,%.2f", id, name, quantity, price);
    }
}
import java.io.*;
import java.util.*;

public class Inventory {
    private Map<String, Item> items;
    private static final String FILE_NAME = "inventory.csv";

    public Inventory() {
        items = new HashMap<>();
        loadFromFile();
    }

    public void addItem(Item item) {
        items.put(item.getId(), item);
        saveToFile();
    }

    public void updateQuantity(String id, int amount) {
        if (items.containsKey(id)) {
            Item item = items.get(id);
            item.setQuantity(item.getQuantity() + amount);
            saveToFile();
            System.out.println("Quantity updated successfully.");
        } else {
            System.out.println("Item not found.");
        }
    }

    public void displayInventory() {
        if (items.isEmpty()) {
            System.out.println("Inventory is empty.");
        } else {
            items.values().forEach(System.out::println);
        }
    }

    private void saveToFile() {
        try (PrintWriter writer = new PrintWriter(new FileWriter(FILE_NAME))) {
            for (Item item : items.values()) {
                writer.println(item.toCsv());
            }
        } catch (IOException e) {
            System.out.println("Error saving to file: " + e.getMessage());
        }
    }

    private void loadFromFile() {
        File file = new File(FILE_NAME);
        if (!file.exists()) return;

        try (Scanner scanner = new Scanner(file)) {
            while (scanner.hasNextLine()) {
                String[] parts = scanner.nextLine().split(",");
                if (parts.length == 4) {
                    Item item = new Item(parts[0], parts[1], Integer.parseInt(parts[2]), Double.parseDouble(parts[3]));
                    items.put(item.getId(), item);
                }
            }
        } catch (IOException e) {
            System.out.println("Error loading from file: " + e.getMessage());
        }
    }
}
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        Inventory inventory = new Inventory();

        System.out.println("=== Welcome to the Inventory System ===");
        System.out.print("Enter username: ");
        String username = scanner.nextLine();
        System.out.print("Enter password: ");
        String password = scanner.nextLine();
        
        // Simple mock authentication
        if (!username.equals("admin") || !password.equals("admin123")) {
            System.out.println("Invalid credentials. Exiting...");
            return;
        }

        System.out.println("Login Successful!\n");

        while (true) {
            System.out.println("1. View Inventory");
            System.out.println("2. Add New Item");
            System.out.println("3. Restock/Sell Item");
            System.out.println("4. Exit");
            System.out.print("Choose an option: ");
            int choice = scanner.nextInt();
            scanner.nextLine();  // consume newline

            switch (choice) {
                case 1:
                    inventory.displayInventory();
                    break;
                case 2:
                    System.out.print("Enter ID: ");
                    String id = scanner.nextLine();
                    System.out.print("Enter Name: ");
                    String name = scanner.nextLine();
                    System.out.print("Enter Quantity: ");
                    int qty = scanner.nextInt();
                    System.out.print("Enter Price: ");
                    double price = scanner.nextDouble();
                    inventory.addItem(new Item(id, name, qty, price));
                    System.out.println("Item added!");
                    break;
                case 3:
                    System.out.print("Enter Item ID to modify: ");
                    String modId = scanner.nextLine();
                    System.out.print("Enter amount to add (use negative for sold items): ");
                    int amount = scanner.nextInt();
                    inventory.updateQuantity(modId, amount);
                    break;
                case 4:
                    System.out.println("Goodbye!");
                    return;
                default:
                    System.out.println("Invalid choice. Try again.");
            }
            System.out.println();
        }
    }
}
