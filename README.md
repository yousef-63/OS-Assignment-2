#Assignment 2
#Description
In this lab we learned how to create process using fork() and learned what linker and loader does
#Requirements
ubuntu
gcc
nano
ldd
git
#Installation
```bash
sudo apt update
sudo apt install build-essential git
```
#Usage
compile:
```bash
make
```
run process:
```bash
./process_creation
```
run linker:
```bash
./output_program
```
run loader:
```bash
./simple_program
```
display library:
```bash
ldd simple_program
```
#Project Files
- `process_creation.c` creates child process using fork()
- `file1.c` defines hello() function
- `file2.c` calls hello() function from file1.c
- `simple_program.c` explains program execution and dynamic library dependencies
- `Makefile` automates the compilation of three programs
- `23102361Assignment2OS.txt` code explanations
- `README.md` provides project documentation
- `LICENSE` licensing terms
## Author
Yousef Khalid Mohammed Onsey Nafea 23102361
## License
[MIT License](LICENSE)
