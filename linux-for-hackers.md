# linux for hackers

### User Information Commands&#xD;

whoami - prints the username of the currently logged-in user.

```bash
whoami
```

pwd - prints the absolute path of the current working directory.

```bash
pwd
```

### Output / Display Commands&#xD;

echo - outputs text or variable values to stdout.

```bash
echo "Hello World"
echo "text" >> file.txt
```

cd - changes the current working directory.

```bash
cd Desktop
cd .. 
cd ~
```

cat - concatenates and displays file contents.

```bash
cat file.txt
```

ls - lists directory contents.

```bash
ls 
ls -a 
```

### File Creation & Management Commands&#xD;

touch - creates empty files or updates file timestamps.

```bash
touch payload.sh
touch -t 99999999 f
```

rm - removes files or directories.

```bash
rm file.txt
rm -rf /tmp/root
```

cp - copies files or directories.

```bash
cp file1.txt file2.txt
cp old.txt new.txt
```

mv - moves or renames files.

```bash
mv 1.txt 2.txt
```

mkdir - creates new directories.

```bash
mkdir test
```

ln - creates hard or symbolic links.

```bash
ln -s /etc/passwd /tmp/p
```

### File Searching & Inspection Commands&#xD;

find - searches for files by name, permissions, size, owner, or type.

```bash
find -name test
find . -type f ! -empty #find all files that are NOT empty
```

file - determines the true type of file regardless of extension.

```bash
file suspicious.bin
file image.jpg
```

grep - searches for patters in files using regex.

```bash
grep "root" /etc/passwd
```

diff - compares two files line by line.

```bash
diff file1.txt file2.txt
```

### Help & Documentation Commands&#xD;

help - displays help for bash built-in commands.

```bash
help cd 
```

man - opens the namual page for any command.

```bash
man grep
man ls
```

### Wildcard Characters

\* : matches any number of characters.

```bash
ls *.jpg
```

? : matches exactly one single character.

```bash
rm file?.txt
```

\[ ] : matches the character contained within the brackets.

```bash
cp [abc]* /tmp
```

\[! ] or \[^ ] : matches any character not listed inside the brackets.

```ballerina
ls [!0-9]*
```

### I/O Redirection and Stream Management

\| - Connects the standard output of one command directly into the standard input of another, creating a sequential chain of data.

```bash
cat names.txt | sort
```

\> - Overwrites a file with the standard output of a command.

```bash
ls > output.txt
```

\>> - Appends the standard output of a command to the end of an existing file.

```bash
echo "new line" >> log.txt
```

< - Redirects the contents of a file to be used as standard input for a command.

```bash
sort < list.txt
```

#### File Descriptor

A file descriptor is a non-negative integer that the Linux kernel uses as a unique identifier for an open file or I/O stream. By default, every process starts with three standard descriptors: `0` for Standard Input (stdin), `1` for Standard Output (stdout), and `2` for Standard Error (stderr). When you redirect output, you are essentially telling the shell to point these numeric indexes toward a specific file instead of the terminal.

Usage: `ls -l /root 2> error.log` _(This uses file descriptor `2` to redirect only error messages to a file while letting normal output show on the screen.)_

sed - A stream editor used to parse and transform text within a data stream.

```bash
sed 's/apple/orange/' fruits.txt
```

tee - Reads standard input and writes it to both standard output and one or more files.

```bash
ls | tee directory_list.txt
```

#### Process substitution

Process Substitution allows you to take the output of a command and feed it into another program as if it were an actual file. It creates a temporary "alias" for the data, which is useful for commands that expect a file path as an argument rather than a direct stream of text.

usage: cat <(echo hi)

mkfifo - Creates a named pipe (a special file) that allows independent processes to communicate.

```bash
mkfifo my_pipe
```

### Shell Variable Essentials

\= : Used to assign a value to a variable name

```bash
NAME="Gemini"
```

$ : Used to access or "expand" the value stored inside a variable

```bash
echo $NAME
```

read : A command that pauses execution to take input from the user and save it into a variable

```bash
read USER_INPUT
```

export : Marks a local shell variable to be passed down to any child processes or scripts started from that session.

```bash
export PATH
```

env : A command that lists all current environment variables or runs a program in a modified environment.

```bash
env
```

### Data Manipulation

tr : Short for translate, it is used to swap, delete, or squeeze specific characters (like changing lowercase to uppercase).

```bash
echo "hello world" | tr 'a-z' 'A-Z'
```

head : Displays the beginning of a file, showing the first 10 lines by default.

```bash
head -n 5 data.txt
```

cut : Used to extract specific columns or sections from each line of a file based on a delimiter or character position.

```bash
cut -d " " -f 1 scores.txt
```

sort : Arranges the lines of a text file in a specific order, such as alphabetical or numerical.

```bash
sort names.txt
```

### Processes and Jobs

ps : Displays a snapshot of the currently active processes.

```bash
ps -ef
```

kill : Sends a signal to a process to terminate it using its ID.

```bash
kill PID
```

ctrl + c : Sends a signal to immediately stop and terminate the foreground process.

```bash
ctrl + c
```

ctrl + z : Suspends the current foreground process and moves it to the background.

```bash
ctrl + z
```

fg : Brings a backgrounded or suspended job back into the foreground.

```bash
fg
```

bg : Resumes a suspended job by running it in the background.

```bash
bg
```

& : Executes a command in the background immediately upon starting.

```bash
python script.py &
```

$? : An environment variable that holds the exit status of the last executed command.

```bash
echo $?
```

### Permissions

chown : Changes the owner of a file or directory.

```bash
chown phantom file.txt
```

chgrp : Changes the group ownership of a file or directory.

```bash
chgrp developers file.txt
```

chmod :Changes file permissions for user, group, and others.

```bash
chmod ugo+rwx file.txt
```

\- : Removes a permission.

```bash
chmod g-w file.txt
```

\+ : Adds a permission.

```bash
chmod u+x script.sh 
```

\= : Sets exact permissions (replaces old ones).

```bash
chmod o=r file.txt
```

, : chains multiple modes.

```bash
chmod u+r,g=x,o=rw file.txt
```

#### Changing permissions with decimal notation

<table data-search="false"><thead><tr><th>Binary</th><th>Octal</th><th>Permissions</th></tr></thead><tbody><tr><td>000</td><td>0</td><td>---</td></tr><tr><td>001</td><td>1</td><td>--x</td></tr><tr><td>010</td><td>2</td><td>-w-</td></tr><tr><td>011</td><td>3</td><td>-wx</td></tr><tr><td>100</td><td>4</td><td>r--</td></tr><tr><td>101</td><td>5</td><td>r-x</td></tr><tr><td>110</td><td>6</td><td>rw-</td></tr><tr><td>111</td><td>7</td><td>rwx</td></tr></tbody></table>
