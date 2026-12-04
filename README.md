// ============================================================
//  HELIX RESTAURANT MANAGEMENT SYSTEM  (OOP Project, C++)
//  Modules:
//   1. Customer Management      6. Discount Management
//   2. Food Menu Management     7. Search Information
//   3. Order Management         8. Generate Reports
//   4. Bill Management          9. Generate Bill (quick order + bill)
//   5. Staff Management        10. Exit
//  OOP concepts: encapsulation, inheritance, abstract classes,
//  polymorphism (virtual), constructor overloading, function
//  overloading, operator overloading (+=), friend function,
//  static member, dynamic memory (new/delete), STL vector.
// ============================================================
#include <bits/stdc++.h>
using namespace std;

const double VAT_RATE = 0.05;
const int MAX_ORDER_ITEMS = 100;

// ------------------------------------------------------------
//  Input helpers (safe input, no cin leftovers)
// ------------------------------------------------------------
string trim(const string& s) {
    size_t a = s.find_first_not_of(" \t\r\n");
    if (a == string::npos) return "";
    size_t b = s.find_last_not_of(" \t\r\n");
    return s.substr(a, b - a + 1);
}

string toLower(string s) {
    for (char& c : s) c = tolower((unsigned char)c);
    return s;
}

string readLine(const string& prompt) {
    string s;
    cout << prompt;
    if (!getline(cin, s)) {
        cout << "\nInput closed. Exiting program.\n";
        exit(0);
    }
    return trim(s);
}

string readNonEmpty(const string& prompt) {
    while (true) {
        string s = readLine(prompt);
        if (!s.empty()) return s;
        cout << "Input cannot be empty.\n";
    }
}

int readInt(const string& prompt, int lo, int hi) {
    while (true) {
        string s = readLine(prompt);
        try {
            size_t pos;
            int v = stoi(s, &pos);
            if (pos == s.size() && v >= lo && v <= hi) return v;
        } catch (...) {}
        cout << "Please enter a number between " << lo << " and " << hi << ".\n";
    }
}

double readDouble(const string& prompt, double lo, double hi) {
    while (true) {
        string s = readLine(prompt);
        try {
            size_t pos;
            double v = stod(s, &pos);
            if (pos == s.size() && v >= lo && v <= hi) return v;
        } catch (...) {}
        cout << "Please enter a number between " << lo << " and " << hi << ".\n";
    }
}

bool readYesNo(const string& prompt) {
    while (true) {
        string s = toLower(readLine(prompt + " (Y/N): "));
        if (s == "y" || s == "yes") return true;
        if (s == "n" || s == "no") return false;
        cout << "Please enter Y or N.\n";
    }
}

// ------------------------------------------------------------
//  Menu items  (abstract base + 2 derived classes)
// ------------------------------------------------------------
class MenuItem {
private:
    int id;
    string name;
    double price;
    double discountPercent;      // discount on this specific item

public:
    MenuItem() : id(0), name(""), price(0.0), discountPercent(0.0) {}
    MenuItem(int itemId, string itemName, double itemPrice)
        : id(itemId), name(itemName), price(itemPrice), discountPercent(0.0) {}

    int getId() const { return id; }
    string getName() const { return name; }
    double getPrice() const { return price; }
    double getDiscountPercent() const { return discountPercent; }
    double getDiscountedPrice() const { return price * (1.0 - discountPercent / 100.0); }

    void setPrice(double p) { if (p >= 0) price = p; }
    void setDiscountPercent(double d) { if (d >= 0 && d <= 100) discountPercent = d; }

    static void printHeader() {
        cout << left << setw(6) << "ID" << setw(22) << "Item Name"
             << setw(18) << "Category" << setw(12) << "Price(Tk)"
             << "Discount\n";
        cout << string(66, '-') << "\n";
    }

    void printRow(const string& category) const {
        cout << left << setw(6) << id << setw(22) << name
             << setw(18) << category
             << setw(12) << fixed << setprecision(2) << price;
        if (discountPercent > 0) cout << discountPercent << "% OFF";
        else cout << "-";
        cout << "\n";
    }

    virtual void displayDetails() const = 0;
    virtual string getCategory() const = 0;
    virtual ~MenuItem() {}
};

class FoodItem : public MenuItem {
private:
    string foodType;
public:
    FoodItem() : MenuItem(), foodType("Food") {}
    FoodItem(int id, string name, double price)
        : MenuItem(id, name, price), foodType("Food") {}
    FoodItem(int id, string name, double price, string type)
        : MenuItem(id, name, price), foodType(type) {}

    void displayDetails() const override { printRow(foodType); }
    string getCategory() const override { return foodType; }
};

class Beverage : public MenuItem {
private:
    bool chilled;
public:
    Beverage() : MenuItem(), chilled(false) {}
    Beverage(int id, string name, double price, bool isChilled)
        : MenuItem(id, name, price), chilled(isChilled) {}

    void displayDetails() const override {
        printRow(chilled ? "Chilled Drink" : "Beverage");
    }
    string getCategory() const override { return "Beverage"; }
};

// ------------------------------------------------------------
//  Employees (abstract base + Manager, Cashier, Waiter)
// ------------------------------------------------------------
class Employee {
private:
    string name;
    int employeeId;
public:
    Employee() : name(""), employeeId(0) {}
    Employee(string employeeName, int id) : name(employeeName), employeeId(id) {}

    string getName() const { return name; }
    int getEmployeeId() const { return employeeId; }

