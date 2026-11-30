# project-restaurant-management
#include<bits/stdc++.h>
using namespace std;
const int MENU_SIZE=10;
const int MAX_ORDER_ITEMS=100;
const double VAT_RATE=0.05;

class MenuItem{
private:
    int id;
    string name;
    double price;

public:
    MenuItem():id(0),name(""),price(0.0){}
    MenuItem(int itemId,string itemName,double itemPrice)
        :id(itemId),name(itemName),price(itemPrice){}

    int getId()const
    {
        return id;
    }
    string getName()const
    {
        return name;
    }
    double getPrice()const
    {
        return price;
    }

    void setPrice(double newPrice)
    {
        if(newPrice>=0) price=newPrice;
    }

    virtual void displayDetails() const=0;
    virtual string getCategory() const=0;
    virtual ~MenuItem(){}
};

class FoodItem:public MenuItem
{
private:
    string foodType;
public:
    FoodItem():MenuItem(),foodType("Food"){}
    FoodItem(int id,string name,double price)
        :MenuItem(id,name,price),foodType("Food"){}
    FoodItem(int id, string name,double price, string type)
        :MenuItem(id,name,price),foodType(type){}

    void displayDetails() const override
    {
        cout<<left<<setw(6)<<getId()
            <<setw(22)<<getName()
            <<setw(14)<<foodType
            <<fixed<<setprecision(2)<<getPrice()<<" Tk"<<endl;
    }

    string getCategory()const override
    {
        return foodType;
    }
};

class Beverage:public MenuItem
{
private:
    bool chilled;
public:
    Beverage():MenuItem(),chilled(false){}
    Beverage(int id,string name,double price,bool isChilled)
        :MenuItem(id,name,price),chilled(isChilled){}


    void displayDetails() const override
    {
        cout<<left<<setw(6)<<getId()
            <<setw(22)<<getName()
            <<setw(14)<<(chilled ?"Chilled Drink":"Beverage")
            <<fixed<< setprecision(2)<<getPrice()<<" Tk"<<endl;
    }

    string getCategory() const override
    {
        return "Beverage";
    }
};

class Employee
{
private:
    string name;
    int employeeId;

public:
    Employee():name(""),employeeId(0){}
    Employee(string employeeName,int id)
        :name(employeeName), employeeId(id) {}

    string getName() const
    {
        return name;
    }
    int getEmployeeId() const
    {
        return employeeId;
    }

    virtual double calculateSalary() const=0;
    virtual void showRole() const=0;
    virtual ~Employee(){}
};

class Manager:public Employee
{
private:
    double monthlySalary;
    double bonus;

public:
    Manager(string name,int id,double salary,double extra)
        :Employee(name, id),monthlySalary(salary),bonus(extra){}

    double calculateSalary() const override
    {
        return monthlySalary+bonus;
    }

    void showRole() const override
    {
        cout << "Manager: " << getName()
             << " | ID: " << getEmployeeId()
             << " | Salary: " << fixed << setprecision(2)
             << calculateSalary() << " Tk\n";
    }
};

class Cashier : public Employee {
private:
    double hourlyRate;
    int workingHours;

public:
    Cashier(string name, int id, double rate, int hours)
        : Employee(name, id), hourlyRate(rate), workingHours(hours) {}

    double calculateSalary() const override {
        return hourlyRate * workingHours;
    }

    void showRole() const override {
        cout << "Cashier: " << getName()
             << " | ID: " << getEmployeeId()
             << " | Salary: " << fixed << setprecision(2)
             << calculateSalary() << " Tk\n";
    }
};

class Customer {
private:
    int customerId;
    string name;
    string phone;

public:
    Customer() : customerId(0), name("Guest"), phone("N/A") {}
    Customer(int id, string customerName)
        : customerId(id), name(customerName), phone("N/A") {}
    Customer(int id, string customerName, string customerPhone)
        : customerId(id), name(customerName), phone(customerPhone) {}

    int getId() const { return customerId; }
    string getName() const { return name; }
    string getPhone() const { return phone; }

