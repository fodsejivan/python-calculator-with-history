# python-calculator-with-history
# 🧮 Python Calculator with History

A simple command-line calculator built using Python that performs basic arithmetic operations and stores calculation history in a file.

---

## 🚀 Features

- Perform basic operations:
  - Addition (+)
  - Subtraction (-)
  - Multiplication (*)
  - Division (/)
- Stores calculation history in a text file
- View previous calculations anytime
- Clear history when needed
- User-friendly CLI interface

---

## 📂 Project Structure

```
.
├── calculator.py
├── history.txt
└── README.md
```

---

## 🛠️ How It Works

- User enters input in the format:
  number operator number  
  Example: `8 + 8`

- Result is displayed instantly  
- Calculation is saved in `history.txt`

### Commands:
- `history` → Show past calculations  
- `clear` → Clear history  
- `exit` → Exit program  

---

## ▶️ How to Run

1. Make sure Python is installed  
2. Clone this repository or download files  
3. Run the program:

```bash
python calculator.py
```

---

## 💡 Example Usage

```
Enter calculation: 10 + 5
Result: 15

Enter calculation: history
10 + 5 = 15

Enter calculation: clear
History_cleared.

Enter calculation: exit
Goodbye
```

---

## ⚠️ Valid Input Format

- Input must be in this format:
  number operator number  

- Example:
  5 * 6  

- Invalid formats will show an error message  

---

## 🔒 Error Handling

- Prevents division by zero  
- Handles invalid operators  
- Validates input format  

---

## 📈 Future Improvements

- Add advanced operations (%, power, square root)  
- GUI version using Tkinter  
- Add decimal precision control  
- Store history with timestamps  
- Export history to CSV  

---

## 👨‍💻 Author

**Jivan Fodase**

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