    virtual double calculateSalary() const = 0;
    virtual string getRole() const = 0;
    virtual void showRole() const {
        cout << left << setw(8) << getEmployeeId()
             << setw(24) << getName()
             << setw(12) << getRole()
             << fixed << setprecision(2) << calculateSalary() << " Tk\n";
    }
    virtual ~Employee() {}
};

class Manager : public Employee {
private:
    double monthlySalary;
    double bonus;
public:
    Manager(string name, int id, double salary, double extra)
        : Employee(name, id), monthlySalary(salary), bonus(extra) {}
    double calculateSalary() const override { return monthlySalary + bonus; }
    string getRole() const override { return "Manager"; }
};

class Cashier : public Employee {
private:
    double hourlyRate;
    int workingHours;
public:
    Cashier(string name, int id, double rate, int hours)
        : Employee(name, id), hourlyRate(rate), workingHours(hours) {}
    double calculateSalary() const override { return hourlyRate * workingHours; }
    string getRole() const override { return "Cashier"; }
};

class Waiter : public Employee {
private:
    double dailyWage;
    int workingDays;
public:
    Waiter(string name, int id, double wage, int days)
        : Employee(name, id), dailyWage(wage), workingDays(days) {}
    double calculateSalary() const override { return dailyWage * workingDays; }
    string getRole() const override { return "Waiter"; }
};

// ------------------------------------------------------------
//  Customer
// ------------------------------------------------------------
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
    void setPhone(const string& p) { phone = p; }

    void display() const {
        cout << "Customer ID : " << customerId
             << "\nName        : " << name
             << "\nPhone       : " << phone << "\n";
    }
};

// ------------------------------------------------------------
//  OrderItem / Order
// ------------------------------------------------------------
class OrderItem {
private:
    int itemId;
    string itemName;
    double unitPrice;        // original price
    double discountPercent;  // item discount at the time of ordering
    int quantity;
public:
    OrderItem() : itemId(0), itemName(""), unitPrice(0), discountPercent(0), quantity(0) {}
    OrderItem(int id, string name, double price, double disc, int qty)
        : itemId(id), itemName(name), unitPrice(price), discountPercent(disc), quantity(qty) {}

    int getItemId() const { return itemId; }
    string getItemName() const { return itemName; }
    double getUnitPrice() const { return unitPrice; }
    double getDiscountPercent() const { return discountPercent; }
    int getQuantity() const { return quantity; }
    double getOriginalTotal() const { return unitPrice * quantity; }
    double getTotal() const { return getOriginalTotal() * (1.0 - discountPercent / 100.0); }

    void setQuantity(int qty) { if (qty > 0) quantity = qty; }
};

class Order {
private:
    int orderId;
    Customer customer;
    vector<OrderItem> items;
    string status;           // Pending / Billed / Cancelled
public:
    Order() : orderId(0), customer(), status("Pending") {}
    Order(int id, const Customer& c) : orderId(id), customer(c), status("Pending") {}

    int getOrderId() const { return orderId; }
    const Customer& getCustomer() const { return customer; }
    int getItemCount() const { return (int)items.size(); }
    const OrderItem& getItem(int i) const { return items[i]; }
    string getStatus() const { return status; }
    void setStatus(const string& s) { status = s; }
    bool isEmpty() const { return items.empty(); }

    // operator overloading: order += item
    Order& operator+=(const OrderItem& newItem) {
        for (auto& it : items) {
            if (it.getItemId() == newItem.getItemId()) {
                it.setQuantity(it.getQuantity() + newItem.getQuantity());
                return *this;
            }
        }
        if ((int)items.size() < MAX_ORDER_ITEMS) items.push_back(newItem);
        else cout << "Order is full. Cannot add more items.\n";
        return *this;
    }

    bool removeItem(int itemId) {
        for (size_t i = 0; i < items.size(); i++) {
            if (items[i].getItemId() == itemId) {
                items.erase(items.begin() + i);
                return true;
            }
        }
        return false;
    }

    bool updateQuantity(int itemId, int newQty) {
        if (newQty <= 0) return false;
        for (auto& it : items) {
            if (it.getItemId() == itemId) { it.setQuantity(newQty); return true; }
        }
        return false;
    }

    double getSubtotal() const {            // after item discounts
        double t = 0;
        for (auto& it : items) t += it.getTotal();
        return t;
    }
    double getItemSavings() const {         // saved by item discounts
        double t = 0;
        for (auto& it : items) t += it.getOriginalTotal() - it.getTotal();
        return t;
    }

    string itemsSummary() const {
        string s;
        for (size_t i = 0; i < items.size(); i++) {
            if (i) s += ", ";
            s += items[i].getItemName() + " x" + to_string(items[i].getQuantity());
        }
        return s;
    }

    void showCart() const {
        if (isEmpty()) { cout << "\nCart is empty.\n"; return; }
        cout << "\n=================== ORDER #" << orderId << " ===================\n";
        cout << left << setw(6) << "ID" << setw(20) << "Item" << setw(6) << "Qty"
             << setw(10) << "Price" << setw(8) << "Disc" << "Total\n";
        cout << string(62, '-') << "\n";
        for (auto& it : items) {
            cout << left << setw(6) << it.getItemId() << setw(20) << it.getItemName()
                 << setw(6) << it.getQuantity()
                 << setw(10) << fixed << setprecision(2) << it.getUnitPrice();
            ostringstream d;
            d << fixed << setprecision(0) << it.getDiscountPercent() << "%";
            cout << setw(8) << d.str() << it.getTotal() << "\n";
        }
        cout << string(62, '-') << "\n";
        cout << "Subtotal: " << fixed << setprecision(2) << getSubtotal() << " Tk\n";
    }
};

