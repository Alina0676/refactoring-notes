# 📚 Comprehensive Refactoring Techniques Guide

> A beginner-friendly reference for developers learning and applying refactoring patterns.

---

## 📋 Table of Contents

- [Introduction to Refactoring](#introduction-to-refactoring)
- [When to Refactor](#when-to-refactor)
- [Refactoring Best Practices](#refactoring-best-practices)
- **Refactoring Techniques**
  1. [Extract Method](#1-extract-method)
  2. [Inline Method](#2-inline-method)
  3. [Replace Temp with Query](#3-replace-temp-with-query)
  4. [Replace Method with Method Object](#4-replace-method-with-method-object)
  5. [Move Method / Field](#5-move-method--field)
  6. [Extract Class](#6-extract-class)
  7. [Inline Class](#7-inline-class)
  8. [Remove Middle Man](#8-remove-middle-man)
  9. [Replace Type Code with State/Strategy](#9-replace-type-code-with-statestrategy)
  10. [Decompose Conditional](#10-decompose-conditional)
  11. [Replace Conditional with Polymorphism](#11-replace-conditional-with-polymorphism)
  12. [Replace Constructor with Factory Method](#12-replace-constructor-with-factory-method)
  13. [Replace Error Code with Exception](#13-replace-error-code-with-exception)
  14. [Pull Up Field / Method](#14-pull-up-field--method)
  15. [Push Down Field / Method](#15-push-down-field--method)
  16. [Form Template Method](#16-form-template-method)
- [Quick Reference Guide](#quick-reference-guide)
- [Conclusion and Next Steps](#conclusion-and-next-steps)

---

## Introduction to Refactoring

**Refactoring** is the process of restructuring existing code without changing its external behavior. Think of it like reorganizing your room — everything still works the same way, but it is now cleaner, easier to navigate, and simpler to maintain.

### 🤔 Why Does Refactoring Matter?

| Problem Without Refactoring | Benefit With Refactoring |
|---|---|
| Hard to read and understand | Clear, self-documenting code |
| Slow to add new features | Easy to extend and modify |
| Bugs are hard to find | Bugs become obvious and isolated |
| Code duplication everywhere | Single source of truth |
| Growing technical debt | Sustainable, clean codebase |

### 🎯 Core Benefits

- **Readability** — Code reads like well-written prose
- **Maintainability** — Future changes become cheaper and faster
- **Reliability** — Cleaner code has fewer hidden bugs
- **Collaboration** — Team members understand each other's code faster
- **Confidence** — Developers can make changes without fear of breaking things

> 💡 **Key Insight**: Refactoring is not about making code "pretty." It is an investment that pays dividends every time someone reads or modifies the code in the future.

---

## When to Refactor

### ✅ Good Times to Refactor

- **Before adding a new feature** — Clean up the code you are about to touch
- **After you understand something better** — You now know a simpler way to express the same idea
- **During code review** — Reviewers often spot refactoring opportunities
- **When fixing a bug** — Clean up the area while you are already there
- **When tests are green** — Refactor from a stable, passing state

### 🚩 Code Smells That Signal "Refactor Now"

- Long methods (more than 20–30 lines)
- Duplicate code in multiple places
- Large classes doing too many things
- Long chains of method calls (`a.b().c().d()`)
- Nested if/switch statements 4+ levels deep
- Methods with 5+ parameters
- Comments explaining *what* the code does (the code should explain itself)

### ❌ When NOT to Refactor

- When you are against a tight deadline (schedule it for later instead)
- When existing code has no tests (write tests first)
- When the code will be deleted soon

---

## Refactoring Best Practices

1. **Always have tests before refactoring.** Tests are your safety net — they tell you when you accidentally broke something.
2. **Make small steps.** Each refactoring should be a tiny, verifiable change.
3. **Run tests after every step.** Do not batch up 10 refactorings before checking if things still work.
4. **Use your IDE's refactoring tools.** Modern IDEs (IntelliJ, VS Code, PyCharm) automate many of these steps safely.
5. **Commit frequently.** Small commits make it easy to revert a bad step.
6. **Refactor one thing at a time.** Do not add features and refactor in the same commit.

---

## 1. Extract Method

### 📖 Overview

Extract Method is one of the most commonly used refactoring techniques. When you have a block of code inside a method that you can group together and name meaningfully, you pull it out into its own method. The new method name describes the *intent* — what the code is doing — rather than the *mechanics* of how it does it.

Think of it like writing an essay: instead of one long paragraph that covers everything, you break it into focused paragraphs, each with a clear topic.

### 🔴 The Problem

Long methods are hard to read, hard to test, and hard to reuse. When you see a block of code with a comment explaining what it does, that is a strong signal: the comment should become the method name.

---

#### Before — JavaScript

```javascript
// BAD: One long method doing too many things
function printOrderSummary(order) {
  // Print header
  console.log("=".repeat(40));
  console.log(`Order #${order.id}`);
  console.log(`Date: ${order.date}`);
  console.log("=".repeat(40));

  // Calculate and print totals
  let subtotal = 0;
  for (const item of order.items) {
    subtotal += item.price * item.quantity;
    console.log(`${item.name}: $${item.price} x ${item.quantity}`);
  }
  const tax = subtotal * 0.1;
  const total = subtotal + tax;
  console.log(`Subtotal: $${subtotal.toFixed(2)}`);
  console.log(`Tax (10%): $${tax.toFixed(2)}`);
  console.log(`Total: $${total.toFixed(2)}`);

  // Print footer
  console.log("=".repeat(40));
  console.log("Thank you for your order!");
  console.log("=".repeat(40));
}
```

#### After — JavaScript

```javascript
// GOOD: Each method has one clear responsibility
function printOrderSummary(order) {
  printOrderHeader(order);
  printOrderItems(order);
  printOrderFooter();
}

function printOrderHeader(order) {
  console.log("=".repeat(40));
  console.log(`Order #${order.id}`);
  console.log(`Date: ${order.date}`);
  console.log("=".repeat(40));
}

function printOrderItems(order) {
  let subtotal = 0;
  for (const item of order.items) {
    subtotal += item.price * item.quantity;
    console.log(`${item.name}: $${item.price} x ${item.quantity}`);
  }
  const tax = subtotal * 0.1;
  const total = subtotal + tax;
  console.log(`Subtotal: $${subtotal.toFixed(2)}`);
  console.log(`Tax (10%): $${tax.toFixed(2)}`);
  console.log(`Total: $${total.toFixed(2)}`);
}

function printOrderFooter() {
  console.log("=".repeat(40));
  console.log("Thank you for your order!");
  console.log("=".repeat(40));
}
```

---

#### Before — Java

```java
// BAD: Hard to understand what each section is doing
public void generateReport(Employee employee) {
    // Print employee header
    System.out.println("---Employee Report---");
    System.out.println("Name: " + employee.getName());
    System.out.println("Department: " + employee.getDepartment());

    // Calculate bonus
    double bonus = 0;
    if (employee.getYearsOfService() > 5) {
        bonus = employee.getSalary() * 0.1;
    } else {
        bonus = employee.getSalary() * 0.05;
    }
    System.out.println("Bonus: $" + bonus);
}
```

#### After — Java

```java
// GOOD: Each method communicates its purpose clearly
public void generateReport(Employee employee) {
    printEmployeeHeader(employee);
    printBonusInfo(employee);
}

private void printEmployeeHeader(Employee employee) {
    System.out.println("---Employee Report---");
    System.out.println("Name: " + employee.getName());
    System.out.println("Department: " + employee.getDepartment());
}

private void printBonusInfo(Employee employee) {
    double bonus = calculateBonus(employee);
    System.out.println("Bonus: $" + bonus);
}

private double calculateBonus(Employee employee) {
    return employee.getYearsOfService() > 5
        ? employee.getSalary() * 0.1
        : employee.getSalary() * 0.05;
}
```

---

#### Before — Python

```python
# BAD: Long method that's hard to scan
def process_student_data(students):
    # Validate students
    valid_students = []
    for s in students:
        if s.get('name') and s.get('grade') is not None:
            valid_students.append(s)
        else:
            print(f"Skipping invalid record: {s}")

    # Calculate averages
    total = sum(s['grade'] for s in valid_students)
    average = total / len(valid_students) if valid_students else 0

    # Print results
    print(f"Valid students: {len(valid_students)}")
    print(f"Class average: {average:.1f}")
```

#### After — Python

```python
# GOOD: Each method is focused and reusable
def process_student_data(students):
    valid_students = validate_students(students)
    average = calculate_average_grade(valid_students)
    print_results(valid_students, average)

def validate_students(students):
    valid = []
    for s in students:
        if s.get('name') and s.get('grade') is not None:
            valid.append(s)
        else:
            print(f"Skipping invalid record: {s}")
    return valid

def calculate_average_grade(students):
    if not students:
        return 0
    return sum(s['grade'] for s in students) / len(students)

def print_results(students, average):
    print(f"Valid students: {len(students)}")
    print(f"Class average: {average:.1f}")
```

### 🚩 When to Use Extract Method

- A method is longer than you can see on one screen (>20-30 lines)
- You wrote a comment above a block of code explaining what it does
- The same block of code appears in more than one place
- You want to test a specific piece of logic in isolation
- A method does more than one thing

### 📋 Step-by-Step Implementation

1. Identify the block of code you want to extract
2. Check which local variables the block reads (these become parameters)
3. Check which local variables the block modifies (these become return values)
4. Create a new method with a descriptive name
5. Copy the block into the new method, adjusting for parameters and return values
6. Replace the original block with a call to the new method
7. Run your tests

### ⚖️ Benefits and Trade-offs

**Pros:**
- Methods are smaller and easier to understand at a glance
- Extracted methods can be reused elsewhere
- Easier to test individual pieces of logic
- Code becomes self-documenting

**Cons:**
- Can lead to too many tiny methods if overdone
- Navigation between methods requires jumping around the file

---

## 2. Inline Method

### 📖 Overview

Inline Method is the reverse of Extract Method. Sometimes a method body is as clear as its name, or the method has become so trivial after other refactorings that the indirection is no longer helpful. In those cases, you replace calls to the method with the method's body directly.

### 🔴 The Problem

Over-extraction leads to methods that add no value — they just delegate to another method with no added clarity or abstraction.

---

#### Before — JavaScript

```javascript
// BAD: moreThanFiveItems() adds no clarity over the direct check
function getShippingLabel(order) {
  if (moreThanFiveItems(order)) {
    return "BULK_SHIPPING";
  }
  return "STANDARD_SHIPPING";
}

// This method is too trivial to justify its existence
function moreThanFiveItems(order) {
  return order.items.length > 5;
}
```

#### After — JavaScript

```javascript
// GOOD: The condition is clear enough without a helper method
function getShippingLabel(order) {
  if (order.items.length > 5) {
    return "BULK_SHIPPING";
  }
  return "STANDARD_SHIPPING";
}
```

---

#### Before — Java

```java
// BAD: isAdult() wraps a single obvious comparison
public String getTicketPrice(Person person) {
    if (isAdult(person)) {
        return "Full price";
    }
    return "Child price";
}

private boolean isAdult(Person person) {
    return person.getAge() >= 18;
}
```

#### After — Java

```java
// GOOD: Inline the trivial check — it reads perfectly well
public String getTicketPrice(Person person) {
    if (person.getAge() >= 18) {
        return "Full price";
    }
    return "Child price";
}
```

---

#### Before — Python

```python
# BAD: has_discount() wraps a single obvious check
def calculate_final_price(customer, price):
    if has_discount(customer):
        return price * 0.9
    return price

def has_discount(customer):
    return customer.is_member
```

#### After — Python

```python
# GOOD: Inline — the condition is self-explanatory
def calculate_final_price(customer, price):
    if customer.is_member:
        return price * 0.9
    return price
```

### 🚩 When to Use Inline Method

- The method body is as readable as the method name
- The method is used in only one place and adds no reuse value
- A method that once did meaningful work is now just a single-line delegation
- You are eliminating unnecessary indirection in an over-engineered design

### 📋 Step-by-Step Implementation

1. Check the method is not polymorphic (i.e., not overridden in subclasses)
2. Find all call sites of the method
3. For each call site, replace the call with the method body
4. Adjust parameters as needed
5. Delete the original method
6. Run your tests

### ⚖️ Benefits and Trade-offs

**Pros:**
- Reduces unnecessary indirection
- Makes code flow easier to follow in one place

**Cons:**
- Can make methods longer if inlined in multiple places
- Loses the named abstraction (the method name was documentation)

> ⚠️ **Do NOT inline** if the method is used in many places, if it is part of an interface, or if future overrides are expected.

---

## 3. Replace Temp with Query

### 📖 Overview

Replace Temp with Query removes a local variable that stores the result of an expression, replacing it with a method call. Instead of computing something once and storing it in a variable, you extract the computation into a method that can be called whenever needed.

### 🔴 The Problem

Temporary variables are only visible within a method. If you replace them with a method, the calculation becomes reusable and the method becomes shorter and cleaner.

---

#### Before — JavaScript

```javascript
// BAD: temp variable 'basePrice' is only used locally
function calculateOrderTotal(order) {
  // Temp variable — what if we need this logic elsewhere?
  const basePrice = order.quantity * order.itemPrice;

  if (basePrice > 1000) {
    return basePrice * 0.95;
  }
  return basePrice * 0.98;
}
```

#### After — JavaScript

```javascript
// GOOD: Logic is captured in a reusable method
function calculateOrderTotal(order) {
  if (getBasePrice(order) > 1000) {
    return getBasePrice(order) * 0.95;
  }
  return getBasePrice(order) * 0.98;
}

function getBasePrice(order) {
  return order.quantity * order.itemPrice;
}
```

---

#### Before — Java

```java
// BAD: temp variable 'discount' is only visible in this method
public double getFinalPrice(Product product, int quantity) {
    double basePrice = product.getPrice() * quantity;
    double discount = basePrice > 500 ? 0.1 : 0.05;
    return basePrice - (basePrice * discount);
}
```

#### After — Java

```java
// GOOD: Both calculations are now reusable queries
public double getFinalPrice(Product product, int quantity) {
    return getBasePrice(product, quantity) * (1 - getDiscountRate(product, quantity));
}

private double getBasePrice(Product product, int quantity) {
    return product.getPrice() * quantity;
}

private double getDiscountRate(Product product, int quantity) {
    return getBasePrice(product, quantity) > 500 ? 0.1 : 0.05;
}
```

---

#### Before — Python

```python
# BAD: temp variable only used locally
def get_price_with_tax(item, quantity):
    subtotal = item.price * quantity
    tax = subtotal * 0.15
    return subtotal + tax
```

#### After — Python

```python
# GOOD: Both calculations promoted to reusable methods
def get_price_with_tax(item, quantity):
    return get_subtotal(item, quantity) + get_tax(item, quantity)

def get_subtotal(item, quantity):
    return item.price * quantity

def get_tax(item, quantity):
    return get_subtotal(item, quantity) * 0.15
```

### 🚩 When to Use Replace Temp with Query

- The same calculation is needed in multiple methods
- The method is long and breaking out the computation would clarify it
- You want to apply Extract Method but the method has too many temporary variables making it complicated

### 📋 Step-by-Step Implementation

1. Identify the temporary variable and the expression that assigns it
2. Extract the expression into a new method
3. Replace all uses of the temp variable with calls to the new method
4. Remove the temp variable declaration
5. Run your tests

### ⚖️ Benefits and Trade-offs

**Pros:**
- Enables further Extract Method refactorings
- Computation becomes reusable
- Methods are easier to read without intermediate variables

**Cons:**
- Slight performance overhead if the computation is expensive and called multiple times (consider memoization/caching in that case)

---

## 4. Replace Method with Method Object

### 📖 Overview

Sometimes a method is so long and uses so many local variables that Extract Method is hard to apply — the variables are intertwined and passing them all as parameters would be messy. The solution: turn the entire method into its own class. Each local variable becomes a field, and you can then freely apply Extract Method within the new class.

### 🔴 The Problem

A long, complex method with many interrelated local variables that resists decomposition because extracting sub-methods would require too many parameters.

---

#### Before — JavaScript

```javascript
// BAD: Complex calculation with many interrelated variables — hard to decompose
function calculatePayroll(employee) {
  const baseSalary = employee.hoursWorked * employee.hourlyRate;
  const overtimeHours = Math.max(0, employee.hoursWorked - 40);
  const overtimePay = overtimeHours * employee.hourlyRate * 1.5;
  const grossPay = baseSalary + overtimePay;
  const federalTax = grossPay * 0.22;
  const stateTax = grossPay * 0.05;
  const socialSecurity = grossPay * 0.062;
  const medicare = grossPay * 0.0145;
  const totalDeductions = federalTax + stateTax + socialSecurity + medicare;
  const netPay = grossPay - totalDeductions;
  return { grossPay, totalDeductions, netPay };
}
```

#### After — JavaScript

```javascript
// GOOD: All variables become fields — easy to decompose further
class PayrollCalculator {
  constructor(employee) {
    this.employee = employee;
  }

  compute() {
    return {
      grossPay: this.grossPay(),
      totalDeductions: this.totalDeductions(),
      netPay: this.netPay(),
    };
  }

  baseSalary() {
    return this.employee.hoursWorked * this.employee.hourlyRate;
  }

  overtimeHours() {
    return Math.max(0, this.employee.hoursWorked - 40);
  }

  overtimePay() {
    return this.overtimeHours() * this.employee.hourlyRate * 1.5;
  }

  grossPay() {
    return this.baseSalary() + this.overtimePay();
  }

  totalDeductions() {
    const gross = this.grossPay();
    return gross * (0.22 + 0.05 + 0.062 + 0.0145);
  }

  netPay() {
    return this.grossPay() - this.totalDeductions();
  }
}

// Usage
function calculatePayroll(employee) {
  return new PayrollCalculator(employee).compute();
}
```

---

#### Before — Python

```python
# BAD: All these local variables make extraction painful
def calculate_loan_payment(principal, annual_rate, years, extra_payment):
    monthly_rate = annual_rate / 12 / 100
    num_payments = years * 12
    monthly_payment = principal * (monthly_rate * (1 + monthly_rate) ** num_payments) \
                      / ((1 + monthly_rate) ** num_payments - 1)
    total_with_extra = (monthly_payment + extra_payment) * num_payments
    total_interest = total_with_extra - principal
    savings = (monthly_payment * num_payments) - total_with_extra
    return monthly_payment, total_interest, savings
```

#### After — Python

```python
# GOOD: Each concept is now its own clear method
class LoanCalculator:
    def __init__(self, principal, annual_rate, years, extra_payment):
        self.principal = principal
        self.monthly_rate = annual_rate / 12 / 100
        self.num_payments = years * 12
        self.extra_payment = extra_payment

    def compute(self):
        return self.monthly_payment(), self.total_interest(), self.savings()

    def monthly_payment(self):
        r, n = self.monthly_rate, self.num_payments
        return self.principal * (r * (1 + r) ** n) / ((1 + r) ** n - 1)

    def total_paid_with_extra(self):
        return (self.monthly_payment() + self.extra_payment) * self.num_payments

    def total_interest(self):
        return self.total_paid_with_extra() - self.principal

    def savings(self):
        return (self.monthly_payment() * self.num_payments) - self.total_paid_with_extra()

# Usage
def calculate_loan_payment(principal, annual_rate, years, extra_payment):
    return LoanCalculator(principal, annual_rate, years, extra_payment).compute()
```

### 🚩 When to Use Replace Method with Method Object

- A method is very long (50+ lines) and has many local variables
- You want to apply Extract Method but it would require too many parameters
- The method represents a complex algorithm or calculation
- You want to be able to subclass or override parts of the algorithm

### 📋 Step-by-Step Implementation

1. Create a new class named after the method
2. Add a field for the object that previously contained the method (if applicable)
3. Add a field for each parameter of the original method
4. Add a field for each local variable in the original method
5. Add a constructor that takes the original object and all parameters
6. Create a `compute()` (or similar) method, copy the original method body into it
7. Use Extract Method freely within the new class
8. Replace the original method body with creation and delegation to the new class

### ⚖️ Benefits and Trade-offs

**Pros:**
- Unlocks further refactoring for complex methods
- The algorithm is now in its own unit — easier to test and extend
- Local variables become named fields, improving clarity

**Cons:**
- Creates a new class (adds complexity for simple cases)
- Best reserved for truly complex methods — overkill for short ones

---

## 5. Move Method / Field

### 📖 Overview

Move Method and Move Field relocate a method or field from the class where it currently lives to the class where it *belongs*. A method belongs to the class whose data it uses most. If a method spends more time looking at fields and methods of another class, it should move there.

### 🔴 The Problem

A method or field is in the wrong class. This causes inappropriate intimacy between classes and makes the code harder to understand and maintain.

---

#### Before — JavaScript

```javascript
// BAD: AccountService knows too much about Customer internals
class Customer {
  constructor(name, plan) {
    this.name = name;
    this.plan = plan;
    this.balance = 0;
  }
}

class AccountService {
  // This method only uses Customer data — it belongs in Customer
  getDiscount(customer) {
    if (customer.plan === 'premium') return 0.2;
    if (customer.plan === 'standard') return 0.1;
    return 0;
  }
}
```

#### After — JavaScript

```javascript
// GOOD: getDiscount lives where its data lives
class Customer {
  constructor(name, plan) {
    this.name = name;
    this.plan = plan;
    this.balance = 0;
  }

  // Moved here — it uses only Customer data
  getDiscount() {
    if (this.plan === 'premium') return 0.2;
    if (this.plan === 'standard') return 0.1;
    return 0;
  }
}

class AccountService {
  // AccountService now delegates to Customer
  applyDiscount(customer, price) {
    return price * (1 - customer.getDiscount());
  }
}
```

---

#### Before — Java

```java
// BAD: Order method operates entirely on ShippingInfo data
class Order {
    private ShippingInfo shippingInfo;

    // This method only touches ShippingInfo — wrong home
    public double calculateShippingCost() {
        if (shippingInfo.getCountry().equals("US")) {
            return shippingInfo.getWeight() * 1.5;
        }
        return shippingInfo.getWeight() * 3.0;
    }
}

class ShippingInfo {
    private String country;
    private double weight;
    // getters...
}
```

#### After — Java

```java
// GOOD: The calculation lives alongside its data
class Order {
    private ShippingInfo shippingInfo;

    public double calculateShippingCost() {
        return shippingInfo.calculateCost(); // delegate to the right class
    }
}

class ShippingInfo {
    private String country;
    private double weight;

    // Moved here — uses only ShippingInfo data
    public double calculateCost() {
        return country.equals("US") ? weight * 1.5 : weight * 3.0;
    }
}
```

---

#### Before — Python

```python
# BAD: The discount field logically belongs to Product, not OrderLine
class OrderLine:
    def __init__(self, product, quantity):
        self.product = product
        self.quantity = quantity
        self.discount = 0.0  # This field describes the product, not the order line

class Product:
    def __init__(self, name, price):
        self.name = name
        self.price = price
```

#### After — Python

```python
# GOOD: discount is now part of Product where it belongs
class OrderLine:
    def __init__(self, product, quantity):
        self.product = product
        self.quantity = quantity

    def total_price(self):
        return self.product.price * self.quantity * (1 - self.product.discount)

class Product:
    def __init__(self, name, price, discount=0.0):
        self.name = name
        self.price = price
        self.discount = discount  # Moved here — it describes the product
```

### 🚩 When to Use Move Method / Field

- A method uses more features (data, methods) of another class than its own
- Two classes are "chatty" — one is constantly calling into the other
- A method references another class's name more often than its own class name
- You are trying to reduce coupling between classes

### 📋 Step-by-Step Implementation

**Move Method:**
1. Identify where the method's data lives
2. Create the method in the target class (copy body, adjust for `this`)
3. Update the original method to delegate to the new location
4. Verify tests pass
5. Replace all callers that can access the target class directly
6. Delete the original method (or keep it as a deprecated wrapper)

**Move Field:**
1. Identify the target class for the field
2. Create the field in the target class with getter/setter
3. Update all references to the field to go through the target class
4. Run tests, then remove the original field

### ⚖️ Benefits and Trade-offs

**Pros:**
- Reduces coupling between classes
- Methods and fields live with the data they describe
- Each class becomes more cohesive (everything in it belongs together)

**Cons:**
- Can cascade — moving one thing may require moving others

---

## 6. Extract Class

### 📖 Overview

Extract Class splits a class that is doing too much work into two focused classes. A class should have a single, clear responsibility. When a class handles multiple concerns — like both managing data and formatting output, or handling both user data and billing — it is time to split.

### 🔴 The Problem

A class has grown too large and handles unrelated responsibilities. It is hard to understand, test, and reuse because concerns are tangled together.

---

#### Before — JavaScript

```javascript
// BAD: Person class handles both personal info AND contact details AND formatting
class Person {
  constructor(name, phone, areaCode, street, city, zipCode) {
    this.name = name;
    this.phone = phone;
    this.areaCode = areaCode;
    this.street = street;
    this.city = city;
    this.zipCode = zipCode;
  }

  getFullPhone() {
    return `(${this.areaCode}) ${this.phone}`;
  }

  getFullAddress() {
    return `${this.street}, ${this.city} ${this.zipCode}`;
  }
}
```

#### After — JavaScript

```javascript
// GOOD: Each class has a single responsibility
class TelephoneNumber {
  constructor(areaCode, phone) {
    this.areaCode = areaCode;
    this.phone = phone;
  }

  toString() {
    return `(${this.areaCode}) ${this.phone}`;
  }
}

class Address {
  constructor(street, city, zipCode) {
    this.street = street;
    this.city = city;
    this.zipCode = zipCode;
  }

  toString() {
    return `${this.street}, ${this.city} ${this.zipCode}`;
  }
}

class Person {
  constructor(name, telephoneNumber, address) {
    this.name = name;
    this.telephoneNumber = telephoneNumber;
    this.address = address;
  }
}
```

---

#### Before — Java

```java
// BAD: Product handles both product data AND inventory concerns
class Product {
    private String name;
    private double price;
    private int stockQuantity;
    private String warehouseLocation;
    private Date lastRestocked;

    public boolean isLowStock() {
        return stockQuantity < 10;
    }

    public void restock(int quantity, String location) {
        this.stockQuantity += quantity;
        this.warehouseLocation = location;
        this.lastRestocked = new Date();
    }
    // ... more product methods
}
```

#### After — Java

```java
// GOOD: Product and Inventory are separate concerns
class Product {
    private String name;
    private double price;
    private Inventory inventory;

    public boolean isLowStock() {
        return inventory.isLow();
    }
    // ...
}

class Inventory {
    private int quantity;
    private String warehouseLocation;
    private Date lastRestocked;

    public boolean isLow() {
        return quantity < 10;
    }

    public void restock(int quantity, String location) {
        this.quantity += quantity;
        this.warehouseLocation = location;
        this.lastRestocked = new Date();
    }
}
```

---

#### Before — Python

```python
# BAD: Employee manages both employee info and payroll calculation
class Employee:
    def __init__(self, name, role, salary, tax_rate, pension_rate):
        self.name = name
        self.role = role
        self.salary = salary
        self.tax_rate = tax_rate
        self.pension_rate = pension_rate

    def calculate_tax(self):
        return self.salary * self.tax_rate

    def calculate_pension(self):
        return self.salary * self.pension_rate

    def calculate_net_pay(self):
        return self.salary - self.calculate_tax() - self.calculate_pension()
```

#### After — Python

```python
# GOOD: PayrollCalculator is extracted as a separate class
class Employee:
    def __init__(self, name, role, salary):
        self.name = name
        self.role = role
        self.salary = salary

class PayrollCalculator:
    def __init__(self, employee, tax_rate, pension_rate):
        self.employee = employee
        self.tax_rate = tax_rate
        self.pension_rate = pension_rate

    def tax(self):
        return self.employee.salary * self.tax_rate

    def pension(self):
        return self.employee.salary * self.pension_rate

    def net_pay(self):
        return self.employee.salary - self.tax() - self.pension()
```

### 🚩 When to Use Extract Class

- A class has a group of fields and methods that "go together" as a concept
- A subset of data is only used together and could be a value object
- The class description requires the word "and" (e.g., "manages users AND billing")
- The class has grown beyond 300-400 lines

### 📋 Step-by-Step Implementation

1. Identify the group of fields and methods to extract
2. Create the new class with a clear, descriptive name
3. Create an instance of the new class as a field in the original class
4. Move fields to the new class one at a time (run tests after each)
5. Move methods to the new class one at a time (run tests after each)
6. Review what should be public vs private in the new class

### ⚖️ Benefits and Trade-offs

**Pros:**
- Each class has a single, understandable responsibility
- Smaller classes are easier to test
- Extracted class can be reused elsewhere

**Cons:**
- More classes to navigate
- Introduces delegation between objects

---

## 7. Inline Class

### 📖 Overview

Inline Class is the reverse of Extract Class. When a class has been so stripped down that it no longer justifies its existence — perhaps after other refactorings — you fold it back into the class that was using it.

### 🔴 The Problem

A class is not doing enough to be worth maintaining as a separate entity. It adds indirection without providing meaningful abstraction.

---

#### Before — JavaScript

```javascript
// BAD: ShippingLabel is too trivial to justify its own class
class ShippingLabel {
  constructor(address) {
    this.address = address;
  }

  getLabel() {
    return `Ship to: ${this.address}`;
  }
}

class Order {
  constructor(items, address) {
    this.items = items;
    this.label = new ShippingLabel(address);
  }

  printLabel() {
    console.log(this.label.getLabel());
  }
}
```

#### After — JavaScript

```javascript
// GOOD: ShippingLabel absorbed into Order — no complexity lost
class Order {
  constructor(items, address) {
    this.items = items;
    this.address = address;
  }

  printLabel() {
    console.log(`Ship to: ${this.address}`);
  }
}
```

---

#### Before — Python

```python
# BAD: TemperatureConverter is too small to justify its own class
class TemperatureConverter:
    def to_fahrenheit(self, celsius):
        return celsius * 9/5 + 32

class WeatherReport:
    def __init__(self):
        self.converter = TemperatureConverter()

    def display(self, celsius):
        print(f"Temperature: {self.converter.to_fahrenheit(celsius)}°F")
```

#### After — Python

```python
# GOOD: Conversion inlined directly into WeatherReport
class WeatherReport:
    def display(self, celsius):
        fahrenheit = celsius * 9/5 + 32
        print(f"Temperature: {fahrenheit}°F")
```

### 🚩 When to Use Inline Class

- A class has only one or two trivial methods
- A class was reduced after other refactorings and is no longer meaningful
- The class creates indirection without clarity

### 📋 Step-by-Step Implementation

1. In the absorbing class, declare the public methods/fields of the class to be inlined
2. Change all references to the inlined class to reference the absorbing class
3. Run tests at each step
4. Delete the now-unused class

### ⚖️ Benefits and Trade-offs

**Pros:**
- Removes unnecessary complexity
- Reduces the number of classes to keep track of

**Cons:**
- The absorbing class grows — watch that it does not become too large

---

## 8. Remove Middle Man

### 📖 Overview

Remove Middle Man addresses excessive delegation. When a class's only job seems to be forwarding calls to another object, the middle man is adding no value and should be eliminated. Callers should talk directly to the real object.

### 🔴 The Problem

A class acts as a pure pass-through — every method just delegates to another class. This is often a result of overly cautious encapsulation (Hide Delegate taken too far).

---

#### Before — JavaScript

```javascript
// BAD: Department just delegates every call to Manager
class Manager {
  getName() { return this.name; }
  getLocation() { return this.location; }
  getSchedule() { return this.schedule; }
}

class Department {
  constructor(manager) {
    this.manager = manager;
  }

  // All these methods are pure pass-throughs — remove the middle man
  getManagerName() { return this.manager.getName(); }
  getManagerLocation() { return this.manager.getLocation(); }
  getManagerSchedule() { return this.manager.getSchedule(); }
}

// Caller
const location = department.getManagerLocation();
```

#### After — JavaScript

```javascript
// GOOD: Expose the manager directly, let callers access it
class Department {
  constructor(manager) {
    this.manager = manager;
  }
}

// Caller accesses manager directly — fewer layers
const location = department.manager.getLocation();
```

---

#### Before — Java

```java
// BAD: Person is just a wrapper around Address
class Address {
    public String getCity() { return city; }
    public String getStreet() { return street; }
}

class Person {
    private Address address;

    // Pure delegation — unnecessary middle man
    public String getCity() { return address.getCity(); }
    public String getStreet() { return address.getStreet(); }
}
```

#### After — Java

```java
// GOOD: Expose address directly
class Person {
    private Address address;

    public Address getAddress() { return address; }
}

// Callers use: person.getAddress().getCity()
```

---

#### Before — Python

```python
# BAD: Store delegates everything to Inventory
class Inventory:
    def get_stock(self, item): return self.stock.get(item, 0)
    def add_item(self, item, qty): self.stock[item] = self.stock.get(item, 0) + qty

class Store:
    def __init__(self):
        self.inventory = Inventory()

    # Pure pass-through methods
    def get_stock(self, item): return self.inventory.get_stock(item)
    def add_item(self, item, qty): return self.inventory.add_item(item, qty)
```

#### After — Python

```python
# GOOD: Expose inventory directly
class Store:
    def __init__(self):
        self.inventory = Inventory()

# Callers use: store.inventory.get_stock("apples")
```

### �� When to Use Remove Middle Man

- More than half of a class's methods just delegate to the same other object
- The delegating methods add no extra logic — pure pass-through
- The intermediate class has no real behavior of its own

### 📋 Step-by-Step Implementation

1. Create an accessor that returns the delegate object
2. Replace each client call to the middle-man method with a call through the accessor
3. Remove the delegating method from the middle man
4. Repeat until no unnecessary delegation remains

### ⚖️ Benefits and Trade-offs

**Pros:**
- Eliminates unnecessary indirection
- Callers have a direct relationship with the object they actually care about

**Cons:**
- Increases coupling between callers and the delegate class
- May expose internals you'd prefer to keep hidden

> ⚠️ There is a balance here — some delegation (Hide Delegate) improves encapsulation. Remove Middle Man only when delegation adds zero value.

---

## 9. Replace Type Code with State/Strategy

### 📖 Overview

When a class has a field that holds a "type code" (an integer or string that represents what kind of thing the object is), and that type code affects behavior in multiple places, replace the type code with a State or Strategy object. Each type becomes its own class with the appropriate behavior built in.

### 🔴 The Problem

Type codes (e.g., `type = "admin"`, `status = 2`) scattered throughout conditionals make code hard to extend and maintain. Adding a new type means hunting for every switch/if-else and modifying them all.

---

#### Before — JavaScript

```javascript
// BAD: type string drives behavior in multiple places
class Employee {
  constructor(name, type) {
    this.name = name;
    this.type = type; // "engineer", "manager", "salesperson"
  }

  getBonus() {
    switch (this.type) {
      case "engineer":   return 5000;
      case "manager":    return 10000;
      case "salesperson": return 7000;
      default: throw new Error("Unknown type");
    }
  }

  getTitle() {
    switch (this.type) {
      case "engineer":   return "Software Engineer";
      case "manager":    return "Manager";
      case "salesperson": return "Sales Representative";
      default: throw new Error("Unknown type");
    }
  }
}
```

#### After — JavaScript

```javascript
// GOOD: Each employee type is its own strategy class
class EmployeeType {
  getBonus() { throw new Error("Not implemented"); }
  getTitle() { throw new Error("Not implemented"); }
}

class Engineer extends EmployeeType {
  getBonus() { return 5000; }
  getTitle() { return "Software Engineer"; }
}

class Manager extends EmployeeType {
  getBonus() { return 10000; }
  getTitle() { return "Manager"; }
}

class Salesperson extends EmployeeType {
  getBonus() { return 7000; }
  getTitle() { return "Sales Representative"; }
}

class Employee {
  constructor(name, type) {
    this.name = name;
    this.type = type; // Now an EmployeeType instance
  }

  getBonus() { return this.type.getBonus(); }
  getTitle() { return this.type.getTitle(); }
}

// Usage
const emp = new Employee("Alice", new Engineer());
```

---

#### Before — Python

```python
# BAD: status integer drives behavior everywhere
class Order:
    PENDING = 0
    PROCESSING = 1
    SHIPPED = 2
    DELIVERED = 3

    def __init__(self, items, status=0):
        self.items = items
        self.status = status

    def can_cancel(self):
        return self.status in (self.PENDING, self.PROCESSING)

    def status_label(self):
        labels = {0: "Pending", 1: "Processing", 2: "Shipped", 3: "Delivered"}
        return labels.get(self.status, "Unknown")
```

#### After — Python

```python
# GOOD: Each status is its own strategy class
class OrderStatus:
    def can_cancel(self): return False
    def label(self): raise NotImplementedError

class PendingStatus(OrderStatus):
    def can_cancel(self): return True
    def label(self): return "Pending"

class ProcessingStatus(OrderStatus):
    def can_cancel(self): return True
    def label(self): return "Processing"

class ShippedStatus(OrderStatus):
    def label(self): return "Shipped"

class DeliveredStatus(OrderStatus):
    def label(self): return "Delivered"

class Order:
    def __init__(self, items, status=None):
        self.items = items
        self.status = status or PendingStatus()

    def can_cancel(self): return self.status.can_cancel()
    def status_label(self): return self.status.label()
```

### 🚩 When to Use Replace Type Code with State/Strategy

- You have multiple switch statements or if-else chains that check the same type field
- Adding a new type requires changing code in many places
- The type affects behavior (not just data)
- You want to add new types without modifying existing code (Open/Closed Principle)

### 📋 Step-by-Step Implementation

1. Create a base class or interface for the type hierarchy
2. Create a subclass for each type code value
3. Move the type-specific behavior into each subclass
4. Replace the type code field with a reference to a type object
5. Update the factory/creation code to create the right type object
6. Run tests

### ⚖️ Benefits and Trade-offs

**Pros:**
- Adding a new type only requires a new class — no existing code changes
- Each type's behavior is encapsulated in one place
- Eliminates error-prone switch statements

**Cons:**
- More classes to manage
- May be overkill if there are only 2 types and behavior is simple

---

## 10. Decompose Conditional

### 📖 Overview

Decompose Conditional takes a complex conditional expression and extracts each part — the condition, the "then" branch, and the "else" branch — into separate, well-named methods. The method names act as self-documenting labels, making the intent of each branch crystal clear.

### 🔴 The Problem

Complex conditionals with business logic buried in them are hard to read and understand. The *what* gets lost in the *how*.

---

#### Before — JavaScript

```javascript
// BAD: What is this calculating? You have to read every line to understand
function calculateCharge(date, quantity, plan) {
  let charge;
  if (!date.isBefore(plan.summerStart) && !date.isAfter(plan.summerEnd)) {
    charge = quantity * plan.summerRate;
  } else {
    charge = quantity * plan.regularRate + plan.regularServiceCharge;
  }
  return charge;
}
```

#### After — JavaScript

```javascript
// GOOD: Reading this is like reading plain English
function calculateCharge(date, quantity, plan) {
  return isSummer(date, plan)
    ? summerCharge(quantity, plan)
    : regularCharge(quantity, plan);
}

function isSummer(date, plan) {
  return !date.isBefore(plan.summerStart) && !date.isAfter(plan.summerEnd);
}

function summerCharge(quantity, plan) {
  return quantity * plan.summerRate;
}

function regularCharge(quantity, plan) {
  return quantity * plan.regularRate + plan.regularServiceCharge;
}
```

---

#### Before — Java

```java
// BAD: Complex business rules buried in nested conditions
public double calculateShippingFee(Order order) {
    double fee;
    if (order.getWeight() > 10 && order.getDestination().equals("INTERNATIONAL")
            && !order.isPriority()) {
        fee = order.getWeight() * 5.0 + 50;
    } else if (order.isPriority()) {
        fee = order.getWeight() * 3.0 + 25;
    } else {
        fee = order.getWeight() * 1.5;
    }
    return fee;
}
```

#### After — Java

```java
// GOOD: Each condition and result is named for what it represents
public double calculateShippingFee(Order order) {
    if (isHeavyInternational(order)) return heavyInternationalFee(order);
    if (order.isPriority()) return priorityFee(order);
    return standardFee(order);
}

private boolean isHeavyInternational(Order order) {
    return order.getWeight() > 10
        && order.getDestination().equals("INTERNATIONAL")
        && !order.isPriority();
}

private double heavyInternationalFee(Order order) {
    return order.getWeight() * 5.0 + 50;
}

private double priorityFee(Order order) {
    return order.getWeight() * 3.0 + 25;
}

private double standardFee(Order order) {
    return order.getWeight() * 1.5;
}
```

---

#### Before — Python

```python
# BAD: Insurance rule is unreadable in one line
def calculate_premium(driver):
    if driver.age < 25 and driver.accidents > 0 or driver.age >= 65 and driver.health_issues:
        premium = 2000
    else:
        premium = 1000
    return premium
```

#### After — Python

```python
# GOOD: Each condition is named and the intent is obvious
def calculate_premium(driver):
    if is_high_risk(driver):
        return high_risk_premium()
    return standard_premium()

def is_high_risk(driver):
    return is_young_with_accidents(driver) or is_senior_with_health_issues(driver)

def is_young_with_accidents(driver):
    return driver.age < 25 and driver.accidents > 0

def is_senior_with_health_issues(driver):
    return driver.age >= 65 and driver.health_issues

def high_risk_premium():
    return 2000

def standard_premium():
    return 1000
```

### 🚩 When to Use Decompose Conditional

- A conditional expression has complex, non-obvious logic
- You need a comment to explain what the condition means
- The branches contain multiple lines of computation
- Business rules are buried inside if/else logic

### 📋 Step-by-Step Implementation

1. Extract the condition into a method with a descriptive name
2. Extract the "then" branch into a method
3. Extract the "else" (or each branch) into methods
4. Replace the original conditional with calls to these methods
5. Run tests

### ⚖️ Benefits and Trade-offs

**Pros:**
- Complex logic reads like plain English
- Business rules are named and easy to find
- Each piece is independently testable

**Cons:**
- More methods to maintain
- Very simple conditions don't need this treatment

---

## 11. Replace Conditional with Polymorphism

### 📖 Overview

Replace Conditional with Polymorphism takes the classic if/else or switch statement that selects behavior based on an object's type, and moves each case into a method on a subclass (or strategy object). The dispatch mechanism shifts from explicit conditional logic to the language's built-in polymorphism.

### 🔴 The Problem

Switch statements or type-checking conditionals that select behavior based on what *type* of object you have are a maintenance nightmare — every time you add a type, you must find and update every switch.

---

#### Before — JavaScript

```javascript
// BAD: Every new bird type means editing this switch
class Bird {
  constructor(type) {
    this.type = type;
  }

  getSpeed() {
    switch (this.type) {
      case "EUROPEAN": return 35;
      case "AFRICAN": return 40 - 2 * this.numberOfCoconuts;
      case "NORWEGIAN_BLUE": return this.isNailed ? 0 : 18;
      default: throw new Error(`Unknown bird: ${this.type}`);
    }
  }
}
```

#### After — JavaScript

```javascript
// GOOD: Each bird knows its own speed — add a type by adding a class
class Bird {
  getSpeed() { throw new Error("Not implemented"); }
}

class EuropeanBird extends Bird {
  getSpeed() { return 35; }
}

class AfricanBird extends Bird {
  constructor(numberOfCoconuts) {
    super();
    this.numberOfCoconuts = numberOfCoconuts;
  }
  getSpeed() { return 40 - 2 * this.numberOfCoconuts; }
}

class NorwegianBlueBird extends Bird {
  constructor(isNailed) {
    super();
    this.isNailed = isNailed;
  }
  getSpeed() { return this.isNailed ? 0 : 18; }
}

// Usage — the switch is gone, polymorphism handles dispatch
const birds = [new EuropeanBird(), new AfricanBird(3), new NorwegianBlueBird(false)];
birds.forEach(b => console.log(b.getSpeed()));
```

---

#### Before — Java

```java
// BAD: Adding a new shape requires modifying this class
class AreaCalculator {
    public double calculate(Shape shape) {
        if (shape.getType().equals("CIRCLE")) {
            return Math.PI * shape.getRadius() * shape.getRadius();
        } else if (shape.getType().equals("RECTANGLE")) {
            return shape.getWidth() * shape.getHeight();
        } else if (shape.getType().equals("TRIANGLE")) {
            return 0.5 * shape.getBase() * shape.getHeight();
        }
        throw new IllegalArgumentException("Unknown shape");
    }
}
```

#### After — Java

```java
// GOOD: Each shape calculates its own area
abstract class Shape {
    public abstract double area();
}

class Circle extends Shape {
    private double radius;
    Circle(double radius) { this.radius = radius; }
    public double area() { return Math.PI * radius * radius; }
}

class Rectangle extends Shape {
    private double width, height;
    Rectangle(double width, double height) { this.width = width; this.height = height; }
    public double area() { return width * height; }
}

class Triangle extends Shape {
    private double base, height;
    Triangle(double base, double height) { this.base = base; this.height = height; }
    public double area() { return 0.5 * base * height; }
}

// Usage — no more switch statement
double totalArea = shapes.stream().mapToDouble(Shape::area).sum();
```

---

#### Before — Python

```python
# BAD: Every new payment method requires editing this function
def process_payment(payment):
    if payment.method == "credit_card":
        return charge_card(payment.amount, payment.card_number)
    elif payment.method == "paypal":
        return charge_paypal(payment.amount, payment.email)
    elif payment.method == "crypto":
        return charge_crypto(payment.amount, payment.wallet)
    else:
        raise ValueError(f"Unknown method: {payment.method}")
```

#### After — Python

```python
# GOOD: Each payment method handles itself
class Payment:
    def process(self): raise NotImplementedError

class CreditCardPayment(Payment):
    def __init__(self, amount, card_number):
        self.amount = amount
        self.card_number = card_number
    def process(self):
        return charge_card(self.amount, self.card_number)

class PayPalPayment(Payment):
    def __init__(self, amount, email):
        self.amount = amount
        self.email = email
    def process(self):
        return charge_paypal(self.amount, self.email)

class CryptoPayment(Payment):
    def __init__(self, amount, wallet):
        self.amount = amount
        self.wallet = wallet
    def process(self):
        return charge_crypto(self.amount, self.wallet)

# Usage — just call process() regardless of type
payment.process()
```

### 🚩 When to Use Replace Conditional with Polymorphism

- You have a switch or if-else that checks an object's type or category
- The same type check appears in multiple places in the codebase
- Adding a new type requires changing existing code
- The behavior per type is complex enough to justify a class

### 📋 Step-by-Step Implementation

1. Create a base class (or interface) with a method for the varying behavior
2. Create a subclass for each case in the switch/if-else
3. Move each case's code into the corresponding subclass method
4. Replace the conditional at each call site with a polymorphic call
5. Delete the original conditional logic

### ⚖️ Benefits and Trade-offs

**Pros:**
- Open/Closed Principle: add new types without modifying existing code
- Each variant is encapsulated in its own class
- Eliminates repeated switch statements throughout the codebase

**Cons:**
- More classes to manage
- For very simple cases (2 types, 1 place), a conditional may be clearer

---

## 12. Replace Constructor with Factory Method

### 📖 Overview

Replace Constructor with Factory Method introduces a static factory method (or factory class) to handle object creation, rather than calling constructors directly. This gives you more control: you can return different subclass instances, return cached objects, give the creation method a meaningful name, and hide construction complexity.

### 🔴 The Problem

Direct constructor calls are inflexible. They always return an instance of exactly one class, they cannot return `null`, and their name is always the class name — which may not convey intent.

---

#### Before — JavaScript

```javascript
// BAD: Direct construction is inflexible
class Discount {
  constructor(type, amount) {
    this.type = type;
    this.amount = amount;
  }

  apply(price) {
    if (this.type === "PERCENT") return price * (1 - this.amount / 100);
    if (this.type === "FIXED") return price - this.amount;
    return price;
  }
}

// Caller has to know the internal type strings
const d = new Discount("PERCENT", 10);
```

#### After — JavaScript

```javascript
// GOOD: Factory methods communicate intent and can evolve independently
class Discount {
  constructor(type, amount) {
    this.type = type;
    this.amount = amount;
  }

  // Factory methods with meaningful names
  static percentOff(percent) {
    return new Discount("PERCENT", percent);
  }

  static fixedOff(amount) {
    return new Discount("FIXED", amount);
  }

  apply(price) {
    if (this.type === "PERCENT") return price * (1 - this.amount / 100);
    if (this.type === "FIXED") return price - this.amount;
    return price;
  }
}

// Caller code is expressive
const tenPercent = Discount.percentOff(10);
const fiveDollarsOff = Discount.fixedOff(5);
```

---

#### Before — Java

```java
// BAD: Caller must know to pass specific strings
class Logger {
    private String level;

    public Logger(String level) {
        this.level = level;
    }
    // ...
}

// Caller
Logger logger = new Logger("DEBUG");
```

#### After — Java

```java
// GOOD: Factory methods have meaningful names and can validate
class Logger {
    private String level;

    private Logger(String level) {
        this.level = level;
    }

    public static Logger debug() { return new Logger("DEBUG"); }
    public static Logger info() { return new Logger("INFO"); }
    public static Logger error() { return new Logger("ERROR"); }

    public static Logger forLevel(String level) {
        if (!List.of("DEBUG","INFO","WARN","ERROR").contains(level)) {
            throw new IllegalArgumentException("Invalid level: " + level);
        }
        return new Logger(level);
    }
}

// Caller
Logger logger = Logger.debug();
```

---

#### Before — Python

```python
# BAD: User creation exposes internal complexity to callers
class User:
    def __init__(self, name, email, role, permissions):
        self.name = name
        self.email = email
        self.role = role
        self.permissions = permissions

# Caller has to know what permissions each role gets
admin = User("Alice", "alice@co.com", "admin", ["read","write","delete"])
guest = User("Bob", "bob@co.com", "guest", ["read"])
```

#### After — Python

```python
# GOOD: Factory methods capture role-based defaults
class User:
    def __init__(self, name, email, role, permissions):
        self.name = name
        self.email = email
        self.role = role
        self.permissions = permissions

    @classmethod
    def create_admin(cls, name, email):
        return cls(name, email, "admin", ["read", "write", "delete"])

    @classmethod
    def create_guest(cls, name, email):
        return cls(name, email, "guest", ["read"])

# Caller
admin = User.create_admin("Alice", "alice@co.com")
guest = User.create_guest("Bob", "bob@co.com")
```

### 🚩 When to Use Replace Constructor with Factory Method

- You need to return an instance of a subclass based on parameters
- You want to give the creation operation a meaningful name
- The constructor logic is complex and you want to centralize it
- You want to return cached or singleton instances
- You want to make the constructor private to enforce creation only through the factory

### 📋 Step-by-Step Implementation

1. Create a static factory method that wraps the constructor
2. Update all call sites to use the factory method
3. Optionally make the constructor private
4. Add validation, caching, or subclass dispatch logic in the factory method

### ⚖️ Benefits and Trade-offs

**Pros:**
- Meaningful names for creation operations
- Can return subclass instances
- Can include validation, logging, or caching
- Can return null or Optional

**Cons:**
- Adds one more layer of indirection
- Subclassing is harder if the constructor is private

---

## 13. Replace Error Code with Exception

### 📖 Overview

Replace Error Code with Exception replaces the old pattern of returning a special error value (like `-1`, `null`, or `false`) with a proper exception. Exceptions are the modern, standard way to signal that something went wrong — they force callers to handle the error and avoid silent failures from ignored return codes.

### 🔴 The Problem

Error codes are easy to ignore. A caller can call a function, receive `-1`, and happily continue as if nothing went wrong — leading to mysterious bugs downstream.

---

#### Before — JavaScript

```javascript
// BAD: Caller might ignore the -1 return value entirely
function divide(a, b) {
  if (b === 0) return -1; // Error code — easy to ignore
  return a / b;
}

// This will silently produce wrong results!
const result = divide(10, 0);
console.log(result + 5); // -1 + 5 = 4 — silent bug!
```

#### After — JavaScript

```javascript
// GOOD: Exception forces the caller to handle the error
function divide(a, b) {
  if (b === 0) throw new Error("Division by zero is not allowed");
  return a / b;
}

// Caller MUST handle the error
try {
  const result = divide(10, 0);
  console.log(result);
} catch (error) {
  console.error("Calculation failed:", error.message);
}
```

---

#### Before — Java

```java
// BAD: Returns -1 on error — callers can and do forget to check
public int findUserIndex(List<User> users, String email) {
    for (int i = 0; i < users.size(); i++) {
        if (users.get(i).getEmail().equals(email)) {
            return i;
        }
    }
    return -1; // Easy to ignore!
}

// Caller forgets to check:
int index = findUserIndex(users, "ghost@example.com");
User user = users.get(index); // ArrayIndexOutOfBoundsException at runtime
```

#### After — Java

```java
// GOOD: Custom exception makes failure explicit and informative
public int findUserIndex(List<User> users, String email) {
    for (int i = 0; i < users.size(); i++) {
        if (users.get(i).getEmail().equals(email)) {
            return i;
        }
    }
    throw new UserNotFoundException("No user found with email: " + email);
}

// Caller must handle it:
try {
    int index = findUserIndex(users, "ghost@example.com");
} catch (UserNotFoundException e) {
    log.warn("User lookup failed: {}", e.getMessage());
}
```

---

#### Before — Python

```python
# BAD: Returns None on error — callers may forget to check
def parse_age(value):
    try:
        age = int(value)
        if age < 0 or age > 150:
            return None  # Error code
        return age
    except ValueError:
        return None  # Error code

# Caller ignores None:
age = parse_age("abc")
if age > 18:  # Raises TypeError at runtime: '>' not supported between 'NoneType' and 'int'
    print("Adult")
```

#### After — Python

```python
# GOOD: ValueError exception makes the failure immediate and descriptive
def parse_age(value):
    try:
        age = int(value)
    except ValueError:
        raise ValueError(f"Cannot parse '{value}' as an age")

    if age < 0 or age > 150:
        raise ValueError(f"Age {age} is out of valid range (0-150)")

    return age

# Caller must handle it:
try:
    age = parse_age("abc")
except ValueError as e:
    print(f"Invalid age input: {e}")
```

### 🚩 When to Use Replace Error Code with Exception

- A function returns a special value to signal an error condition
- Callers frequently forget or skip checking for the error value
- The error represents an exceptional condition (not a normal flow)
- Different error conditions need different handling

### 📋 Step-by-Step Implementation

1. Decide whether the condition is a checked or unchecked exception
2. Create a custom exception class if needed (descriptive name)
3. Replace the error return value with a `throw` statement
4. Find all callers and add proper try/catch handling
5. Run tests

### ⚖️ Benefits and Trade-offs

**Pros:**
- Errors cannot be silently ignored
- The call stack tells you exactly where the error occurred
- Custom exception types carry meaningful error information
- Separates normal flow from error handling

**Cons:**
- Exceptions can be overused for normal flow control (performance overhead)
- Checked exceptions (Java) require updating every method signature in the call chain

> ⚠️ **Do NOT use exceptions for expected, normal conditions** — for example, checking if a user is logged in should return a boolean, not throw an exception.

---

## 14. Pull Up Field / Method

### 📖 Overview

Pull Up Field and Pull Up Method move duplicated members from subclasses up to their shared superclass. If two or more subclasses have the same field or the same method doing the same thing, the duplication belongs in the parent class — it violates the DRY (Don't Repeat Yourself) principle.

### 🔴 The Problem

Duplicated fields or methods across sibling subclasses mean that changes must be made in multiple places — a maintenance trap.

---

#### Before — JavaScript

```javascript
// BAD: Both subclasses have the same 'name' field and 'getName' method
class Cat {
  constructor(name, indoor) {
    this.name = name; // Duplicated!
    this.indoor = indoor;
  }
  getName() { return this.name; } // Duplicated!
}

class Dog {
  constructor(name, breed) {
    this.name = name; // Duplicated!
    this.breed = breed;
  }
  getName() { return this.name; } // Duplicated!
}
```

#### After — JavaScript

```javascript
// GOOD: Shared field and method live in the parent class
class Animal {
  constructor(name) {
    this.name = name; // Pulled up
  }
  getName() { return this.name; } // Pulled up
}

class Cat extends Animal {
  constructor(name, indoor) {
    super(name);
    this.indoor = indoor;
  }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name);
    this.breed = breed;
  }
}
```

---

#### Before — Java

```java
// BAD: calculateAnnualSalary is identical in both subclasses
class SalariedEmployee {
    protected double monthlySalary;

    public double calculateAnnualSalary() {
        return monthlySalary * 12; // Duplicated!
    }
}

class ContractEmployee {
    protected double monthlySalary;

    public double calculateAnnualSalary() {
        return monthlySalary * 12; // Duplicated!
    }
}
```

#### After — Java

```java
// GOOD: Common logic moved to parent class
abstract class Employee {
    protected double monthlySalary;

    public double calculateAnnualSalary() {  // Pulled up
        return monthlySalary * 12;
    }
}

class SalariedEmployee extends Employee { /* unique methods only */ }
class ContractEmployee extends Employee { /* unique methods only */ }
```

---

#### Before — Python

```python
# BAD: email field and validate method duplicated in subclasses
class AdminUser:
    def __init__(self, name, email):
        self.name = name
        self.email = email  # Duplicated

    def validate_email(self):
        return "@" in self.email  # Duplicated

class RegularUser:
    def __init__(self, name, email):
        self.name = name
        self.email = email  # Duplicated

    def validate_email(self):
        return "@" in self.email  # Duplicated
```

#### After — Python

```python
# GOOD: Shared members pulled up to User base class
class User:
    def __init__(self, name, email):
        self.name = name
        self.email = email  # Pulled up

    def validate_email(self):    # Pulled up
        return "@" in self.email

class AdminUser(User):
    pass  # Only admin-specific additions here

class RegularUser(User):
    pass  # Only regular-user-specific additions here
```

### 🚩 When to Use Pull Up Field / Method

- Two or more sibling subclasses have identically named fields or methods
- The duplicated method does the same thing (possibly with minor parameterized differences)
- You want to define the method as abstract in the superclass to enforce a contract

### 📋 Step-by-Step Implementation

1. Check that the duplicated fields/methods are truly identical (same name and behavior)
2. If the field types differ, find a common supertype
3. In the superclass, create the field or method
4. Remove the duplicate from each subclass
5. Verify subclasses still compile and tests pass

### ⚖️ Benefits and Trade-offs

**Pros:**
- Eliminates duplication — changes only need to be made in one place
- Makes inheritance hierarchy easier to understand

**Cons:**
- Increases coupling between parent and child — the parent grows
- Watch for fields that appear similar but have subtly different semantics

---

## 15. Push Down Field / Method

### 📖 Overview

Push Down Field and Push Down Method are the opposite of Pull Up. When a field or method in a superclass is only relevant to one (or a few) specific subclasses, you move it down to those subclasses. The superclass should only contain what is universally relevant.

### 🔴 The Problem

Superclasses that contain fields or methods only used by some subclasses are bloated and confusing. Subclasses inherit members that have nothing to do with them.

---

#### Before — JavaScript

```javascript
// BAD: commissionRate only makes sense for SalesEmployee,
// but it lives on the base class — all employees inherit it
class Employee {
  constructor(name, salary, commissionRate) {
    this.name = name;
    this.salary = salary;
    this.commissionRate = commissionRate; // Not relevant to all employees!
  }
}

class Engineer extends Employee {}
class SalesEmployee extends Employee {}
```

#### After — JavaScript

```javascript
// GOOD: commissionRate pushed down to where it belongs
class Employee {
  constructor(name, salary) {
    this.name = name;
    this.salary = salary;
  }
}

class Engineer extends Employee {
  // No commission here — it doesn't apply
}

class SalesEmployee extends Employee {
  constructor(name, salary, commissionRate) {
    super(name, salary);
    this.commissionRate = commissionRate; // Pushed down — belongs here
  }

  calculateBonus(salesTotal) {
    return salesTotal * this.commissionRate;
  }
}
```

---

#### Before — Java

```java
// BAD: getWingspan() is defined on Animal but only relevant to birds
abstract class Animal {
    protected String name;

    public double getWingspan() { return 0; } // Irrelevant to non-flying animals!
}

class Dog extends Animal {}
class Eagle extends Animal {
    @Override
    public double getWingspan() { return 2.1; }
}
```

#### After — Java

```java
// GOOD: getWingspan pushed down to Bird subclass
abstract class Animal {
    protected String name;
    // No getWingspan here — not relevant to all animals
}

class Dog extends Animal {}

abstract class Bird extends Animal {
    public abstract double getWingspan(); // Pushed down — relevant only to birds
}

class Eagle extends Bird {
    public double getWingspan() { return 2.1; }
}
```

---

#### Before — Python

```python
# BAD: draft_message is only relevant to PremiumUser
class User:
    def __init__(self, name):
        self.name = name
        self.draft_message = ""  # Only PremiumUser needs this!

class FreeUser(User):
    pass  # draft_message is irrelevant here

class PremiumUser(User):
    def save_draft(self, msg):
        self.draft_message = msg
```

#### After — Python

```python
# GOOD: draft_message pushed down to PremiumUser
class User:
    def __init__(self, name):
        self.name = name

class FreeUser(User):
    pass

class PremiumUser(User):
    def __init__(self, name):
        super().__init__(name)
        self.draft_message = ""  # Pushed down — belongs here

    def save_draft(self, msg):
        self.draft_message = msg
```

### 🚩 When to Use Push Down Field / Method

- A field or method in the superclass is only used by one or a few subclasses
- You are specializing — creating a new subclass that needs specific behavior the base class should not know about
- The superclass contains `null` checks or `if isinstance(...)` to handle per-subclass behavior

### 📋 Step-by-Step Implementation

1. Copy the field/method to each relevant subclass
2. Remove the field/method from the superclass
3. Update any references in the superclass to use an abstract method if needed
4. Run tests

### ⚖️ Benefits and Trade-offs

**Pros:**
- Superclass becomes leaner and more universal
- Subclasses only contain what is relevant to them
- Improves clarity of inheritance hierarchy

**Cons:**
- If pushed to many subclasses, you may create duplication — balance with Pull Up

---

## 16. Form Template Method

### 📖 Overview

Form Template Method defines the skeleton of an algorithm in a superclass method, deferring the implementation of specific steps to subclasses. The superclass controls the high-level structure (the "template"), while subclasses fill in the details for steps that vary.

This is the **Template Method design pattern** applied as a refactoring.

### 🔴 The Problem

Two or more subclasses have methods that perform the same steps in the same order, but with different implementations for some of those steps. The overall structure is duplicated even though the details differ.

---

#### Before — JavaScript

```javascript
// BAD: Both report generators have the same structure, but implementation details differ
class PDFReportGenerator {
  generate(data) {
    const header = `PDF REPORT\nGenerated: ${new Date().toLocaleDateString()}`;
    const body = data.map(item => `- ${item.name}: ${item.value}`).join('\n');
    const footer = "End of PDF Report";
    return [header, body, footer].join('\n\n');
  }
}

class HTMLReportGenerator {
  generate(data) {
    const header = `<h1>HTML Report</h1><p>Generated: ${new Date().toLocaleDateString()}</p>`;
    const body = `<ul>${data.map(item => `<li>${item.name}: ${item.value}</li>`).join('')}</ul>`;
    const footer = `<footer>End of HTML Report</footer>`;
    return `<html><body>${[header, body, footer].join('')}</body></html>`;
  }
}
```

#### After — JavaScript

```javascript
// GOOD: The structure lives in the base class, details in subclasses
class ReportGenerator {
  // Template method — controls the algorithm structure
  generate(data) {
    const header = this.buildHeader();
    const body = this.buildBody(data);
    const footer = this.buildFooter();
    return this.assemble(header, body, footer);
  }

  // Default assembly — subclasses can override
  assemble(header, body, footer) {
    return [header, body, footer].join('\n\n');
  }

  // Steps that subclasses MUST implement
  buildHeader() { throw new Error("Implement buildHeader()"); }
  buildBody(data) { throw new Error("Implement buildBody()"); }
  buildFooter() { throw new Error("Implement buildFooter()"); }
}

class PDFReportGenerator extends ReportGenerator {
  buildHeader() { return `PDF REPORT\nGenerated: ${new Date().toLocaleDateString()}`; }
  buildBody(data) { return data.map(item => `- ${item.name}: ${item.value}`).join('\n'); }
  buildFooter() { return "End of PDF Report"; }
}

class HTMLReportGenerator extends ReportGenerator {
  buildHeader() {
    return `<h1>HTML Report</h1><p>Generated: ${new Date().toLocaleDateString()}</p>`;
  }
  buildBody(data) {
    return `<ul>${data.map(item => `<li>${item.name}: ${item.value}</li>`).join('')}</ul>`;
  }
  buildFooter() { return `<footer>End of HTML Report</footer>`; }
  assemble(header, body, footer) {
    return `<html><body>${header}${body}${footer}</body></html>`;
  }
}
```

---

#### Before — Java

```java
// BAD: Two data importers with identical structure, different details
class CSVImporter {
    public void importData(String source) {
        openFile(source);
        String raw = readCSV(source);
        List<Record> records = parseCSV(raw);
        validateRecords(records);
        saveToDatabase(records);
        closeFile(source);
    }
}

class JSONImporter {
    public void importData(String source) {
        openFile(source);
        String raw = readJSON(source);
        List<Record> records = parseJSON(raw);
        validateRecords(records);
        saveToDatabase(records);
        closeFile(source);
    }
}
```

#### After — Java

```java
// GOOD: Template method defines the import algorithm; subclasses fill in details
abstract class DataImporter {
    // Template method — the skeleton
    public final void importData(String source) {
        openSource(source);
        String raw = readRaw(source);
        List<Record> records = parse(raw);
        validate(records);
        save(records);
        closeSource(source);
    }

    // Invariant steps (common implementation)
    protected void validate(List<Record> records) { /* shared validation */ }
    protected void save(List<Record> records) { /* shared DB logic */ }

    // Variable steps (subclasses implement)
    protected abstract void openSource(String source);
    protected abstract String readRaw(String source);
    protected abstract List<Record> parse(String raw);
    protected abstract void closeSource(String source);
}

class CSVImporter extends DataImporter {
    protected void openSource(String s) { /* open CSV file */ }
    protected String readRaw(String s) { /* read CSV text */ return ""; }
    protected List<Record> parse(String raw) { /* parse CSV */ return List.of(); }
    protected void closeSource(String s) { /* close CSV file */ }
}

class JSONImporter extends DataImporter {
    protected void openSource(String s) { /* open JSON stream */ }
    protected String readRaw(String s) { /* read JSON text */ return ""; }
    protected List<Record> parse(String raw) { /* parse JSON */ return List.of(); }
    protected void closeSource(String s) { /* close stream */ }
}
```

---

#### Before — Python

```python
# BAD: Test runners share the same structure but duplicate it
class UnitTestRunner:
    def run(self, test):
        self.setup_test_env()
        result = self.execute_test(test)
        self.capture_output(result)
        self.teardown_test_env()
        return result

    def setup_test_env(self): print("Setting up unit test env")
    def execute_test(self, test): return test.run()
    def capture_output(self, result): print(f"Unit result: {result}")
    def teardown_test_env(self): print("Tearing down unit test env")

class IntegrationTestRunner:
    def run(self, test):
        self.setup_test_env()       # Same structure!
        result = self.execute_test(test)
        self.capture_output(result)
        self.teardown_test_env()
        return result

    def setup_test_env(self): print("Spinning up Docker containers")
    def execute_test(self, test): return test.run_with_db()
    def capture_output(self, result): print(f"Integration result: {result}")
    def teardown_test_env(self): print("Stopping Docker containers")
```

#### After — Python

```python
# GOOD: Template method defines the structure once
class TestRunner:
    def run(self, test):
        """Template method — defines the algorithm structure."""
        self.setup_test_env()
        result = self.execute_test(test)
        self.capture_output(result)
        self.teardown_test_env()
        return result

    # Hooks that subclasses override
    def setup_test_env(self): raise NotImplementedError
    def execute_test(self, test): raise NotImplementedError
    def capture_output(self, result): raise NotImplementedError
    def teardown_test_env(self): raise NotImplementedError

class UnitTestRunner(TestRunner):
    def setup_test_env(self): print("Setting up unit test env")
    def execute_test(self, test): return test.run()
    def capture_output(self, result): print(f"Unit result: {result}")
    def teardown_test_env(self): print("Tearing down unit test env")

class IntegrationTestRunner(TestRunner):
    def setup_test_env(self): print("Spinning up Docker containers")
    def execute_test(self, test): return test.run_with_db()
    def capture_output(self, result): print(f"Integration result: {result}")
    def teardown_test_env(self): print("Stopping Docker containers")
```

### 🚩 When to Use Form Template Method

- Two or more subclasses have methods that perform the same steps in the same order
- The overall algorithm structure is identical but individual steps differ
- You want to prevent subclasses from accidentally changing the algorithm structure
- You are implementing a framework or library where plugins must follow a protocol

### 📋 Step-by-Step Implementation

1. Break both methods into steps of the same granularity
2. Identify steps that are identical — these become concrete methods in the superclass
3. Identify steps that differ — these become abstract methods (or overridable hooks)
4. Create a template method in the superclass that calls all steps in order
5. Move the shared step implementations to the superclass
6. Have each subclass override only the steps it needs to customize

### ⚖️ Benefits and Trade-offs

**Pros:**
- The algorithm's structure is defined once — no structural duplication
- Easy to add new variants by creating new subclasses
- Invariant parts (validation, logging, error handling) are guaranteed to run

**Cons:**
- Inheritance-based — composition (Strategy pattern) is more flexible
- Subclasses must understand the template's contract to override correctly
- Can be confusing if template methods call overridable methods (Liskov substitution)

---

## Quick Reference Guide

| # | Technique | When to Use (One-liner) |
|---|---|---|
| 1 | **Extract Method** | Method is too long or contains a block that deserves a name |
| 2 | **Inline Method** | Method body is as clear as its name; the method adds no value |
| 3 | **Replace Temp with Query** | Temp variable's expression should be reusable; method is hard to break up |
| 4 | **Replace Method with Method Object** | Long method with too many locals to extract cleanly |
| 5 | **Move Method / Field** | Method/field uses more of another class's data than its own |
| 6 | **Extract Class** | Class has unrelated responsibilities; the word "and" describes what it does |
| 7 | **Inline Class** | Class is too trivial — no real behavior, just delegation |
| 8 | **Remove Middle Man** | Class is nothing but delegation — callers should talk directly to the delegate |
| 9 | **Replace Type Code with State/Strategy** | Multiple switch/if-else on a type code; adding a new type requires editing many places |
| 10 | **Decompose Conditional** | Complex condition/branches need a name to reveal their intent |
| 11 | **Replace Conditional with Polymorphism** | Switch on type; adding new types requires changing existing code |
| 12 | **Replace Constructor with Factory Method** | Need meaningful creation names, subclass creation, or encapsulated initialization logic |
| 13 | **Replace Error Code with Exception** | Functions return special values (-1, null, false) to signal errors |
| 14 | **Pull Up Field / Method** | Identical field/method exists in two or more sibling subclasses |
| 15 | **Push Down Field / Method** | Superclass field/method is only relevant to some subclasses |
| 16 | **Form Template Method** | Two subclasses do same steps in same order with different implementations |

---

## Conclusion and Next Steps

### 🎓 What You Have Learned

You now have a solid grounding in 16 essential refactoring techniques. Each one addresses a specific code smell and has a clear, repeatable process.

### 🔑 Key Takeaways

1. **Refactoring is incremental.** Make small, safe steps. Run tests after each one.
2. **Tests are mandatory.** Never refactor code that does not have tests — you will not know what you broke.
3. **Names matter enormously.** The goal is code that communicates intent. A well-chosen method name is worth a paragraph of comments.
4. **Tools help.** Modern IDEs automate Extract Method, Rename, Move, and many other refactorings. Use them.
5. **Practice builds intuition.** The more you refactor, the quicker you will recognize code smells and know which technique to apply.

### 📚 Recommended Next Steps

- **Read**: *Refactoring: Improving the Design of Existing Code* by Martin Fowler (the definitive reference)
- **Read**: *Clean Code* by Robert C. Martin (principles for writing clean code from the start)
- **Practice**: Find a method in your current project that is more than 30 lines — apply Extract Method
- **Challenge**: Identify a class that uses a type code string/integer — apply Replace Type Code with State/Strategy
- **Tool**: Enable your IDE's code smell warnings and work through them one by one

### 💡 The Golden Rule

> **"Always leave the codebase a little cleaner than you found it."** — *The Boy Scout Rule*

Every pull request is an opportunity to apply one small refactoring. Over time, these small improvements compound into a dramatically cleaner, more maintainable system.

---

*Happy Refactoring! 🚀*
