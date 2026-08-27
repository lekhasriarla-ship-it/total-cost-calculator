# Calculate the Total Cost Problem

## Problem Statement

Write a C program that reads the price and quantity of an item from the user and calculates the total cost of that item. The program should display the item's price, quantity, and the total cost in a formatted manner.

### Input:
- Price of an item (float value)
- Quantity of the item (integer value)

### Output:
- Display the price, quantity, and total cost in a formatted manner

### Formula:
```
Total Cost = Price × Quantity
```

### Example:
If price = ₹50 and quantity = 5, then:
- Total Cost = 50 × 5 = ₹250

---

## Algorithm

```
Step 1: START
Step 2: Declare variables: price (float), quantity (int), totalCost (float)
Step 3: Display "Enter the price of the item: "
Step 4: Read price from user
Step 5: Display "Enter the quantity of the item: "
Step 6: Read quantity from user
Step 7: Calculate totalCost = price × quantity
Step 8: Display "Price: ", price
Step 9: Display "Quantity: ", quantity
Step 10: Display "Total Cost: ", totalCost
Step 11: END
```

---

## Flowchart

```
        ┌─────────────────┐
        │      START      │
        └────────┬────────┘
                 │
        ┌────────▼────────────────┐
        │ Declare variables:      │
        │ price, quantity, total  │
        └────────┬────────────────┘
                 │
        ┌────────▼──────────────────────────┐
        │ Display "Enter price of item:"    │
        └────────┬──────────────────────────┘
                 │
        ┌────────▼──────────────────────────┐
        │ Read price from user              │
        └────────┬──────────────────────────┘
                 │
        ┌────────▼───────────────────────────────┐
        │ Display "Enter quantity of item:"      │
        └────────┬───────────────────────────────┘
                 │
        ┌────────▼───────────────────────────────┐
        │ Read quantity from user               │
        └────────┬───────────────────────────────┘
                 │
        ┌────────▼─────────────────────────┐
        │ Calculate:                        │
        │ totalCost = price × quantity      │
        └────────┬─────────────────────────┘
                 │
        ┌────────▼──────────────────────────────────┐
        │ Display price, quantity, and totalCost    │
        └────────┬──────────────────────────────────┘
                 │
        ┌────────▼────────────┐
        │       END           │
        └─────────────────────┘
```

---

## Key Points

1. **Data Types**: 
   - `float` for price (to support decimal values)
   - `int` for quantity (whole numbers only)
   - `float` for total cost

2. **Input Validation**: 
   - Ensure price and quantity are positive values
   - Handle invalid inputs gracefully

3. **Output Format**:
   - Use proper formatting with labels
   - Display values clearly

4. **Beginner-Friendly**:
   - Simple variable names
   - Clear comments
   - Straightforward logic