// ------------------------------------------------------------
//  Bill
// ------------------------------------------------------------
class Bill {
private:
    int orderId;
    int customerId;
    string customerName;
    double subtotal;        // after item discounts
    double itemSavings;
    double bulkRate;
    double bulkDiscount;
    double vat;
    double grandTotal;
public:
    Bill() : orderId(0), customerId(0), customerName(""), subtotal(0),
             itemSavings(0), bulkRate(0), bulkDiscount(0), vat(0), grandTotal(0) {}

    static double bulkDiscountRate(double amount) {
        if (amount >= 5000) return 0.10;
        if (amount >= 3000) return 0.05;
        if (amount >= 1000) return 0.02;
        return 0.0;
    }

    void calculate(const Order& order) {
        orderId = order.getOrderId();
        customerId = order.getCustomer().getId();
        customerName = order.getCustomer().getName();
        subtotal = order.getSubtotal();
        itemSavings = order.getItemSavings();
        bulkRate = bulkDiscountRate(subtotal);
        bulkDiscount = subtotal * bulkRate;
        vat = subtotal * VAT_RATE;
        grandTotal = subtotal + vat - bulkDiscount;
    }

    int getOrderId() const { return orderId; }
    int getCustomerId() const { return customerId; }
    string getCustomerName() const { return customerName; }
    double getSubtotal() const { return subtotal; }
    double getVat() const { return vat; }
    double getTotalDiscount() const { return itemSavings + bulkDiscount; }
    double getGrandTotal() const { return grandTotal; }

    friend void displayBill(const Order& order, const Bill& bill);
};

void displayBill(const Order& order, const Bill& b) {
    const string line(60, '=');
    cout << "\n" << line << "\n";
    cout << "                 HELIX RESTAURANT\n";
    cout << "                  CUSTOMER RECEIPT\n";
    cout << line << "\n";
    cout << "Order ID    : " << b.orderId << "\n";
    order.getCustomer().display();
    cout << "\n" << left << setw(6) << "ID" << setw(20) << "Item" << setw(6) << "Qty"
         << setw(10) << "Price" << setw(8) << "Disc" << "Total\n";
    cout << string(60, '-') << "\n";
    for (int i = 0; i < order.getItemCount(); i++) {
        const OrderItem& it = order.getItem(i);
        ostringstream d;
        d << fixed << setprecision(0) << it.getDiscountPercent() << "%";
        cout << left << setw(6) << it.getItemId() << setw(20) << it.getItemName()
             << setw(6) << it.getQuantity()
             << setw(10) << fixed << setprecision(2) << it.getUnitPrice()
             << setw(8) << d.str() << it.getTotal() << "\n";
    }
    cout << string(60, '-') << "\n";
    cout << fixed << setprecision(2);
    cout << "Subtotal (after item discount) : " << b.subtotal << " Tk\n";
    cout << "  (Item discount saved         : " << b.itemSavings << " Tk)\n";
    cout << "VAT (5%)                       : " << b.vat << " Tk\n";
    ostringstream bl;
    bl << "Bulk Discount (" << fixed << setprecision(0) << b.bulkRate * 100 << "%)";
    cout << left << setw(31) << bl.str() << ": " << fixed << setprecision(2)
         << b.bulkDiscount << " Tk\n";
    cout << "GRAND TOTAL                    : " << b.grandTotal << " Tk\n";
    cout << line << "\n";
    cout << "       Thank you for visiting HELIX Restaurant!\n";
    cout << line << "\n";
}

// ------------------------------------------------------------
//  Restaurant  (controls everything)
// ------------------------------------------------------------
class Restaurant {
private:
    vector<MenuItem*> menu;
    vector<Employee*> staff;
    Customer customers[100]; // Object array for customer records
    int customerCount;
    vector<Order> orders;
    vector<Bill> bills;

    int nextMenuId, nextStaffId, nextCustomerId, nextOrderId;

    // ---------- lookups ----------
    MenuItem* findMenuItem(int id) {
        for (auto* m : menu) if (m->getId() == id) return m;
        return nullptr;
    }
    Customer* findCustomer(int id) {
        for (int i = 0; i < customerCount; i++) if (customers[i].getId() == id) return &customers[i];
        return nullptr;
    }
    Order* findOrder(int id) {
        for (auto& o : orders) if (o.getOrderId() == id) return &o;
        return nullptr;
    }
    const Bill* findBill(int orderId) const {
        for (auto& b : bills) if (b.getOrderId() == orderId) return &b;
        return nullptr;
    }
    Employee* findStaff(int id) {
        for (auto* e : staff) if (e->getEmployeeId() == id) return e;
        return nullptr;
    }
    bool nameExists(const string& name) const {
        for (auto* m : menu) if (toLower(m->getName()) == toLower(name)) return true;
        return false;
    }
    double orderAmount(const Order& o) const {
        const Bill* b = findBill(o.getOrderId());
        return b ? b->getGrandTotal() : o.getSubtotal();
    }

