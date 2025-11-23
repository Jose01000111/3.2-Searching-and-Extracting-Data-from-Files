### 3.2 🔍 Searching and Extracting Data from Files (weight: 3)

**Weight:** 3  
**Description:** Search and extract data from files in the home directory  

**Key Knowledge Areas:**  
- 🖥️ Command line pipes  
- ⬇️ I/O redirection  
- 🔣 Basic Regular Expressions using `.`, `[ ]`, `*`, `?`  

**Partial List of Key Knowledge / Notes:**  
- **grep** 🕵️: Search text in files using patterns  
  - Example: `grep "pattern" file.txt` → Search for "pattern" in file.txt  
  - `grep -i "pattern" file.txt` → Case-insensitive search  
  - `grep -r "pattern" ./` → Recursive search in directories  
- **less** 📖: View files page by page  
  - Example: `less file.txt` → Navigate with arrows, `q` to quit  
- **cat, head, tail** 📜:  
  - `cat file.txt` → Display full file  
  - `head -n 10 file.txt` → First 10 lines  
  - `tail -n 10 file.txt` → Last 10 lines  
  - `tail -f file.txt` → Follow a file as it grows  
- **sort** 🔢: Sort lines in a file  
  - `sort file.txt` → Alphabetical order  
  - `sort -r file.txt` → Reverse order  
- **cut** ✂️: Extract specific columns or fields  
  - `cut -d ":" -f1 /etc/passwd` → First field using `:` as delimiter  
- **wc** 🧮: Count lines, words, characters  
  - `wc file.txt` → Displays lines, words, characters  
  - `wc -l file.txt` → Only line count  

**⚡ Quick Tips / Practice Focus:**  
- Combine commands with pipes: `cat file.txt | grep "pattern" | sort`  
- Redirect output to files: `grep "pattern" file.txt > results.txt`  
- Use regex symbols:  
  - `.` → any single character  
  - `[ ]` → match any listed character  
  - `*` → zero or more of preceding character  
  - `?` → zero or one of preceding character
