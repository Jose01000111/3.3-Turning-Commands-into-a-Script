### 3.3 📝 Turning Commands into a Script (weight: 4)

**Weight:** 4  
**Description:** Turning repetitive commands into simple scripts  

**Key Knowledge Areas:**  
- 💻 Basic shell scripting  
- 🖊️ Common text editors (`vi` and `nano`)  

**Partial List of Key Knowledge / Notes:**  

**Script Basics** 🐚  
- Shebang (`#!/bin/bash`) defines the interpreter  
- `/bin/bash` is the standard Bash shell path  
- Scripts can be made executable with `chmod +x script.sh`  
- Run scripts using `./script.sh` from the terminal  

**Variables & Arguments** 🔢🎯  
- Variables store values: `NAME="Jose"` → referenced as `$NAME`  
- Command substitution: `DATE=$(date)` → stores command output in variable  
- Script arguments: `$1`, `$2`, … `$#` = number of arguments, `$@` = all arguments  
- Example usage: `echo "First argument: $1"`  
- Good practice: Quote variables `"${NAME}"` to avoid word splitting  

**Control Flow & Output** 🔄🗣️  
- `for` loops: Iterate over files, numbers, or lists  
  - Example: `for FILE in *.txt; do echo "Processing $FILE"; done`  
- `while` loops: Execute commands while a condition is true  
  - Example: `while [ $COUNT -lt 5 ]; do echo $COUNT; COUNT=$((COUNT+1)); done`  
- `if` statements: Conditional execution  
  - Example: `if [ -f file.txt ]; then echo "File exists"; fi`  
- `echo`: Print text or variable values to terminal  
  - Example: `echo "Hello, $NAME"`  
- Redirect output to file: `echo "Hello" > output.txt`  

**Exit Status** ✅  
- Every command returns a status code: `0` = success, non-zero = error  
- Use `echo $?` to see last command’s exit status  
- Can exit script manually: `exit 0` (success) or `exit 1` (failure)  

**Text Editors** 🖊️  
- `nano`: simple, beginner-friendly editor  
- `vi`: powerful editor with modes (`i` insert, `Esc` + `:wq` to save & quit)  
- Always save scripts with Unix line endings  

**⚡ Quick Tips / Practice Focus:**  
- Always start scripts with `#!/bin/bash`  
- Use variables, command substitution, and arguments for flexibility  
- Combine `for` loops, `if` statements, and `echo` to automate repetitive tasks  
- Redirect output to files for logging results  
- Test scripts with multiple files, arguments, and error conditions  
- Check exit status after commands to detect errors  
- Use `nano` or `vi` efficiently to create, edit, and debug scripts  