    void initializeData() {
        menu.push_back(new FoodItem(1, "Burger", 250, "Fast Food"));
        menu.push_back(new FoodItem(2, "Pizza", 650, "Fast Food"));
        menu.push_back(new FoodItem(3, "Fried Rice", 300, "Main Course"));
        menu.push_back(new FoodItem(4, "Chicken Fry", 220, "Snack"));
        menu.push_back(new FoodItem(5, "Pasta", 350, "Main Course"));
        menu.push_back(new FoodItem(6, "Sandwich", 180, "Snack"));
        menu.push_back(new FoodItem(7, "Ice Cream", 150, "Dessert"));
        menu.push_back(new FoodItem(8, "French Fries", 120, "Snack"));
        menu.push_back(new FoodItem(9, "Chicken Burger", 320, "Fast Food"));
        menu.push_back(new FoodItem(10, "Noodles", 280, "Main Course"));
        menu.push_back(new Beverage(11, "Coffee", 120, false));
        menu.push_back(new Beverage(12, "Cold Drinks", 50, true));

        staff.push_back(new Manager("Restaurant Manager", 101, 30000, 5000));
        staff.push_back(new Cashier("Restaurant Cashier", 102, 150, 160));
    }

    // ---------- shared screens ----------
    void displayMenu() const {
        cout << "\n=================== HELIX FOOD MENU ===================\n";
        MenuItem::printHeader();
        if (menu.empty()) cout << "(menu is empty)\n";
        for (auto* m : menu) m->displayDetails();
        cout << string(66, '-') << "\n";
    }

    void showCustomerList() const {
        cout << "\n================= CUSTOMER LIST =================\n";
        if (customerCount == 0) { cout << "No customers yet.\n"; return; }
        cout << left << setw(6) << "ID" << setw(24) << "Name"
             << setw(16) << "Phone" << "Orders\n";
        cout << string(56, '-') << "\n";
        for (int customerIndex = 0; customerIndex < customerCount; customerIndex++) {
            const Customer& c = customers[customerIndex];
            int cnt = 0;
            for (auto& o : orders)
                if (o.getCustomer().getId() == c.getId() && o.getStatus() != "Cancelled") cnt++;
            cout << left << setw(6) << c.getId() << setw(24) << c.getName()
                 << setw(16) << c.getPhone() << cnt << "\n";
        }
    }

    void showOrderList(const string& onlyStatus = "") const {
        cout << "\n======================= ORDER LIST =======================\n";
        cout << left << setw(8) << "Order" << setw(20) << "Customer"
             << setw(11) << "Status" << setw(14) << "Amount(Tk)" << "Items\n";
        cout << string(78, '-') << "\n";
        bool any = false;
        for (auto& o : orders) {
            if (!onlyStatus.empty() && o.getStatus() != onlyStatus) continue;
            any = true;
            cout << left << setw(8) << o.getOrderId()
                 << setw(20) << o.getCustomer().getName()
                 << setw(11) << o.getStatus()
                 << setw(14) << fixed << setprecision(2) << orderAmount(o)
                 << o.itemsSummary() << "\n";
        }
        if (!any) cout << "No orders found.\n";
    }

    // ---------- customer selection / order editing ----------
    Customer selectOrCreateCustomer() {
        cout << "\n1. New customer\n2. Existing customer\n";
        int c = readInt("Choose: ", 1, 2);
        if (c == 2 && customerCount > 0) {
            showCustomerList();
            while (true) {
                int id = readInt("Enter customer ID (0 = create new): ", 0, 1000000);
                if (id == 0) break;
                Customer* p = findCustomer(id);
                if (p) return *p;
                cout << "Customer not found.\n";
            }
        } else if (c == 2) {
            cout << "No existing customers. Creating a new one.\n";
        }
        return createCustomer();
    }

    Customer createCustomer() {
        string name = readNonEmpty("Enter customer name: ");
        string phone = readLine("Enter phone number (Enter to skip): ");
        Customer cu = phone.empty() ? Customer(nextCustomerId++, name)
                                    : Customer(nextCustomerId++, name, phone);
        if (customerCount >= 100) { cout << "Customer storage is full.\n"; return Customer(); }
        customers[customerCount++] = cu;
        cout << "Customer added. ID = " << cu.getId() << "\n";
        return cu;
    }

    void editOrder(Order& order) {
        int action = 0;
        while (action != 5) {
            cout << "\n---------- ORDER #" << order.getOrderId() << " ----------\n";
            cout << "1. Add Item\n2. Show Cart\n3. Remove Item\n4. Update Quantity\n5. Finish\n";
            action = readInt("Choose an option: ", 1, 5);

            if (action == 1) {
                displayMenu();
                int id = readInt("Enter item ID: ", 1, 1000000);
                MenuItem* item = findMenuItem(id);
                if (!item) { cout << "Invalid item ID.\n"; continue; }
                int qty = readInt("Enter quantity: ", 1, 1000);
                order += OrderItem(item->getId(), item->getName(), item->getPrice(),
                                   item->getDiscountPercent(), qty);
                cout << "Item added successfully.\n";
            } else if (action == 2) {
                order.showCart();
            } else if (action == 3) {
                if (order.isEmpty()) { cout << "Cart is empty.\n"; continue; }
                order.showCart();
                int id = readInt("Enter item ID to remove: ", 1, 1000000);
                cout << (order.removeItem(id) ? "Item removed.\n" : "Item not found in cart.\n");
            } else if (action == 4) {
                if (order.isEmpty()) { cout << "Cart is empty.\n"; continue; }
                order.showCart();
                int id = readInt("Enter item ID to update: ", 1, 1000000);
                int qty = readInt("Enter new quantity: ", 1, 1000);
                cout << (order.updateQuantity(id, qty) ? "Quantity updated.\n"
                                                       : "Item not found in cart.\n");
            }
        }
    }

    void generateBillFor(Order& order) {
        Bill bill;
        bill.calculate(order);
        order.setStatus("Billed");
        bills.push_back(bill);
        displayBill(order, bill);
    }

