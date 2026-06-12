# 🔍 Grep Command and Visual Editor (VI)

## 1. Search Text in a File

Search for the word `Telusko` in a file.

```sh
grep "Telusko" telusko.txt
```

---

## 2. Useful Grep Options

Case-insensitive search:

```sh
grep -i "Telusko" telusko.txt
```

Display lines that do not contain the word:

```sh
grep -v "Telusko" telusko.txt
```

Case-insensitive search for `telusko`:

```sh
grep -i "telusko" telusko.txt
```

Count matching lines:

```sh
grep -c "telusko" telusko.txt
```

Count occurrences of `Telusko`:

```sh
grep -c "Telusko" telusko.txt
```

---

## 3. Compare Two Files

Compare the contents of two files.

```sh
diff telusko.txt linux.txt
```

---

## 4. Visual Editor (VI)

Open a file using the VI editor.

```sh
vi linux-learning.txt
```

### Common Commands

Save and Quit:

```sh
Esc :wq
```

Quit Without Saving:

```sh
Esc :q!
```