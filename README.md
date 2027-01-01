# majOSTOOLKIT
# Linux System Administration and Process Management Toolkit

OS Major Assignment, Department of Data Science.

**Group members:** Haseeb Hassan (16244), Muhammad Awais (17047), Shaheer Ameen (17113)
**Submitted to:** Mam Laiba Shahi

A menu-driven C++ program for Ubuntu Linux. It covers system information, process
monitoring, file management, fork(), exec(), wait()/waitpid(), orphan and zombie
processes, file permissions, and an integration challenge.

## Files

- `main.cpp`: the full source code
- `docs/OS Major Assign Report.pdf`: project report
- `docs/OS_Toolkit_Presentation.pptx`: presentation slides

## Build and run

```bash
g++ -Wall -std=c++17 -o toolkit main.cpp
./toolkit
```

Run it inside the folder where you want files created. The program writes
`toolkit.log` and a `Backup/` folder there.