    // =========================================================
    //  1. CUSTOMER MANAGEMENT
    // =========================================================
    void customerMenu() {
        int ch;
        do {
            cout << "\n------- CUSTOMER MANAGEMENT -------\n"
                    "1. Add Customer\n2. View All Customers\n"
                    "3. View Customer Details & Order History\n"
                    "4. Update Customer Phone\n0. Back\n";
            ch = readInt("Enter choice: ", 0, 4);
            if (ch == 1) createCustomer();
            else if (ch == 2) showCustomerList();
            else if (ch == 3) {
                int id = readInt("Enter customer ID: ", 1, 1000000);
                Customer* c = findCustomer(id);
                if (!c) { cout << "Customer not found.\n"; continue; }
                showCustomerHistory(*c);
            } else if (ch == 4) {
                int id = readInt("Enter customer ID: ", 1, 1000000);
                Customer* c = findCustomer(id);
                if (!c) { cout << "Customer not found.\n"; continue; }
                c->setPhone(readNonEmpty("Enter new phone: "));
                // keep old orders' snapshot as is
                cout << "Phone updated.\n";
            }
        } while (ch != 0);
    }

    void showCustomerHistory(const Customer& c) const {
        cout << "\n";
        c.display();
        cout << "\nOrder history:\n";
        cout << left << setw(8) << "Order" << setw(11) << "Status"
             << setw(14) << "Amount(Tk)" << "Items\n";
        cout << string(70, '-') << "\n";
        double total = 0;
        bool any = false;
        for (auto& o : orders) {
            if (o.getCustomer().getId() != c.getId() || o.getStatus() == "Cancelled") continue;
            any = true;
            cout << left << setw(8) << o.getOrderId() << setw(11) << o.getStatus()
                 << setw(14) << fixed << setprecision(2) << orderAmount(o)
                 << o.itemsSummary() << "\n";
            if (o.getStatus() == "Billed") total += orderAmount(o);
        }
        if (!any) cout << "No orders yet.\n";
        else cout << "Total paid by this customer: " << total << " Tk\n";
    }

    // =========================================================
    //  2. FOOD MENU MANAGEMENT
    // =========================================================
    void foodMenuMenu() {
        int ch;
        do {
            cout << "\n------- FOOD MENU MANAGEMENT -------\n"
                    "1. Display Menu\n2. Add Food Item\n3. Add Beverage\n"
                    "4. Remove Item\n5. Update Item Price\n0. Back\n";
            ch = readInt("Enter choice: ", 0, 5);
            if (ch == 1) displayMenu();
            else if (ch == 2 || ch == 3) {
                string name = readNonEmpty("Enter item name: ");
                if (nameExists(name)) { cout << "An item with this name already exists.\n"; continue; }
                double price = readDouble("Enter price (Tk): ", 0, 1000000);
                if (ch == 2) {
                    string type = readLine("Enter category (e.g. Snack, Dessert; Enter = Food): ");
                    if (type.empty()) type = "Food";
                    menu.push_back(new FoodItem(nextMenuId, name, price, type));
                } else {
                    bool chilled = readYesNo("Is it a chilled drink?");
                    menu.push_back(new Beverage(nextMenuId, name, price, chilled));
                }
                cout << "Item added with ID " << nextMenuId++ << ".\n";
            } else if (ch == 4) {
                displayMenu();
                int id = readInt("Enter item ID to remove: ", 1, 1000000);
                bool done = false;
                for (size_t i = 0; i < menu.size(); i++) {
                    if (menu[i]->getId() == id) {
                        if (readYesNo("Remove '" + menu[i]->getName() + "'?")) {
                            delete menu[i];
                            menu.erase(menu.begin() + i);
                            cout << "Item removed from menu.\n";
                        } else cout << "Cancelled.\n";
                        done = true;
                        break;
                    }
                }
                if (!done) cout << "Item not found.\n";
            } else if (ch == 5) {
                displayMenu();
                int id = readInt("Enter item ID: ", 1, 1000000);
                MenuItem* m = findMenuItem(id);
                if (!m) { cout << "Item not found.\n"; continue; }
                m->setPrice(readDouble("Enter new price (Tk): ", 0, 1000000));
                cout << "Price updated.\n";
            }
        } while (ch != 0);
    }

    // =========================================================
    //  3. ORDER MANAGEMENT
    // =========================================================
    void orderMenu() {
        int ch;
        do {
            cout << "\n------- ORDER MANAGEMENT -------\n"
                    "1. Create New Order\n2. View All Orders\n3. View Order Details\n"
                    "4. Modify Pending Order\n5. Cancel Pending Order\n0. Back\n";
            ch = readInt("Enter choice: ", 0, 5);
            if (ch == 1) {
                Customer c = selectOrCreateCustomer();
                Order order(nextOrderId, c);
                editOrder(order);
                if (order.isEmpty()) { cout << "No items ordered. Order discarded.\n"; continue; }
                orders.push_back(order);
                cout << "Order #" << nextOrderId++ << " saved as Pending. "
                        "Generate its bill from Bill Management.\n";
            } else if (ch == 2) {
                showOrderList();
            } else if (ch == 3) {
                int id = readInt("Enter order ID: ", 1, 1000000);
                Order* o = findOrder(id);
                if (!o) { cout << "Order not found.\n"; continue; }
                o->getCustomer().display();
                cout << "Status      : " << o->getStatus() << "\n";
                o->showCart();
            } else if (ch == 4) {
                showOrderList("Pending");
                int id = readInt("Enter pending order ID: ", 1, 1000000);
                Order* o = findOrder(id);
                if (!o || o->getStatus() != "Pending") { cout << "No pending order with this ID.\n"; continue; }
                editOrder(*o);
                if (o->isEmpty()) { o->setStatus("Cancelled"); cout << "Order is empty, so it was cancelled.\n"; }
            } else if (ch == 5) {
                showOrderList("Pending");
                int id = readInt("Enter pending order ID: ", 1, 1000000);
                Order* o = findOrder(id);
                if (!o || o->getStatus() != "Pending") { cout << "No pending order with this ID.\n"; continue; }
                if (readYesNo("Cancel order #" + to_string(id) + "?")) {
                    o->setStatus("Cancelled");
                    cout << "Order cancelled.\n";
                }
            }
        } while (ch != 0);
    }