    void display() const {
        cout << "Customer ID: " << customerId
             << "\nName: " << name
             << "\nPhone: " << phone << "\n";
    }
};

class OrderItem {
private:
    int itemId;
    string itemName;
    double unitPrice;
    int quantity;

public:
    OrderItem() : itemId(0), itemName(""), unitPrice(0.0), quantity(0) {}
    OrderItem(int id, string name, double price, int qty)
        : itemId(id), itemName(name), unitPrice(price), quantity(qty) {}

    int getItemId() const { return itemId; }
    string getItemName() const { return itemName; }
    double getUnitPrice() const { return unitPrice; }
    int getQuantity() const { return quantity; }
    double getTotal() const { return unitPrice * quantity; }

    void setQuantity(int qty) {
        if (qty > 0) quantity = qty;
    }
};

class Order {
private:
    int orderId;
    Customer customer;
    OrderItem items[MAX_ORDER_ITEMS];
    int itemCount;

public:
    Order() : orderId(0), customer(), itemCount(0) {}
    Order(int id, const Customer& c) : orderId(id), customer(c), itemCount(0) {}

    int getOrderId() const { return orderId; }
    Customer getCustomer() const { return customer; }
    int getItemCount() const { return itemCount; }
    const OrderItem& getItem(int index) const { return items[index]; }

    Order& operator+=(const OrderItem& newItem) {
        for (int i = 0; i < itemCount; i++) {
            if (items[i].getItemId() == newItem.getItemId()) {
                items[i].setQuantity(items[i].getQuantity() + newItem.getQuantity());
                return *this;
            }
        }

        if (itemCount < MAX_ORDER_ITEMS) {
            items[itemCount++] = newItem;
        } else {
            cout << "Order is full. Cannot add more items.\n";
        }
        return *this;
    }

    bool removeItem(int itemId) {
        for (int i = 0; i < itemCount; i++) {
            if (items[i].getItemId() == itemId) {
                for (int j = i; j < itemCount - 1; j++) {
                    items[j] = items[j + 1];
                }
                itemCount--;
                return true;
            }
        }
        return false;
    }

    bool updateQuantity(int itemId, int newQuantity) {
        if (newQuantity <= 0) return false;
        for (int i = 0; i < itemCount; i++) {
            if (items[i].getItemId() == itemId) {
                items[i].setQuantity(newQuantity);
                return true;
            }
        }
        return false;
    }

    double getSubtotal() const {
        double total = 0;
        for (int i = 0; i < itemCount; i++) total += items[i].getTotal();
        return total;
    }

    bool isEmpty() const { return itemCount == 0; }

    void showCart() const {
        if (isEmpty()) {
            cout << "\nYour cart is empty.\n";
            return;
        }

        cout << "\n================ CUSTOMER CART ================\n";
        cout << left << setw(6) << "ID" << setw(22) << "Food"
             << setw(10) << "Qty" << setw(12) << "Price"
             << "Total\n";
        cout << string(62, '-') << "\n";

        for (int i = 0; i < itemCount; i++) {
            cout << left << setw(6) << items[i].getItemId()
                 << setw(22) << items[i].getItemName()
                 << setw(10) << items[i].getQuantity()
                 << setw(12) << fixed << setprecision(2)
                 << items[i].getUnitPrice()
                 << items[i].getTotal() << "\n";
        }
        cout << string(62, '-') << "\n";
        cout << "Subtotal: " << fixed << setprecision(2)
             << getSubtotal() << " Tk\n";
    }

    friend void displayBill(const Order& order, double vat,
                            double discount, double grandTotal);
};

class Bill {
private:
    double subtotal;
    double vat;
    double discount;
    double grandTotal;

public:
    Bill() : subtotal(0), vat(0), discount(0), grandTotal(0) {}

    void calculate(const Order& order) {
        subtotal = order.getSubtotal();
        vat = subtotal * VAT_RATE;

        if (subtotal >= 5000) discount = subtotal * 0.10;
        else if (subtotal >= 3000) discount = subtotal * 0.05;
        else if (subtotal >= 1000) discount = subtotal * 0.02;
        else discount = 0;

        grandTotal = subtotal + vat - discount;
    }

