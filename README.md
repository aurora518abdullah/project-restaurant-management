#include <iostream>
#include <iomanip>
#include <string>
#include <cctype>
using namespace std;

const int MAX_MENU = 100;
const int MAX_STAFF = 100;
const int MAX_CUSTOMERS = 200;
const int MAX_ORDERS = 300;
const int MAX_BILLS = 300;
const int MAX_ORDER_ITEMS = 50;
const double VAT_RATE = 0.05;

int readInt(string message, int low, int high) {
    int value;
    while (true) {
        cout << message;
        if (cin >> value && value >= low && value <= high) {
            cin.ignore(10000, '\n');
            return value;
        }
        cout << "Invalid input. Try again.\n";
        cin.clear();
        cin.ignore(10000, '\n');
    }
}

double readDouble(string message, double low, double high) {
    double value;
    while (true) {
        cout << message;
        if (cin >> value && value >= low && value <= high) {
            cin.ignore(10000, '\n');
            return value;
        }
        cout << "Invalid input. Try again.\n";
        cin.clear();
        cin.ignore(10000, '\n');
    }
}

string readText(string message) {
    string value;
    cout << message;
    getline(cin, value);
    while (value.empty()) {
        cout << "Input cannot be empty. Try again: ";
        getline(cin, value);
    }
    return value;
}

bool askYesNo(string message) {
    char answer;
    cout << message << " (Y/N): ";
    cin >> answer;
    cin.ignore(10000, '\n');
    return answer == 'Y' || answer == 'y';
}

string lowerText(string value) {
    for (int i = 0; i < (int)value.length(); i++)
        value[i] = (char)tolower((unsigned char)value[i]);
    return value;
}

// Abstract base class: MenuItem
class MenuItem {
private:
    int id;
    string name;
    double price;
    double discount;
public:
    MenuItem() : id(0), name(""), price(0), discount(0) {}
    MenuItem(int i, string n, double p) : id(i), name(n), price(p), discount(0) {}
    int getId() const { return id; }
    string getName() const { return name; }
    double getPrice() const { return price; }
    double getDiscount() const { return discount; }
    double getDiscountedPrice() const { return price - price * discount / 100.0; }
    void setPrice(double p) { if (p >= 0) price = p; }
    void setDiscount(double d) { if (d >= 0 && d <= 100) discount = d; }
    void printRow(string category) const {
        cout << left << setw(6) << id << setw(22) << name << setw(18) << category
             << setw(12) << fixed << setprecision(2) << price << discount << "%\n";
    }
    virtual void display() const = 0;
    virtual ~MenuItem() {}
};

class FoodItem : public MenuItem {
private:
    string category;
public:
    FoodItem() : MenuItem(), category("Food") {}
    FoodItem(int id, string name, double price) : MenuItem(id, name, price), category("Food") {}
    FoodItem(int id, string name, double price, string type) : MenuItem(id, name, price), category(type) {}
    void display() const { printRow(category); }
};

class Beverage : public MenuItem {
private:
    bool chilled;
public:
    Beverage() : MenuItem(), chilled(false) {}
    Beverage(int id, string name, double price, bool cold) : MenuItem(id, name, price), chilled(cold) {}
    void display() const { printRow(chilled ? "Chilled Drink" : "Beverage"); }
};

// Abstract base class: Employee
class Employee {
private:
    string name;
    int id;
public:
    Employee() : name(""), id(0) {}
    Employee(string n, int i) : name(n), id(i) {}
    string getName() const { return name; }
    int getId() const { return id; }
    virtual double calculateSalary() const = 0;
    virtual string getRole() const = 0;
    virtual void display() const {
        cout << left << setw(8) << id << setw(24) << name << setw(12) << getRole()
             << fixed << setprecision(2) << calculateSalary() << " Tk\n";
    }
    virtual ~Employee() {}
};

class Manager : public Employee {
private:
    double salary, bonus;
public:
    Manager(string n, int id, double s, double b) : Employee(n, id), salary(s), bonus(b) {}
    double calculateSalary() const { return salary + bonus; }
    string getRole() const { return "Manager"; }
};

class Cashier : public Employee {
private:
    double hourlyRate;
    int hours;
public:
    Cashier(string n, int id, double rate, int h) : Employee(n, id), hourlyRate(rate), hours(h) {}
    double calculateSalary() const { return hourlyRate * hours; }
    string getRole() const { return "Cashier"; }
};

