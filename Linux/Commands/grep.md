- It is a command line utility for searching plain-text datasets for lines that match a regular expression in Linux and all UNIX systems. (Refer [[Input Validation#Regular Expressions And Pattern Matching]])
- Its name comes from the `ed` command `g/re/p` representing global regular expression search and print.
- It is used to search for specific words, phrases or patterns inside text files.

**Syntax for grep command:**
```shell
grep [options] pattern [files]
```
- `[options]` - These are command-line flags that modify the behavior of `grep`.
- `[pattern]` - This is the regular expression you want to search for.
- `[file]` - This is the name of the files you want to search within.
# Examples
**Searching for a word in a single file:**
```shell
grep "python" notes.txt
```
This will find all the occurrences of the word `python` in the file `notes.txt`.

**Searching for a word in multiple files:**
```shell
grep "python" file1.txt file2.txt file3.txt
```

**Searching recursively in all files of a directory:**
```shell
grep -r "error" /var/log
```
This will search for the word `error` in all files under the directory `/var/log`.
Here, `-r` tells `grep` to search recursively, meaning all subfolders within the directory will be searched.
# Options in `grep` Command
## Case Insensitivity
To make the search case insensitive, we can use the `-i` flag.
**For example:**
```shell
grep -i "UNix" file.txt
```
## Match Count
To display the number of match counts within the target file, we can use the `-c` flag.
**For example:**
```shell
grep -c "Unix" file.txt
```
## Files Containing The Target String
To display the files that contain the matching string, we can use the `-l` flag.
**For example:**
```shell
grep -l "Unix" *
```
## Whole Word Search
By default, `grep` matches the string even if it is a substring. To match the whole word, we can use the `-w` flag.
**For example:**
```shell
grep -w "Unix" file.txt
```

**Source article:** https://www.geeksforgeeks.org/linux-unix/grep-command-in-unixlinux/