    double getGrandTotal() const { return grandTotal; }

    friend void displayBill(const Order& order, double vat,
                            double discount, double grandTotal);
};

void displayBill(const Order& order, double vat,
                 double discount, double grandTotal) {
    cout << "\n============================================================\n";
    cout << "                 HELIX RESTAURANT\n";
    cout << "                  CUSTOMER RECEIPT\n";
    cout << "============================================================\n";
    order.getCustomer().display();
    cout << "\n" << left << setw(6) << "ID" << setw(22) << "Food"
         << setw(8) << "Qty" << setw(12) << "Price" << "Total\n";
    cout << string(60, '-') << "\n";

    for (int i = 0; i < order.getItemCount(); i++) {
        const OrderItem& item = order.getItem(i);
        cout << left << setw(6) << item.getItemId()
             << setw(22) << item.getItemName()
             << setw(8) << item.getQuantity()
             << setw(12) << fixed << setprecision(2)
             << item.getUnitPrice() << item.getTotal() << "\n";
    }

    cout << string(60, '-') << "\n";
    cout << "Subtotal       : " << fixed << setprecision(2)
         << order.getSubtotal() << " Tk\n";
    cout << "VAT (5%)       : " << vat << " Tk\n";
    cout << "Discount       : " << discount << " Tk\n";
    cout << "Grand Total    : " << grandTotal << " Tk\n";
    cout << "============================================================\n";
    cout << "       Thank you for visiting HELIX Restaurant!\n";
    cout << "============================================================\n";
}

class Restaurant {
private:
    FoodItem foodMenu[MENU_SIZE];
    Beverage drinks[2];
    int orderedCount[MENU_SIZE + 2];
    int totalCustomers;
    double totalSales;
    int nextOrderId;
    int nextCustomerId;

    MenuItem* getMenuItem(int id) {
        if (id >= 1 && id <= MENU_SIZE) return &foodMenu[id - 1];
        if (id == 11 || id == 12) return &drinks[id - 11];
        return nullptr;
    }

    void initializeMenu() {
        foodMenu[0] = FoodItem(1, "Burger", 250);
        foodMenu[1] = FoodItem(2, "Pizza", 650);
        foodMenu[2] = FoodItem(3, "Fried Rice", 300);
        foodMenu[3] = FoodItem(4, "Chicken Fry", 220);
        foodMenu[4] = FoodItem(5, "Pasta", 350);
        foodMenu[5] = FoodItem(6, "Sandwich", 180);
        foodMenu[6] = FoodItem(7, "Ice Cream", 150);
        foodMenu[7] = FoodItem(8, "French Fries", 120);
        foodMenu[8] = FoodItem(9, "Chicken Burger", 320);
        foodMenu[9] = FoodItem(10, "Noodles", 280);

        drinks[0] = Beverage(11, "Coffee", 120, false);
        drinks[1] = Beverage(12, "Cold Drinks", 50, true);
    }

    void displayMenu() const {
        cout << "\n================ HELIX FOOD MENU ================\n";
        cout << left << setw(6) << "ID" << setw(22) << "Item Name"
             << setw(14) << "Category" << "Price\n";
        cout << string(55, '-') << "\n";

        for (int i = 0; i < MENU_SIZE; i++) foodMenu[i].displayDetails();
        for (int i = 0; i < 2; i++) drinks[i].displayDetails();

        cout << string(55, '-') << "\n";
    }

    void searchFood(int id) const {
        if (id >= 1 && id <= MENU_SIZE) {
            cout << "\nFood found:\n";
            foodMenu[id - 1].displayDetails();
        } else if (id == 11 || id == 12) {
            cout << "\nItem found:\n";
            drinks[id - 11].displayDetails();
        } else {
            cout << "\nNo item found with this ID.\n";
        }
    }

    void searchFood(const string& name) const {
        bool found = false;
        for (int i = 0; i < MENU_SIZE; i++) {
            if (foodMenu[i].getName() == name) {
                foodMenu[i].displayDetails();
                found = true;
            }
        }
        for (int i = 0; i < 2; i++) {
            if (drinks[i].getName() == name) {
                drinks[i].displayDetails();
                found = true;
            }
        }
        if (!found) cout << "\nNo item found with this name.\n";
    }