class Waiter : public Employee {
private:
    double dailyWage;
    int days;
public:
    Waiter(string n, int id, double wage, int d) : Employee(n, id), dailyWage(wage), days(d) {}
    double calculateSalary() const { return dailyWage * days; }
    string getRole() const { return "Waiter"; }
};

class Customer {
private:
    int id;
    string name, phone;
public:
    Customer() : id(0), name("Guest"), phone("N/A") {}
    Customer(int i, string n) : id(i), name(n), phone("N/A") {}
    Customer(int i, string n, string p) : id(i), name(n), phone(p) {}
    int getId() const { return id; }
    string getName() const { return name; }
    string getPhone() const { return phone; }
    void setPhone(string p) { phone = p; }
    void display() const {
        cout << "Customer ID: " << id << "\nName: " << name << "\nPhone: " << phone << "\n";
    }
};

class OrderItem {
private:
    int id, quantity;
    string name;
    double price, discount;
public:
    OrderItem() : id(0), quantity(0), name(""), price(0), discount(0) {}
    OrderItem(int i, string n, double p, double d, int q)
        : id(i), quantity(q), name(n), price(p), discount(d) {}
    int getId() const { return id; }
    int getQuantity() const { return quantity; }
    string getName() const { return name; }
    double getPrice() const { return price; }
    double getDiscount() const { return discount; }
    double getTotal() const { return price * quantity * (1.0 - discount / 100.0); }
    double getOriginalTotal() const { return price * quantity; }
    void setQuantity(int q) { quantity = q; }
};

class Order {
private:
    int id;
    Customer customer;
    OrderItem items[MAX_ORDER_ITEMS];
    int itemCount;
    string status;
public:
    Order() : id(0), customer(), itemCount(0), status("Pending") {}
    Order(int i, Customer c) : id(i), customer(c), itemCount(0), status("Pending") {}
    int getId() const { return id; }
    Customer getCustomer() const { return customer; }
    int getItemCount() const { return itemCount; }
    OrderItem getItem(int i) const { return items[i]; }
    string getStatus() const { return status; }
    void setStatus(string s) { status = s; }
    bool isEmpty() const { return itemCount == 0; }
    // Operator overloading: add an item using order += item
    Order& operator+=(const OrderItem& item) {
        for (int i = 0; i < itemCount; i++) {
            if (items[i].getId() == item.getId()) {
                items[i].setQuantity(items[i].getQuantity() + item.getQuantity());
                return *this;
            }
        }
        if (itemCount < MAX_ORDER_ITEMS) items[itemCount++] = item;
        else cout << "Order is full.\n";
        return *this;
    }
    bool removeItem(int itemId) {
        for (int i = 0; i < itemCount; i++) {
            if (items[i].getId() == itemId) {
                for (int j = i; j < itemCount - 1; j++) items[j] = items[j + 1];
                itemCount--;
                return true;
            }
        }
        return false;
    }
    bool updateQuantity(int itemId, int q) {
        for (int i = 0; i < itemCount; i++)
            if (items[i].getId() == itemId) { items[i].setQuantity(q); return true; }
        return false;
    }
    double getSubtotal() const {
        double total = 0;
        for (int i = 0; i < itemCount; i++) total += items[i].getTotal();
        return total;
    }
    double getItemSavings() const {
        double total = 0;
        for (int i = 0; i < itemCount; i++) total += items[i].getOriginalTotal() - items[i].getTotal();
        return total;
    }
    string itemsSummary() const {
        string result;
        for (int i = 0; i < itemCount; i++) {
            if (i > 0) result += ", ";
            result += items[i].getName() + " x" + to_string(items[i].getQuantity());
        }
        return result;
    }
    void showCart() const {
        cout << "\nORDER #" << id << "\n";
        cout << left << setw(6) << "ID" << setw(22) << "Item" << setw(7) << "Qty"
             << setw(12) << "Price" << "Total\n";
        for (int i = 0; i < itemCount; i++)
            cout << left << setw(6) << items[i].getId() << setw(22) << items[i].getName()
                 << setw(7) << items[i].getQuantity() << setw(12) << fixed << setprecision(2)
                 << items[i].getPrice() << items[i].getTotal() << "\n";
        cout << "Subtotal: " << fixed << setprecision(2) << getSubtotal() << " Tk\n";
    }
};