    // =========================================================
    //  4. BILL MANAGEMENT
    // =========================================================
    void billMenu() {
        int ch;
        do {
            cout << "\n------- BILL MANAGEMENT -------\n"
                    "1. Generate Bill for Pending Order\n2. View Bill by Order ID\n"
                    "3. View All Bills\n0. Back\n";
            ch = readInt("Enter choice: ", 0, 3);
            if (ch == 1) {
                showOrderList("Pending");
                int id = readInt("Enter pending order ID: ", 1, 1000000);
                Order* o = findOrder(id);
                if (!o) { cout << "Order not found.\n"; continue; }
                if (o->getStatus() != "Pending") { cout << "This order is " << o->getStatus() << ".\n"; continue; }
                generateBillFor(*o);
            } else if (ch == 2) {
                int id = readInt("Enter order ID: ", 1, 1000000);
                Order* o = findOrder(id);
                const Bill* b = findBill(id);
                if (!o || !b) { cout << "No bill found for this order.\n"; continue; }
                displayBill(*o, *b);
            } else if (ch == 3) {
                cout << "\n==================== ALL BILLS ====================\n";
                cout << left << setw(8) << "Order" << setw(22) << "Customer"
                     << setw(14) << "Discount" << setw(12) << "VAT" << "Grand Total\n";
                cout << string(66, '-') << "\n";
                if (bills.empty()) cout << "No bills yet.\n";
                for (auto& b : bills)
                    cout << left << setw(8) << b.getOrderId() << setw(22) << b.getCustomerName()
                         << setw(14) << fixed << setprecision(2) << b.getTotalDiscount()
                         << setw(12) << b.getVat() << b.getGrandTotal() << "\n";
            }
        } while (ch != 0);
    }

    // =========================================================
    //  5. STAFF MANAGEMENT
    // =========================================================
    void showStaff() const {
        cout << "\n================ STAFF LIST ================\n";
        cout << left << setw(8) << "ID" << setw(24) << "Name"
             << setw(12) << "Role" << "Salary\n";
        cout << string(55, '-') << "\n";
        if (staff.empty()) cout << "No staff.\n";
        for (auto* e : staff) e->showRole();   // polymorphism
    }

    void staffMenu() {
        int ch;
        do {
            cout << "\n------- STAFF MANAGEMENT -------\n"
                    "1. Add Staff\n2. Remove Staff\n3. View All Staff\n"
                    "4. Total Monthly Payroll\n0. Back\n";
            ch = readInt("Enter choice: ", 0, 4);
            if (ch == 1) {
                cout << "1. Manager\n2. Cashier\n3. Waiter\n";
                int t = readInt("Role: ", 1, 3);
                string name = readNonEmpty("Enter name: ");
                Employee* e = nullptr;
                if (t == 1) {
                    double s = readDouble("Monthly salary (Tk): ", 0, 10000000);
                    double b = readDouble("Bonus (Tk): ", 0, 10000000);
                    e = new Manager(name, nextStaffId, s, b);
                } else if (t == 2) {
                    double r = readDouble("Hourly rate (Tk): ", 0, 100000);
                    int h = readInt("Working hours (month): ", 0, 744);
                    e = new Cashier(name, nextStaffId, r, h);
                } else {
                    double w = readDouble("Daily wage (Tk): ", 0, 100000);
                    int d = readInt("Working days (month): ", 0, 31);
                    e = new Waiter(name, nextStaffId, w, d);
                }
                staff.push_back(e);
                cout << "Staff added. ID = " << nextStaffId++ << "\n";
            } else if (ch == 2) {
                showStaff();
                int id = readInt("Enter staff ID to remove: ", 1, 1000000);
                bool done = false;
                for (size_t i = 0; i < staff.size(); i++) {
                    if (staff[i]->getEmployeeId() == id) {
                        if (readYesNo("Remove " + staff[i]->getName() + "?")) {
                            delete staff[i];
                            staff.erase(staff.begin() + i);
                            cout << "Staff removed.\n";
                        } else cout << "Cancelled.\n";
                        done = true;
                        break;
                    }
                }
                if (!done) cout << "Staff not found.\n";
            } else if (ch == 3) {
                showStaff();
            } else if (ch == 4) {
                double total = 0;
                for (auto* e : staff) total += e->calculateSalary();
                cout << "Total staff: " << staff.size()
                     << " | Total payroll: " << fixed << setprecision(2) << total << " Tk\n";
            }
        } while (ch != 0);
    }

