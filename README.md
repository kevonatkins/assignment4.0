# Assignment 4 Interactive Calculator 

---

#  1. Overview 

- **REPL Interface**: Interactive Read-Eval-Print Loop for continuous user interaction.  
- **Arithmetic Operations**:  
  - `add` → Addition  
  - `subtract` → Subtraction  
  - `multiply` → Multiplication  
  - `divide` → Division (with zero-check)  
  - `power` → Exponentiation  
  - `modulus` → Remainder of division  
  - `log` → Logarithm of a number with a given base  

- **Error Handling**:  
  - Division by zero detection  
  - Invalid operation handling  
  - Input validation with both **LBYL** (Look Before You Leap) and **EAFP** (Easier to Ask Forgiveness than Permission) paradigms  
- **History Tracking**: View all calculations performed in a session  
- **Special Commands**: `help`, `history`, and `exit`

# 2. Setup 

   1. **Clone the repository**
   ```bash
   git clone <git@github.com:kaw393939/module4_is601.git>
   cd <module4_is601> 
   ``` 
   2. **Create a virtual environment**
   ```bash
   python3 -m venv venv
   source venv/bin/activate   
   ```

   3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

# 3. Running the Calculator(VSCODE)

   Run the REPL:
   ```bash
   python main.py 

   ```  
   Example usage: 
   ```sql 
   Enter an operation (add, subtract, multiply, divide, power, modulus, log ) and two numbers, or 'exit' to quit: add 2 3
   Result: 5.0
   ```
   Type "exit" to quit. 

# 4. Running Tests 

   Run all tests. 
   ```bash 
   pytest 
   ```
   Run with coverage
   ```bash
   pytest --cov=app --cov-report=term-missing
   ```
Coverage must be 100% for GitHub Actions to pass.
