# 🌐 Linux Network and Utility Commands

## 1. Install Git

Install Git using YUM package manager.

```sh
sudo yum install git
```

Check Git version:

```sh
git -v
```

---

## 2. Install Maven

Install Maven using DNF package manager.

```sh
sudo dnf install maven
```

---

## 3. Download Files Using Wget

Download a file from a URL.

```sh
wget https://...
```

---

## 4. Access APIs Using Curl

Send a request to the GitHub API.

```sh
curl https://api.github.com
```

---

## 5. Check Network Connectivity

Ping Google's server.

```sh
ping www.google.com
```

---

## 6. Check Memory Usage

Display memory usage information.

```sh
free
```

---

## 7. Monitor Running Processes

Display real-time system processes.

```sh
top
```

---

## 8. Create ZIP Archive

Compress all text files into a ZIP archive.

```sh
sudo zip devops *.txt
```

---

## 9. View ZIP Archive Contents

Display the contents of a ZIP file.

```sh
sudo zip -sf devops.zip
```

---

## 10. Add Files to ZIP Archive

Create a new file.

```sh
touch k8s.txt
```

Add the file to an existing ZIP archive.

```sh
sudo zip -r devops.zip k8s.txt
```

View ZIP archive contents.

```sh
zip -sf devops.zip
```

---

## 11. Extract ZIP Archive

Unzip the archive.

```sh
unzip devops.zip
```

---

## 12. Delete ZIP Archive

Delete the ZIP file.

```sh
rm devops.zip
```

Force delete the ZIP file.

```sh
sudo rm -f devops.zip
```

---

## 13. Locate Files

Search for a file.

```sh
locate linux.txt
```

Install the locate utility.

```sh
sudo dnf install locate
```

Search for a file.

```sh
locate telusko.txt
```

Update the locate database.

```sh
sudo updatedb
```

Search again after updating the database.

```sh
locate telusko.txt
```

---

## 14. Locate Newly Created Files

Create a new file.

```sh
touch shell.sh
```

Search for the file.

```sh
locate shell.sh
```

Update the locate database.

```sh
sudo updatedb
```

Search again.

```sh
locate shell.sh
```

---

## 15. Find Files and Directories

Find a file in the current directory and subdirectories.

```sh
find -name telusko.txt
```

Find a file inside `/home`.

```sh
find /home -name telusko.txt
```

Find empty files.

```sh
find /home -type f -empty
```

Find empty directories.

```sh
find /home -type d -empty
```

```sh
find /home -type d -empty
```