    // =========================================================
    //  6. DISCOUNT MANAGEMENT
    // =========================================================
    void discountMenu() {
        int ch;
        do {
            cout << "\n------- DISCOUNT MANAGEMENT -------\n"
                    "1. Add Discount on a Specific Food Item\n"
                    "2. Remove Discount from an Item\n"
                    "3. View Discounted Items\n"
                    "4. View Bulk (Bill Amount) Discount Rules\n0. Back\n";
            ch = readInt("Enter choice: ", 0, 4);
            if (ch == 1) {
                displayMenu();
                int id = readInt("Enter item ID: ", 1, 1000000);
                MenuItem* m = findMenuItem(id);
                if (!m) { cout << "Item not found.\n"; continue; }
                double d = readDouble("Discount percent (0-100): ", 0, 100);
                m->setDiscountPercent(d);
                cout << fixed << setprecision(2) << m->getName() << " now has " << d
                     << "% discount (new price " << m->getDiscountedPrice() << " Tk).\n";
            } else if (ch == 2) {
                int id = readInt("Enter item ID: ", 1, 1000000);
                MenuItem* m = findMenuItem(id);
                if (!m) { cout << "Item not found.\n"; continue; }
                m->setDiscountPercent(0);
                cout << "Discount removed from " << m->getName() << ".\n";
            } else if (ch == 3) {
                bool any = false;
                cout << "\n";
                MenuItem::printHeader();
                for (auto* m : menu)
                    if (m->getDiscountPercent() > 0) { m->displayDetails(); any = true; }
                if (!any) cout << "No discounted items.\n";
            } else if (ch == 4) {
                cout << "\nBulk discount (on subtotal):\n"
                        "  1000 Tk or more -> 2%\n"
                        "  3000 Tk or more -> 5%\n"
                        "  5000 Tk or more -> 10%\n"
                        "VAT: 5% on subtotal.\n";
            }
        } while (ch != 0);
    }

    // =========================================================
    //  7. SEARCH INFORMATION   (function overloading)
    // =========================================================
    void searchFood(int id) {
        MenuItem* m = findMenuItem(id);
        if (!m) { cout << "\nNo item found with this ID.\n"; return; }
        cout << "\nItem found:\n";
        MenuItem::printHeader();
        m->displayDetails();
    }

    void searchFood(const string& keyword) {
        bool found = false;
        string k = toLower(keyword);
        for (auto* m : menu) {
            if (toLower(m->getName()).find(k) != string::npos) {
                if (!found) { cout << "\n"; MenuItem::printHeader(); }
                m->displayDetails();
                found = true;
            }
        }
        if (!found) cout << "\nNo item found with this name.\n";
    }

    void searchCustomer(const string& keyword) const {
        string k = toLower(keyword);
        bool found = false;
        for (int customerIndex = 0; customerIndex < customerCount; customerIndex++) {
            const Customer& c = customers[customerIndex];
            if (toLower(c.getName()).find(k) != string::npos ||
                c.getPhone().find(keyword) != string::npos) {
                cout << "\n";
                showCustomerHistory(c);
                found = true;
            }
        }
        if (!found) cout << "\nNo customer found.\n";
    }

    void searchMenu() {
        int ch;
        do {
            cout << "\n------- SEARCH INFORMATION -------\n"
                    "1. Search Food by ID\n2. Search Food by Name\n"
                    "3. Search Customer (name or phone)\n4. Search Order by ID\n"
                    "5. Search Staff by Name\n0. Back\n";
            ch = readInt("Enter choice: ", 0, 5);
            if (ch == 1) searchFood(readInt("Enter item ID: ", 1, 1000000));
            else if (ch == 2) searchFood(readNonEmpty("Enter item name: "));
            else if (ch == 3) searchCustomer(readNonEmpty("Enter name or phone: "));
            else if (ch == 4) {
                int id = readInt("Enter order ID: ", 1, 1000000);
                Order* o = findOrder(id);
                if (!o) { cout << "Order not found.\n"; continue; }
                o->getCustomer().display();
                cout << "Status      : " << o->getStatus() << "\n";
                o->showCart();
            } else if (ch == 5) {
                string k = toLower(readNonEmpty("Enter staff name: "));
                bool found = false;
                for (auto* e : staff)
                    if (toLower(e->getName()).find(k) != string::npos) { e->showRole(); found = true; }
                if (!found) cout << "No staff found.\n";
            }
        } while (ch != 0);
    }

    // =========================================================
    //  8. REPORTS
    // =========================================================
    void customerOrderReport() const {
        cout << "\n=========================== CUSTOMER ORDER REPORT ===========================\n";
        cout << left << setw(6) << "CID" << setw(18) << "Customer" << setw(8) << "Order"
             << setw(11) << "Status" << setw(13) << "Amount(Tk)" << "Items\n";
        cout << string(80, '-') << "\n";
        bool any = false;
        double grand = 0;
        for (int customerIndex = 0; customerIndex < customerCount; customerIndex++) {
            const Customer& c = customers[customerIndex];
            double paid = 0;
            bool printedName = false;
            for (auto& o : orders) {
                if (o.getCustomer().getId() != c.getId() || o.getStatus() == "Cancelled") continue;
                any = true;
                cout << left << setw(6) << (printedName ? "" : to_string(c.getId()))
                     << setw(18) << (printedName ? "" : c.getName())
                     << setw(8) << o.getOrderId() << setw(11) << o.getStatus()
                     << setw(13) << fixed << setprecision(2) << orderAmount(o)
                     << o.itemsSummary() << "\n";
                printedName = true;
                if (o.getStatus() == "Billed") paid += orderAmount(o);
            }
            if (printedName) {
                cout << "      -> Total paid by " << c.getName() << ": " << paid << " Tk\n";
                grand += paid;
            }
        }
        if (!any) cout << "No orders yet.\n";
        else cout << string(80, '-') << "\nTotal received from all customers: " << grand << " Tk\n";
    }