class Bill {
private:
    int orderId, customerId;
    string customerName;
    double subtotal, itemSavings, bulkRate, bulkDiscount, vat, grandTotal;
public:
    Bill() : orderId(0), customerId(0), customerName(""), subtotal(0), itemSavings(0),
             bulkRate(0), bulkDiscount(0), vat(0), grandTotal(0) {}
    void calculate(const Order& order) {
        orderId = order.getId();
        customerId = order.getCustomer().getId();
        customerName = order.getCustomer().getName();
        subtotal = order.getSubtotal();
        itemSavings = order.getItemSavings();
        if (subtotal >= 5000) bulkRate = 0.10;
        else if (subtotal >= 3000) bulkRate = 0.05;
        else if (subtotal >= 1000) bulkRate = 0.02;
        else bulkRate = 0;
        bulkDiscount = subtotal * bulkRate;
        vat = subtotal * VAT_RATE;
        grandTotal = subtotal + vat - bulkDiscount;
    }
    int getOrderId() const { return orderId; }
    string getCustomerName() const { return customerName; }
    double getVat() const { return vat; }
    double getDiscount() const { return itemSavings + bulkDiscount; }
    double getGrandTotal() const { return grandTotal; }
    friend void displayBill(const Order& order, const Bill& bill);
};

void displayBill(const Order& order, const Bill& bill) {
    cout << "\n==============================================\n"
         << "             HELIX RESTAURANT\n"
         << "               CUSTOMER BILL\n"
         << "==============================================\n";
    order.getCustomer().display();
    order.showCart();
    cout << fixed << setprecision(2)
         << "Item savings: " << bill.itemSavings << " Tk\n"
         << "VAT (5%): " << bill.vat << " Tk\n"
         << "Bulk discount: " << bill.bulkDiscount << " Tk\n"
         << "GRAND TOTAL: " << bill.grandTotal << " Tk\n"
         << "==============================================\n";
}

class Restaurant {
private:
    MenuItem* menu[MAX_MENU];
    Employee* staff[MAX_STAFF];
    Customer customers[MAX_CUSTOMERS];
    Order orders[MAX_ORDERS];
    Bill bills[MAX_BILLS];
    int menuCount, staffCount, customerCount, orderCount, billCount;
    int nextMenuId, nextStaffId, nextCustomerId, nextOrderId;

