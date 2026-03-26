# 🔐 Password Strength Analyzer with Custom Wordlist Generator

## 📌 Project Description
This project is a Python-based cybersecurity tool that analyzes password strength and generates custom wordlists based on user inputs. It helps demonstrate how weak passwords can be guessed using common attack techniques.

The tool uses the zxcvbn library for password strength analysis and provides feedback to improve password security.

---

## 🚀 Features
- Password strength analysis (score 0–4)
- Feedback and suggestions for stronger passwords
- Custom wordlist generation using:
  - Name
  - Birth year
  - Pet name
- Pattern-based password creation:
  - Numeric patterns (123)
  - Year combinations
  - Special characters (@, _)
- Leetspeak transformations (e.g., a → @, o → 0)
- GUI interface using Tkinter
- Export wordlist to `.txt` file

---

## 🛠️ Technologies Used
- Python
- zxcvbn
- Tkinter
- Command Prompt

---

## 📂 Project Structure
Password_Strength_Analyzer/
│
├── password_gui.py # Main GUI application
├── password_tool.py # CLI version
├── custom_wordlist.txt # Generated wordlist
├── Project_Report.pdf # Project documentation

---

## ▶️ How to Run
1. Install dependencies:
2.  pip install zxcvbn
3. Run the application:
4. python password_gui.py 
---

## 📸 Output
- GUI interface for user input
- Password strength result popup
- Generated wordlist saved as `custom_wordlist.txt`

---

## 🎯 Objectives
- Analyze password strength
- Demonstrate weak password patterns
- Generate attack-based wordlists
- Improve cybersecurity awareness

---

## 📈 Future Enhancements
- Add advanced GUI design
- Integrate real-time breach detection
- Add machine learning-based predictions

---

## 👤 Author
Your Name
