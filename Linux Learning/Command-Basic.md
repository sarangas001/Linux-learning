# 🐧 Linux Basic Commands

## 1. Present Working Directory

Displays the current directory path.

```sh
pwd
```

---

## 2. Create Directory

Creates a new directory named `telusko`.

```sh
mkdir telusko
```

---

## 3. Check Contents of Current Directory

List files and directories.

```sh
ls
```

Detailed list:

```sh
ls -l
```

Reverse order:

```sh
ls -lr
```

Sort by modification time (oldest first):

```sh
ls -ltr
```

---

## 4. Create Empty Text File

Creates an empty file named `linux.txt`.

```sh
touch linux.txt
```

---

## 5. Remove Empty Folder

Deletes an empty directory.

```sh
rmdir telusko
```

---

## 6. Remove Folder with Files

Deletes a directory and all its contents.

```sh
rm -rf telusko
```

---

## 7. Remove Files

Delete a specific file:

```sh
rm teluso.txt
```

Delete all `.txt` files:

```sh
rm *.txt
```

---

## 8. Rename a File

Rename `aws.txt` to `azure.txt`.

```sh
mv aws.txt azure.txt
```

---

## 9. Move File to Directory

Move `azure.txt` into the `telusko` directory.

```sh
mv azure.txt telusko
```

---

## 10. View and Create File Content

Display file content:

```sh
cat alien.txt
```

Create a file and add content:

```sh
cat > alien.txt
```

---

## 11. Append and Reverse Content

Append content to an existing file:

```sh
cat >> info.txt
```

Display file content in reverse line order:

```sh
tac info.txt
```

Display characters in each line reversed:

```sh
rev info.txt
```

---

## 12. Copy Files

Copy content from `alien.txt` to `info.txt`.

```sh
cp alien.txt info.txt
```

---

## 13. Merge Files

Combine multiple files into a new file.

```sh
cat alien.txt info.txt > linux.txt
```

---

## 14. View File Preview and Command History

Show first 10 lines:

```sh
head linux.txt
```

Show last 10 lines:

```sh
tail linux.txt
```

Display command history:

```sh
history
```