    void salesSummary() const {
        double revenue = 0, vat = 0, disc = 0;
        for (auto& b : bills) {
            revenue += b.getGrandTotal();
            vat += b.getVat();
            disc += b.getTotalDiscount();
        }
        int pending = 0, cancelled = 0;
        for (auto& o : orders) {
            if (o.getStatus() == "Pending") pending++;
            if (o.getStatus() == "Cancelled") cancelled++;
        }
        cout << "\n============= DAILY SALES REPORT =============\n";
        cout << "Total Customers      : " << customerCount << "\n";
        cout << "Bills Generated      : " << bills.size() << "\n";
        cout << "Pending Orders       : " << pending << "\n";
        cout << "Cancelled Orders     : " << cancelled << "\n";
        cout << fixed << setprecision(2);
        cout << "Total Sales          : " << revenue << " Tk\n";
        cout << "Total VAT Collected  : " << vat << " Tk\n";
        cout << "Total Discount Given : " << disc << " Tk\n";
        cout << "Average Bill         : " << (bills.empty() ? 0.0 : revenue / bills.size()) << " Tk\n";
        cout << "==============================================\n";
    }

    void mostOrderedItem() const {
        map<string, int> count;
        for (auto& o : orders) {
            if (o.getStatus() == "Cancelled") continue;
            for (int i = 0; i < o.getItemCount(); i++)
                count[o.getItem(i).getItemName()] += o.getItem(i).getQuantity();
        }
        if (count.empty()) { cout << "\nNo orders have been placed yet.\n"; return; }
        vector<pair<string, int>> v(count.begin(), count.end());
        sort(v.begin(), v.end(), [](const pair<string, int>& a, const pair<string, int>& b) { return a.second > b.second; });
        cout << "\n-------- MOST ORDERED ITEMS --------\n";
        for (size_t i = 0; i < v.size() && i < 3; i++)
            cout << i + 1 << ". " << left << setw(20) << v[i].first
                 << "Qty: " << v[i].second << "\n";
    }

    void reportMenu() {
        int ch;
        do {
            cout << "\n------- GENERATE REPORTS -------\n"
                    "1. Customer-wise Order Report (who ordered what, how much)\n"
                    "2. Daily Sales Report\n3. Most Ordered Items\n"
                    "4. Staff & Payroll Report\n0. Back\n";
            ch = readInt("Enter choice: ", 0, 4);
            if (ch == 1) customerOrderReport();
            else if (ch == 2) salesSummary();
            else if (ch == 3) mostOrderedItem();
            else if (ch == 4) {
                showStaff();
                double total = 0;
                for (auto* e : staff) total += e->calculateSalary();
                cout << "Total payroll: " << fixed << setprecision(2) << total << " Tk\n";
            }
        } while (ch != 0);
    }

    // =========================================================
    //  9. GENERATE BILL (quick: take order and bill at once)
    // =========================================================
    void quickOrderAndBill() {
        Customer c = selectOrCreateCustomer();
        Order order(nextOrderId, c);
        editOrder(order);
        if (order.isEmpty()) { cout << "No items were ordered.\n"; return; }
        orders.push_back(order);
        Order& saved = orders.back();
        nextOrderId++;
        saved.showCart();
        if (readYesNo("\nProceed to generate bill?")) {
            generateBillFor(saved);
        } else {
            cout << "Bill not generated. Order #" << saved.getOrderId()
                 << " is kept as Pending (bill it later from Bill Management).\n";
        }
    }

    void login() const {
        cout << "============================================\n";
        cout << "       HELIX RESTAURANT MANAGEMENT\n";
        cout << "============================================\n";
        for (int attempt = 1; attempt <= 3; attempt++) {
            string u = readLine("Username: ");
            string p = readLine("Password: ");
            if (u == "helix" && p == "1234") {
                cout << "\nLogin successful. Welcome!\n";
                return;
            }
            cout << "Invalid username or password. (" << attempt << "/3)\n";
        }
        cout << "Too many failed attempts. Program closed.\n";
        exit(0);
    }

public:
    Restaurant() : customerCount(0), nextMenuId(13), nextStaffId(103), nextCustomerId(1), nextOrderId(1001) {
        initializeData();
    }

    Restaurant(const Restaurant&) = delete;
    Restaurant& operator=(const Restaurant&) = delete;

    ~Restaurant() {
        for (auto* m : menu) delete m;
        for (auto* e : staff) delete e;
    }

    void run() {
        login();
        int choice;
        do {
            cout << "\n============== HELIX RESTAURANT ==============\n"
                    " 1. Customer Management\n"
                    " 2. Food Menu Management\n"
                    " 3. Order Management\n"
                    " 4. Bill Management\n"
                    " 5. Staff Management\n"
                    " 6. Discount Management\n"
                    " 7. Search Information\n"
                    " 8. Generate Reports\n"
                    " 9. Generate Bill (Take Order & Bill Now)\n"
                    "10. Exit\n";
            choice = readInt("Enter your choice: ", 1, 10);
            switch (choice) {
                case 1: customerMenu(); break;
                case 2: foodMenuMenu(); break;
                case 3: orderMenu(); break;
                case 4: billMenu(); break;
                case 5: staffMenu(); break;
                case 6: discountMenu(); break;
                case 7: searchMenu(); break;
                case 8: reportMenu(); break;
                case 9: quickOrderAndBill(); break;
                case 10: cout << "\nThank you for visiting HELIX Restaurant!\n"; break;
            }
        } while (choice != 10);
    }
};

int main() {
    cout << fixed << setprecision(2);
    Restaurant restaurant;
    restaurant.run();
    return 0;
}