    void takeOrder() {
        string customerName, phone;
        cout << "\nEnter customer name: ";
        getline(cin >> ws, customerName);
        cout << "Enter phone number: ";
        getline(cin, phone);

        Customer customer(nextCustomerId++, customerName, phone);
        Order order(nextOrderId++, customer);
        int action = 0;

        while (action != 5) {
            cout << "\n---------- ORDER MANAGEMENT ----------\n";
            cout << "1. Add Item\n";
            cout << "2. Show Cart\n";
            cout << "3. Remove Item\n";
            cout << "4. Update Quantity\n";
            cout << "5. Finish Order\n";
            cout << "Choose an option: ";

            if (!(cin >> action)) {
                cin.clear();
                cin.ignore(numeric_limits<streamsize>::max(), '\n');
                cout << "Invalid input.\n";
                continue;
            }

            if (action == 1) {
                displayMenu();
                int id, qty;
                cout << "Enter item ID (1-12): ";
                if (!(cin >> id)) {
                    cin.clear();
                    cin.ignore(numeric_limits<streamsize>::max(), '\n');
                    cout << "Invalid item ID.\n";
                    continue;
                }

                MenuItem* item = getMenuItem(id);
                if (item == nullptr) {
                    cout << "Invalid item ID.\n";
                    continue;
                }

                cout << "Enter quantity: ";
                if (!(cin >> qty) || qty <= 0) {
                    cin.clear();
                    cin.ignore(numeric_limits<streamsize>::max(), '\n');
                    cout << "Quantity must be a positive number.\n";
                    continue;
                }

                order += OrderItem(item->getId(), item->getName(), item->getPrice(), qty);
                orderedCount[id - 1] += qty;
                cout << "Item added successfully.\n";
            } else if (action == 2) {
                order.showCart();
            } else if (action == 3) {
                if (order.isEmpty()) {
                    cout << "Cart is empty.\n";
                    continue;
                }
                int id;
                order.showCart();
                cout << "Enter item ID to remove: ";
                cin >> id;
                if (order.removeItem(id)) cout << "Item removed successfully.\n";
                else cout << "Item not found in cart.\n";
            } else if (action == 4) {
                if (order.isEmpty()) {
                    cout << "Cart is empty.\n";
                    continue;
                }
                int id, qty;
                order.showCart();
                cout << "Enter item ID to update: ";
                cin >> id;
                cout << "Enter new quantity: ";
                cin >> qty;
                if (order.updateQuantity(id, qty))
                    cout << "Quantity updated successfully.\n";
                else
                    cout << "Invalid item ID or quantity.\n";
            } else if (action != 5) {
                cout << "Invalid option. Try again.\n";
            }
        }

        if (order.isEmpty()) {
            cout << "No items were ordered.\n";
            return;
        }

        order.showCart();
        char confirm;
        cout << "\nProceed to generate bill? (Y/N): ";
        cin >> confirm;

        if (confirm == 'Y' || confirm == 'y') {
            Bill bill;
            bill.calculate(order);
            double subtotal = order.getSubtotal();
            double vat = subtotal * VAT_RATE;
            double discount = subtotal >= 5000 ? subtotal * 0.10 :
                              subtotal >= 3000 ? subtotal * 0.05 :
                              subtotal >= 1000 ? subtotal * 0.02 : 0;
            displayBill(order, vat, discount, bill.getGrandTotal());
            totalCustomers++;
            totalSales += bill.getGrandTotal();
        } else {
            cout << "Order cancelled. No bill was generated.\n";
        }
    }

    void removeItem() {
        int id;
        cout << "Enter item ID to remove: ";
        cin >> id;
        if (currentOrder.removeItem(id)) cout << "Item removed.\n";
        else cout << "Item not found in current cart.\n";
    }

    void clearInput() {
        cin.clear();
        cin.ignore(numeric_limits<streamsize>::max(), '\n');
    }

public:
    Order currentOrder;

