# 🧠 Autocorrect Keyboard System Using Python

An intelligent **Autocorrect Keyboard System** developed using **Python**, **Jupyter Notebook**, and the **pyspellchecker** library.  
This project detects misspelled words from user input and automatically provides correction suggestions to improve typing accuracy and enhance user experience.

---

## 🚀 Features

✅ Detects misspelled words automatically  
✅ Provides autocorrection suggestions  
✅ Beginner-friendly Python project  
✅ Interactive execution in Jupyter Notebook  
✅ Improves typing speed and accuracy  
✅ Lightweight and easy to understand

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Jupyter Notebook | Development Environment |
| pyspellchecker | Spell Checking and Autocorrection |

---

## 🎯 Project Objective

The main objective of this project is to develop an autocorrect system that can:

- Identify misspelled words
- Provide automatic correction suggestions
- Improve typing accuracy
- Reduce manual correction effort
- Enhance user experience during typing

---

## 📦 Installation

### Step 1: Install Python

Download Python from:

https://www.python.org/

---

### Step 2: Install Jupyter Notebook

```bash
pip install notebook
```

---

### Step 3: Install Required Library

```bash
pip install pyspellchecker
```

---

## ▶️ How to Run the Project

### Step 1: Open Jupyter Notebook

```bash
jupyter notebook
```

---

### Step 2: Create a New Notebook

Create a new Python notebook (`Python 3`).

---

### Step 3: Copy and Run the Code

```python
from spellchecker import SpellChecker

# Create SpellChecker object
spell = SpellChecker()

# Function for autocorrection
def autocorrect_text(text):

    words = text.split()
    corrected_words = []

    print("\n--- Spell Checking Results ---\n")

    for word in words:

        clean_word = word.strip(".,!?;:")

        # Check spelling
        if clean_word.lower() not in spell:

            correction = spell.correction(clean_word)
            suggestions = spell.candidates(clean_word)

            print("Misspelled Word :", clean_word)
            print("Suggested Correction :", correction)
            print("Other Suggestions :", suggestions)
            print()

            corrected_words.append(correction)

        else:
            corrected_words.append(word)

    corrected_text = " ".join(corrected_words)

    return corrected_text


# User Input
input_text = input("Enter your text: ")

# Corrected Output
corrected_output = autocorrect_text(input_text)

print("\nCorrected Text:")
print(corrected_output)
```

---

## 📌 Example

### Input

```text
I am lernning Pythn progrmming
```

### Output

```text
Misspelled Word : lernning
Suggested Correction : learning

Misspelled Word : Pythn
Suggested Correction : Python

Misspelled Word : progrmming
Suggested Correction : programming

Corrected Text:
I am learning Python programming
```

---

## ⚙️ Project Workflow

1. User enters text input
2. Text is split into words
3. SpellChecker checks each word
4. Misspelled words are identified
5. Suggestions are generated
6. Corrected text is displayed

---

## ✅ Advantages

- Fast spelling correction
- Improves typing accuracy
- Easy to implement
- Beginner-friendly project
- Can be integrated into larger applications

---

## ❌ Limitations

- Limited contextual understanding
- Works mainly for English words
- Suggestions may not always be perfect

---

## 🔮 Future Enhancements

- Real-time keyboard integration
- Grammar correction support
- AI-based contextual correction
- Voice typing support
- Multilingual support

---

## 📈 Expected Outcome

The project successfully identifies misspelled words and automatically provides correction suggestions, thereby improving text input accuracy and enhancing the typing experience.

---

## 🏁 Conclusion

This project demonstrates the practical implementation of Python and Natural Language Processing (NLP) concepts in developing an autocorrect system. Using the `pyspellchecker` library, the application effectively detects and corrects spelling mistakes in user-entered text.

---

## 👨‍💻 Author

**Sagnik Majumder**

---

## 📄 License

This project is created for educational and learning purposes.
