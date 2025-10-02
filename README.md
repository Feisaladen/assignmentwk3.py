# Discount Calculator

## 📌 Project Description
This is a simple Python program that calculates the final price of an item after applying a discount.  
The discount is only applied if it is **20% or higher**; otherwise, the original price is returned.  

This project demonstrates:
- Function creation
- User input handling
- Conditional logic
- Basic error handling for invalid inputs

---

## 🚀 Features
- Calculates discount only if it’s **20% or more**.
- Returns the original price if the discount is less than 20%.
- Handles invalid (non-numeric) user inputs gracefully.
- Provides a clean and user-friendly output.

---

## 📂 Function Description
```python
def calculate_discount(price, discount_percent):
    """
    Calculate final price after discount if discount >= 20%, 
    else return original price.
    """
