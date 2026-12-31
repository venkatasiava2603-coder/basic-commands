# 1.1 Practicing Basic UNIX Commands

## Step 1-2: System Information
Command: whoami, pwd, date, uname -a
Output: User name, current directory, date and system details displayed

## Step 3: Creating Files
Command: touch file1.txt
Command: cat > sample.txt
Output: sample.txt created with Hello Unix, Welcome to Linux Lab, Hello Students, Unix is Powerful

## Step 4: cp, mv, rm
Command: cp sample.txt copy.txt
Command: mv copy.txt backup.txt
Command: rm file1.txt
Output: File copied, renamed and deleted successfully

## Step 5: Directory Commands
Command: mkdir myfolder, cd myfolder, pwd, cd .., rmdir myfolder
Output: Directory created, entered, removed successfully

## Step 6: cat, more, head, tail
Command: cat sample.txt
Output: Hello Unix, Welcome to Linux Lab, Hello Students, Unix is Powerful
Command: head -2 sample.txt
Output: Hello Unix, Welcome to Linux Lab
Command: tail -2 sample.txt
Output: Hello Students, Unix is Powerful

## Step 7: grep, egrep, fgrep, sort, uniq, cut, paste, tr
Command: grep "Hello" sample.txt
Output: Hello Unix, Hello Students
Command: sort sample.txt
Output: Hello Students, Hello Unix, Unix is Powerful, Welcome to Linux Lab
Command: sort sample.txt | uniq
Output: Duplicate lines removed
Command: cut -d' ' -f1 sample.txt
Output: Hello, Welcome, Hello, Unix
Command: tr 'a-z' 'A-Z' < sample.txt
Output: HELLO UNIX, WELCOME TO LINUX LAB

## Step 8: cmp and diff
Command: cmp sample.txt backup.txt
Command: diff sample.txt backup.txt
Output: No difference, files are same

## Step 9: wc
Command: wc sample.txt
Output: Lines, words and characters count displayed
Command: wc -l sample.txt
Command: wc -w sample.txt
Command: wc -c sample.txt