    MenuItem* findMenuItem(int id) {
        for (int i = 0; i < menuCount; i++) if (menu[i]->getId() == id) return menu[i];
        return 0;
    }
    Customer* findCustomer(int id) {
        for (int i = 0; i < customerCount; i++) if (customers[i].getId() == id) return &customers[i];
        return 0;
    }
    Order* findOrder(int id) {
        for (int i = 0; i < orderCount; i++) if (orders[i].getId() == id) return &orders[i];
        return 0;
    }
    Bill* findBill(int id) {
        for (int i = 0; i < billCount; i++) if (bills[i].getOrderId() == id) return &bills[i];
        return 0;
    }
    bool nameExists(string name) {
        for (int i = 0; i < menuCount; i++)
            if (lowerText(menu[i]->getName()) == lowerText(name)) return true;
        return false;
    }
    double orderAmount(const Order& order) {
        Bill* bill = findBill(order.getId());
        return bill ? bill->getGrandTotal() : order.getSubtotal();
    }
    void initializeData() {
        menu[menuCount++] = new FoodItem(1, "Burger", 250, "Fast Food");
        menu[menuCount++] = new FoodItem(2, "Pizza", 650, "Fast Food");
        menu[menuCount++] = new FoodItem(3, "Fried Rice", 300, "Main Course");
        menu[menuCount++] = new FoodItem(4, "Chicken Fry", 220, "Snack");
        menu[menuCount++] = new FoodItem(5, "Pasta", 350, "Main Course");
        menu[menuCount++] = new FoodItem(6, "Sandwich", 180, "Snack");
        menu[menuCount++] = new FoodItem(7, "Ice Cream", 150, "Dessert");
        menu[menuCount++] = new FoodItem(8, "French Fries", 120, "Snack");
        menu[menuCount++] = new FoodItem(9, "Chicken Burger", 320, "Fast Food");
        menu[menuCount++] = new FoodItem(10, "Noodles", 280, "Main Course");
        menu[menuCount++] = new Beverage(11, "Coffee", 120, false);
        menu[menuCount++] = new Beverage(12, "Cold Drinks", 50, true);
        staff[staffCount++] = new Manager("Restaurant Manager", 101, 30000, 5000);
        staff[staffCount++] = new Cashier("Restaurant Cashier", 102, 150, 160);
    }
    void displayMenu() {
        cout << "\n================ FOOD MENU ================\n";
        cout << left << setw(6) << "ID" << setw(22) << "Name" << setw(18) << "Category"
             << setw(12) << "Price" << "Discount\n";
        for (int i = 0; i < menuCount; i++) menu[i]->display();
    }
    Customer createCustomer() {
        if (customerCount >= MAX_CUSTOMERS) { cout << "Customer storage full.\n"; return Customer(); }
        string name = readText("Customer name: ");
        string phone = readText("Phone: ");
        customers[customerCount] = Customer(nextCustomerId, name, phone);
        customerCount++;
        cout << "Customer created. ID: " << nextCustomerId << "\n";
        nextCustomerId++;
        return customers[customerCount - 1];
    }
    void showCustomers() {
        cout << "\nCUSTOMER LIST\n" << left << setw(7) << "ID" << setw(24) << "Name" << "Phone\n";
        for (int i = 0; i < customerCount; i++)
            cout << left << setw(7) << customers[i].getId() << setw(24) << customers[i].getName()
                 << customers[i].getPhone() << "\n";
        if (customerCount == 0) cout << "No customers yet.\n";
    }
    Customer selectCustomer() {
        cout << "1. New customer\n2. Existing customer\n";
        int choice = readInt("Choose: ", 1, 2);
        if (choice == 2 && customerCount > 0) {
            showCustomers();
            int id = readInt("Customer ID (0 for new): ", 0, 1000000);
            Customer* c = findCustomer(id);
            if (c) return *c;
            if (id != 0) cout << "Customer not found. Creating new customer.\n";
        }
        return createCustomer();
    }
    void showOrders(string filter = "") {
        cout << "\nORDER LIST\n" << left << setw(9) << "Order" << setw(22) << "Customer"
             << setw(13) << "Status" << setw(14) << "Amount" << "Items\n";
        bool found = false;
        for (int i = 0; i < orderCount; i++) {
            if (filter != "" && orders[i].getStatus() != filter) continue;
            found = true;
            cout << left << setw(9) << orders[i].getId() << setw(22) << orders[i].getCustomer().getName()
                 << setw(13) << orders[i].getStatus() << setw(14) << fixed << setprecision(2)
                 << orderAmount(orders[i]) << orders[i].itemsSummary() << "\n";
        }
        if (!found) cout << "No orders found.\n";
    }
    void editOrder(Order& order) {
        int action;
        do {
            cout << "\n1. Add item\n2. Show cart\n3. Remove item\n4. Update quantity\n5. Finish\n";
            action = readInt("Choose: ", 1, 5);
            if (action == 1) {
                displayMenu();
                int id = readInt("Item ID: ", 1, 1000000);
                MenuItem* item = findMenuItem(id);
                if (!item) { cout << "Item not found.\n"; continue; }
                int qty = readInt("Quantity: ", 1, 1000);
                order += OrderItem(item->getId(), item->getName(), item->getPrice(), item->getDiscount(), qty);
                cout << "Item added.\n";
            } else if (action == 2) order.showCart();
            else if (action == 3) {
                order.showCart();
                int id = readInt("Item ID to remove: ", 1, 1000000);
                cout << (order.removeItem(id) ? "Item removed.\n" : "Item not found.\n");
            } else if (action == 4) {
                order.showCart();
                int id = readInt("Item ID: ", 1, 1000000);
                int qty = readInt("New quantity: ", 1, 1000);
                cout << (order.updateQuantity(id, qty) ? "Quantity updated.\n" : "Item not found.\n");
            }
        } while (action != 5);
    }
    void generateBill(Order& order) {
        if (billCount >= MAX_BILLS) { cout << "Bill storage full.\n"; return; }
        Bill bill;
        bill.calculate(order);
        bills[billCount++] = bill;
        order.setStatus("Billed");
        displayBill(order, bill);
    }
    void customerMenu() {
        int ch;
        do {
            cout << "\n--- CUSTOMER MANAGEMENT ---\n1. Add customer\n2. View customers\n3. Customer details and order history\n4. Update phone\n0. Back\n";
            ch = readInt("Choice: ", 0, 4);
            if (ch == 1) createCustomer();
            else if (ch == 2) showCustomers();
            else if (ch == 3 || ch == 4) {
                int id = readInt("Customer ID: ", 1, 1000000);
                Customer* c = findCustomer(id);
                if (!c) { cout << "Customer not found.\n"; continue; }
                if (ch == 4) c->setPhone(readText("New phone: "));
                else {
                    c->display();
                    cout << "Order history:\n";
                    for (int i = 0; i < orderCount; i++)
                        if (orders[i].getCustomer().getId() == id) {
                            cout << "Order " << orders[i].getId() << " | " << orders[i].getStatus()
                                 << " | " << orderAmount(orders[i]) << " Tk | " << orders[i].itemsSummary() << "\n";
                        }
                }
            }
        } while (ch != 0);
    }
    void foodMenuMenu() {
        int ch;
        do {
            cout << "\n--- FOOD MENU MANAGEMENT ---\n1. Display menu\n2. Add food\n3. Add beverage\n4. Remove item\n5. Update price\n0. Back\n";
            ch = readInt("Choice: ", 0, 5);
            if (ch == 1) displayMenu();
            else if (ch == 2 || ch == 3) {
                if (menuCount >= MAX_MENU) { cout << "Menu storage full.\n"; continue; }
                string name = readText("Item name: ");
                if (nameExists(name)) { cout << "This item already exists.\n"; continue; }
                double price = readDouble("Price: ", 0, 1000000);
                if (ch == 2) {
                    string category = readText("Category: ");
                    menu[menuCount++] = new FoodItem(nextMenuId, name, price, category);
                } else {
                    bool chilled = askYesNo("Is it chilled?");
                    menu[menuCount++] = new Beverage(nextMenuId, name, price, chilled);
                }
                cout << "Item added. ID: " << nextMenuId++ << "\n";
            } else if (ch == 4) {
                displayMenu();
                int id = readInt("Item ID to remove: ", 1, 1000000);
                bool removed = false;
                for (int i = 0; i < menuCount; i++) if (menu[i]->getId() == id) {
                    if (askYesNo("Remove this item?")) {
                        delete menu[i];
                        for (int j = i; j < menuCount - 1; j++) menu[j] = menu[j + 1];
                        menuCount--; removed = true; cout << "Removed.\n";
                    }
                    break;
                }
                if (!removed) cout << "Item not removed or not found.\n";
            } else if (ch == 5) {
                displayMenu();
                int id = readInt("Item ID: ", 1, 1000000);
                MenuItem* item = findMenuItem(id);
                if (item) item->setPrice(readDouble("New price: ", 0, 1000000));
                else cout << "Item not found.\n";
            }
        } while (ch != 0);
    }
    void orderMenu() {
        int ch;
        do {
            cout << "\n--- ORDER MANAGEMENT ---\n1. Create order\n2. View all orders\n3. View order details\n4. Modify pending order\n5. Cancel pending order\n0. Back\n";
            ch = readInt("Choice: ", 0, 5);
            if (ch == 1) {
                if (orderCount >= MAX_ORDERS) { cout << "Order storage full.\n"; continue; }
                Customer c = selectCustomer();
                orders[orderCount] = Order(nextOrderId, c);
                editOrder(orders[orderCount]);
                if (!orders[orderCount].isEmpty()) {
                    cout << "Order saved. ID: " << nextOrderId << "\n";
                    orderCount++; nextOrderId++;
                } else cout << "Empty order discarded.\n";
            } else if (ch == 2) showOrders();
            else if (ch == 3 || ch == 4 || ch == 5) {
                if (ch == 4 || ch == 5) showOrders("Pending");
                int id = readInt("Order ID: ", 1, 1000000);
                Order* order = findOrder(id);
                if (!order) { cout << "Order not found.\n"; continue; }
                if (ch == 3) { order->getCustomer().display(); cout << "Status: " << order->getStatus() << "\n"; order->showCart(); }
                else if (order->getStatus() != "Pending") cout << "Only pending orders can be changed.\n";
                else if (ch == 4) editOrder(*order);
                else if (askYesNo("Cancel this order?")) order->setStatus("Cancelled");
            }
        } while (ch != 0);
    }
    void billMenu() {
        int ch;
        do {
            cout << "\n--- BILL MANAGEMENT ---\n1. Generate bill for pending order\n2. View bill by order ID\n3. View all bills\n0. Back\n";
            ch = readInt("Choice: ", 0, 3);
            if (ch == 1) {
                showOrders("Pending");
                int id = readInt("Order ID: ", 1, 1000000);
                Order* order = findOrder(id);
                if (order && order->getStatus() == "Pending") generateBill(*order);
                else cout << "Pending order not found.\n";
            } else if (ch == 2) {
                int id = readInt("Order ID: ", 1, 1000000);
                Order* order = findOrder(id); Bill* bill = findBill(id);
                if (order && bill) displayBill(*order, *bill);
                else cout << "Bill not found.\n";
            } else if (ch == 3) {
                cout << "\nALL BILLS\n";
                for (int i = 0; i < billCount; i++)
                    cout << "Order " << bills[i].getOrderId() << " | " << bills[i].getCustomerName()
                         << " | Discount: " << bills[i].getDiscount() << " | VAT: " << bills[i].getVat()
                         << " | Total: " << bills[i].getGrandTotal() << " Tk\n";
                if (billCount == 0) cout << "No bills yet.\n";
            }
        } while (ch != 0);
    }
    void staffMenu() {
        int ch;
        do {
            cout << "\n--- STAFF MANAGEMENT ---\n1. Add staff\n2. Remove staff\n3. View staff\n4. Total payroll\n0. Back\n";
            ch = readInt("Choice: ", 0, 4);
            if (ch == 1) {
                if (staffCount >= MAX_STAFF) { cout << "Staff storage full.\n"; continue; }
                cout << "1. Manager\n2. Cashier\n3. Waiter\n";
                int role = readInt("Role: ", 1, 3);
                string name = readText("Name: ");
                if (role == 1) {
                    double salary = readDouble("Monthly salary: ", 0, 10000000);
                    double bonus = readDouble("Bonus: ", 0, 10000000);
                    staff[staffCount++] = new Manager(name, nextStaffId, salary, bonus);
                } else if (role == 2) {
                    double rate = readDouble("Hourly rate: ", 0, 100000);
                    int hours = readInt("Monthly hours: ", 0, 744);
                    staff[staffCount++] = new Cashier(name, nextStaffId, rate, hours);
                } else {
                    double wage = readDouble("Daily wage: ", 0, 100000);
                    int days = readInt("Working days: ", 0, 31);
                    staff[staffCount++] = new Waiter(name, nextStaffId, wage, days);
                }
                cout << "Staff added. ID: " << nextStaffId++ << "\n";
            } else if (ch == 2) {
                for (int i = 0; i < staffCount; i++) staff[i]->display();
                int id = readInt("Staff ID to remove: ", 1, 1000000);
                bool removed = false;
                for (int i = 0; i < staffCount; i++) if (staff[i]->getId() == id) {
                    if (askYesNo("Remove this staff member?")) {
                        delete staff[i];
                        for (int j = i; j < staffCount - 1; j++) staff[j] = staff[j + 1];
                        staffCount--; removed = true;
                    }
                    break;
                }
                cout << (removed ? "Staff removed.\n" : "Staff not removed or not found.\n");
            } else if (ch == 3 || ch == 4) {
                double total = 0;
                for (int i = 0; i < staffCount; i++) {
                    staff[i]->display();
                    total += staff[i]->calculateSalary();
                }
                if (ch == 4) cout << "Total payroll: " << fixed << setprecision(2) << total << " Tk\n";
            }
        } while (ch != 0);
    }
    void discountMenu() {
        int ch;
        do {
            cout << "\n--- DISCOUNT MANAGEMENT ---\n1. Add item discount\n2. Remove item discount\n3. View discounted items\n4. View bulk discount rules\n0. Back\n";
            ch = readInt("Choice: ", 0, 4);
            if (ch == 1 || ch == 2) {
                displayMenu();
                int id = readInt("Item ID: ", 1, 1000000);
                MenuItem* item = findMenuItem(id);
                if (!item) cout << "Item not found.\n";
                else if (ch == 1) item->setDiscount(readDouble("Discount percent (0-100): ", 0, 100));
                else item->setDiscount(0);
            } else if (ch == 3) {
                bool found = false;
                for (int i = 0; i < menuCount; i++) if (menu[i]->getDiscount() > 0) { menu[i]->display(); found = true; }
                if (!found) cout << "No discounted items.\n";
            } else if (ch == 4) {
                cout << "1000 Tk or more: 2%\n3000 Tk or more: 5%\n5000 Tk or more: 10%\nVAT: 5%\n";
            }
        } while (ch != 0);
    }
    // Function overloading: search by ID and by name
    void searchFood(int id) {
        MenuItem* item = findMenuItem(id);
        if (item) item->display(); else cout << "Item not found.\n";
    }
    void searchFood(string name) {
        bool found = false;
        for (int i = 0; i < menuCount; i++)
            if (lowerText(menu[i]->getName()).find(lowerText(name)) != string::npos) { menu[i]->display(); found = true; }
        if (!found) cout << "Item not found.\n";
    }
    void searchMenu() {
        int ch;
        do {
            cout << "\n--- SEARCH INFORMATION ---\n1. Food by ID\n2. Food by name\n3. Customer by name\n4. Order by ID\n5. Staff by name\n0. Back\n";
            ch = readInt("Choice: ", 0, 5);
            if (ch == 1) searchFood(readInt("Food ID: ", 1, 1000000));
            else if (ch == 2) searchFood(readText("Food name: "));
            else if (ch == 3) {
                string key = lowerText(readText("Customer name: ")); bool found = false;
                for (int i = 0; i < customerCount; i++)
                    if (lowerText(customers[i].getName()).find(key) != string::npos) { customers[i].display(); found = true; }
                if (!found) cout << "Customer not found.\n";
            } else if (ch == 4) {
                int id = readInt("Order ID: ", 1, 1000000); Order* o = findOrder(id);
                if (o) { o->getCustomer().display(); cout << "Status: " << o->getStatus() << "\n"; o->showCart(); }
                else cout << "Order not found.\n";
            } else if (ch == 5) {
                string key = lowerText(readText("Staff name: ")); bool found = false;
                for (int i = 0; i < staffCount; i++) if (lowerText(staff[i]->getName()).find(key) != string::npos) { staff[i]->display(); found = true; }
                if (!found) cout << "Staff not found.\n";
            }
        } while (ch != 0);
    }
    void reportsMenu() {
        int ch;
        do {
            cout << "\n--- GENERATE REPORTS ---\n1. Customer-wise order report\n2. Daily sales report\n3. Most ordered item\n4. Staff and payroll report\n0. Back\n";
            ch = readInt("Choice: ", 0, 4);
            if (ch == 1) {
                for (int i = 0; i < customerCount; i++) {
                    cout << "\n" << customers[i].getName() << " (ID " << customers[i].getId() << ")\n";
                    for (int j = 0; j < orderCount; j++)
                        if (orders[j].getCustomer().getId() == customers[i].getId())
                            cout << "Order " << orders[j].getId() << " | " << orders[j].getStatus()
                                 << " | " << orderAmount(orders[j]) << " Tk | " << orders[j].itemsSummary() << "\n";
                }
            } else if (ch == 2) {
                double sales = 0, vat = 0, discount = 0;
                int pending = 0, cancelled = 0;
                for (int i = 0; i < billCount; i++) {
                    sales += bills[i].getGrandTotal();
                    vat += bills[i].getVat();
                    discount += bills[i].getDiscount();
                }
                for (int i = 0; i < orderCount; i++) {
                    if (orders[i].getStatus() == "Pending") pending++;
                    if (orders[i].getStatus() == "Cancelled") cancelled++;
                }
                cout << "\n============= DAILY SALES REPORT =============\n";
                cout << "Total Customers      : " << customerCount << "\n";
                cout << "Bills Generated      : " << billCount << "\n";
                cout << "Pending Orders       : " << pending << "\n";
                cout << "Cancelled Orders     : " << cancelled << "\n";
                cout << fixed << setprecision(2);
                cout << "Total Sales          : " << sales << " Tk\n";
                cout << "Total VAT Collected  : " << vat << " Tk\n";
                cout << "Total Discount Given : " << discount << " Tk\n";
                cout << "Average Bill         : " << (billCount == 0 ? 0.0 : sales / billCount) << " Tk\n";
                cout << "==============================================\n";
            } else if (ch == 3) {
                string topNames[3];
                int topCounts[3] = {0, 0, 0};
                for (int i = 0; i < orderCount; i++) {
                    if (orders[i].getStatus() == "Cancelled") continue;
                    for (int j = 0; j < orders[i].getItemCount(); j++) {
                        string itemName = orders[i].getItem(j).getName();
                        bool alreadySelected = false;
                        for (int k = 0; k < 3; k++)
                            if (topNames[k] == itemName) alreadySelected = true;
                        if (alreadySelected) continue;
                        int totalQuantity = 0;
                        for (int a = 0; a < orderCount; a++) {
                            if (orders[a].getStatus() == "Cancelled") continue;
                            for (int b = 0; b < orders[a].getItemCount(); b++)
                                if (orders[a].getItem(b).getName() == itemName)
                                    totalQuantity += orders[a].getItem(b).getQuantity();
                        }
                        for (int k = 0; k < 3; k++) {
                            if (totalQuantity > topCounts[k]) {
                                for (int m = 2; m > k; m--) {
                                    topCounts[m] = topCounts[m - 1];
                                    topNames[m] = topNames[m - 1];
                                }
                                topCounts[k] = totalQuantity;
                                topNames[k] = itemName;
                                break;
                            }
                        }
                    }
                }
                if (topCounts[0] == 0) cout << "No ordered items yet.\n";
                else {
                    cout << "\n-------- MOST ORDERED ITEMS --------\n";
                    for (int i = 0; i < 3; i++)
                        if (topCounts[i] > 0)
                            cout << i + 1 << ". " << topNames[i] << " | Quantity: " << topCounts[i] << "\n";
                }
            } else if (ch == 4) {
                double payroll = 0;
                for (int i = 0; i < staffCount; i++) { staff[i]->display(); payroll += staff[i]->calculateSalary(); }
                cout << "Total payroll: " << fixed << setprecision(2) << payroll << " Tk\n";
            }
        } while (ch != 0);
    }
    void quickOrderAndBill() {
        if (orderCount >= MAX_ORDERS) { cout << "Order storage full.\n"; return; }
        Customer c = selectCustomer();
        orders[orderCount] = Order(nextOrderId, c);
        editOrder(orders[orderCount]);
        if (orders[orderCount].isEmpty()) { cout << "No items ordered.\n"; return; }
        orderCount++;
        Order& order = orders[orderCount - 1];
        nextOrderId++;
        if (askYesNo("Generate bill now?")) generateBill(order);
        else cout << "Order saved as Pending.\n";
    }
public:
    Restaurant() : menuCount(0), staffCount(0), customerCount(0), orderCount(0), billCount(0),
                   nextMenuId(13), nextStaffId(103), nextCustomerId(1), nextOrderId(1001) {
        initializeData();
    }
    ~Restaurant() {
        for (int i = 0; i < menuCount; i++) delete menu[i];
        for (int i = 0; i < staffCount; i++) delete staff[i];
    }
    void run() {
        cout << "====================================\nHELIX RESTAURANT MANAGEMENT SYSTEM\n====================================\n";
        string username = readText("Username: ");
        string password = readText("Password: ");
        if (username != "helix" || password != "1234") { cout << "Login failed.\n"; return; }
        int choice;
        do {
            cout << "\n============== MAIN MENU ==============\n"
                 << "1. Customer Management\n2. Food Menu Management\n3. Order Management\n"
                 << "4. Bill Management\n5. Staff Management\n6. Discount Management\n"
                 << "7. Search Information\n8. Generate Reports\n9. Generate Bill (Quick Order)\n10. Exit\n";
            choice = readInt("Enter choice: ", 1, 10);
            if (choice == 1) customerMenu();
            else if (choice == 2) foodMenuMenu();
            else if (choice == 3) orderMenu();
            else if (choice == 4) billMenu();
            else if (choice == 5) staffMenu();
            else if (choice == 6) discountMenu();
            else if (choice == 7) searchMenu();
            else if (choice == 8) reportsMenu();
            else if (choice == 9) quickOrderAndBill();
        } while (choice != 10);
        cout << "Thank you for using HELIX Restaurant Management System.\n";
    }
};

int main() {
    Restaurant restaurant;
    restaurant.run();
    return 0;
}
