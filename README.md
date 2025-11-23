### 3.3 📝 Turning Commands into a Script (weight: 4)

**Weight:** 4  
**Description:** Turning repetitive commands into simple scripts  

**Key Knowledge Areas:**  
- 💻 Basic shell scripting  
- 🖊️ Awareness of common text editors (`vi` and `nano`)  

**Partial List of Key Knowledge / Notes:**  
- **#! (shebang)** 🐚: Defines script interpreter  
  - Example: `#!/bin/bash` at the top of a script  
- **/bin/bash** 🖥️: Standard Bash shell path used in scripts  
- **Variables** 🔢: Store and reuse values  
  - Example: `NAME="Jose"` → Use `$NAME` in script  
- **Arguments** 🎯: Pass values to scripts  
  - `$1`, `$2`, … → First, second argument  
  - Example: `./script.sh arg1 arg2`  
- **for loops** 🔄: Repeat commands over a list  
  - Example:  
    ```bash
    for FILE in *.txt; do
        echo "Processing $FILE"
    done
    ```  
- **echo** 🗣️: Print output to terminal  
  - Example: `echo "Hello World"`  
- **Exit status** ✅: Indicates success/failure  
  - `0` → Success, non-zero → Error  
  - Example: `echo $?` shows last command status  

**⚡ Quick Tips / Practice Focus:**  
- Always start scripts with `#!/bin/bash`  
- Practice creating variables and referencing them with `$`  
- Pass and use arguments `$1`, `$2`  
- Combine `for` loops with `echo` to automate repetitive tasks  
- Check exit status after commands to handle errors  
- Use `nano` or `vi` to create and edit scripts efficiently  