    Restaurant()
        : totalCustomers(0), totalSales(0), nextOrderId(1001),
          nextCustomerId(1), currentOrder() {
        initializeMenu();
        fill(orderedCount, orderedCount + MENU_SIZE + 2, 0);
    }

    void login() const {
        string username, password;
        cout << "============================================\n";
        cout << "       HELIX RESTAURANT MANAGEMENT\n";
        cout << "============================================\n";
        cout << "Username: ";
        cin >> username;
        cout << "Password: ";
        cin >> password;

        if (username != "helix" || password != "1234") {
            cout << "\nInvalid username or password. Program closed.\n";
            exit(0);
        }
        cout << "\nLogin successful. Welcome!\n";
    }

    void addFoodToCurrentOrder() {
        cout << "\nUse 'Take Customer Order' to create a new order.\n";
    }

    void showMostOrderedItem() const {
        int maxCount = 0, maxIndex = -1;
        for (int i = 0; i < MENU_SIZE + 2; i++) {
            if (orderedCount[i] > maxCount) {
                maxCount = orderedCount[i];
                maxIndex = i;
            }
        }

        if (maxIndex == -1) {
            cout << "\nNo orders have been placed yet.\n";
            return;
        }

        MenuItem* item = nullptr;
        if (maxIndex < MENU_SIZE)
            item = const_cast<FoodItem*>(&foodMenu[maxIndex]);
        else
            item = const_cast<Beverage*>(&drinks[maxIndex - MENU_SIZE]);

        cout << "\nMost Ordered Item: " << item->getName()
             << "\nTotal Quantity: " << maxCount << "\n";
    }

    void showDailySales() const {
        cout << "\n============= DAILY SALES REPORT =============\n";
        cout << "Total Customers: " << totalCustomers << "\n";
        cout << "Total Sales: " << fixed << setprecision(2) << totalSales << " Tk\n";
        cout << "Average Sale: "
             << (totalCustomers ? totalSales / totalCustomers : 0.0)
             << " Tk\n";
        cout << "==============================================\n";
    }

    void showEmployeeDemo() const {
        Employee* staff[2];
        staff[0] = new Manager("Restaurant Manager", 101, 30000, 5000);
        staff[1] = new Cashier("Restaurant Cashier", 102, 150, 160);

        cout << "\n========== EMPLOYEE INFORMATION ==========\n";
        for (int i = 0; i < 2; i++) staff[i]->showRole();
        for (int i = 0; i < 2; i++) delete staff[i];
    }

    void run() {
        login();
        int choice;

        do {
            cout << "\n============== HELIX RESTAURANT ==============\n";
            cout << "1. Display Food Menu\n";
            cout << "2. Take Customer Order & Generate Bill\n";
            cout << "3. Search Food by ID\n";
            cout << "4. Search Food by Name\n";
            cout << "5. Most Ordered Item\n";
            cout << "6. Daily Sales Report\n";
            cout << "7. Employee Salary Demonstration\n";
            cout << "8. Exit\n";
            cout << "Enter your choice: ";

            if (!(cin >> choice)) {
                cin.clear();
                cin.ignore(numeric_limits<streamsize>::max(), '\n');
                cout << "Please enter a valid number.\n";
                continue;
            }

            switch (choice) {
                case 1:
                    displayMenu();
                    break;
                case 2:
                    takeOrder();
                    break;
                case 3: {
                    int id;
                    cout << "Enter item ID: ";
                    cin >> id;
                    searchFood(id);
                    break;
                }
                case 4: {
                    string name;
                    cout << "Enter exact item name: ";
                    getline(cin >> ws, name);
                    searchFood(name);
                    break;
                }
                case 5:
                    showMostOrderedItem();
                    break;
                case 6:
                    showDailySales();
                    break;
                case 7:
                    showEmployeeDemo();
                    break;
                case 8:
                    cout << "\nThank you for visiting HELIX Restaurant!\n";
                    break;
                default:
                    cout << "Invalid choice. Try again.\n";
            }
        } while (choice != 8);
    }
};

int main() {
    cout << fixed << setprecision(2);
    Restaurant restaurant;
    restaurant.run();
    return 0;
}
