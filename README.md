# Python Data Structures: Strings & Tuples

A collection of foundational Python exercises demonstrating operations on **Strings** and **Tuples**, implemented in Google Colab (`Data Structures - Strings & Tuples.ipynb`).

---

## 📋 Overview & Topics Covered

### 1. String Concatenation
Combining multiple strings sequentially using the `+` operator with spacing.
* **Step 1:** Concatenate `"Hello"` and `"Uma,"` to produce `"Hello Uma,"`.
* **Step 2:** Append `"welcome to Python programming"` to generate the full greeting: `"Hello Uma, welcome to Python programming"`.

### 2. String Slicing & Indexing
Extracting specific characters and substrings from `'Hello Uma, welcome to Python programming'`:
* **First Character:** `text[0]` → `'H'`
* **Last Character:** `text[39]` → `'g'`
* **First 5 Characters:** `text[:5]` → `'Hello'`
* **Last 11 Characters:** `text[-11:]` → `'programming'`
* **Reverse String:** `text[::-1]` → `'gnimmargorp nohtyP ot emoclew ,amU olleH'`
* **Substring Extraction:** `text[-18:-12]` → `'Python'`

### 3. String Methods
Applying built-in string manipulation methods on `strM = "Python beginner tutorial"`:
* **Uppercase:** `strM.upper()` → `"PYTHON BEGINNER TUTORIAL"`
* **Lowercase:** `strM.lower()` → `"python beginner tutorial"`
* **Capitalize:** `strM.capitalize()` → `"Python beginner tutorial"`
* **Character Count:** `strM.count('t')` → `3`
* **Substring Replacement:** `strM.replace("Python", "Machine Learning")` → `"Machine Learning beginner tutorial"`

### 4. Tuples (Creation, Modification & Access)
Working with immutable sequences using `t1 = (10, 20, 30)` and `t2 = (40, 50, 60)`:
* **Concatenation:** `t_combine = t1 + t2` → `(10, 20, 30, 40, 50, 60)`
* **Repetition:** `t_combine * 3` → `(10, 20, 30, 40, 50, 60, 10, 20, 30, 40, 50, 60, 10, 20, 30, 40, 50, 60)`
* **Access 3rd Element:** `t_combine[2]` → `30`
* **Access First 3 Elements:** `t_combine[:3]` → `(10, 20, 30)`
* **Access Last 3 Elements:** `t_combine[-3:]` → `(40, 50, 60)`

---

