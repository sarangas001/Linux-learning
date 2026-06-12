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

-----

# ✏️ SED Command

## 1. Replace First Occurrence in Each Line

Replace `TeluskoAI` with `Telusko`.

```sh
sed -i 's/TeluskoAI/Telusko/' telusko.txt
```

View file content:

```sh
cat telusko.txt
```

---

## 2. Replace All Occurrences

Replace all occurrences of `TeluskoAI` with `Telusko`.

```sh
sed -i 's/TeluskoAI/Telusko/g' telusko.txt
```

View file content:

```sh
cat telusko.txt
```

---

## 3. Replace All Matching Words

Replace all occurrences of `Telusko` with `TeluskoAI`.

```sh
sed -i 's/Telusko/TeluskoAI/g' telusko.txt
```

View file content:

```sh
cat telusko.txt
```

---

## 4. Delete a Specific Line

Delete line 4 from the file.

```sh
sed -i '4d' telusko.txt
```

View file content:

```sh
cat telusko.txt
```

---

## 5. Delete the First Line

```sh
sed -i '1d' telueko.txt
```

```sh
sed -i '1d' telusko.txt
```

View file content:

```sh
cat telusko.txt
```

---

## 6. Insert a Line at a Specific Position

Insert text before line 4.

```sh
sed -i '4i\telusko has live courses too' telusko.txt
```

View file content:

```sh
cat telusko.txt
```

---

## 7. Delete the Last Line

```sh
sed -i '$d' telusko.txt
```

View file content:

```sh
cat telusko.txt
```

---

## 8. Append a Line at the End of the File

```sh
sed -i '$a\You like it or not linux is must for devOps' telusko.txt
```

View file content:

```sh
cat telusko.txt
```