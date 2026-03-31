# Open Source Audit – LibreOffice on Fedora 43

**Student Name:** Arushi Wadhwa

**Registration Number:** 24BCE11240

**Course:** Open Source Software

**Software Chosen:** LibreOffice

---

## Project Overview

I audited LibreOffice, the known free office suite from The Document Foundation for this project.

LibreOffice is a tool.

I looked into its history and license.

I also looked into how it fits into the Linux ecosystem.

Then I compared it with office software.

I wrote five Bash scripts to practice some scripting concepts.

---

## System Details

- **OS:** Fedora 43

- **Kernel:** you can check yours with `uname -r`

- **LibreOffice Version:** 26.2.0.3

- **Shell:** Bash

---

## Repository Structure

```

oss-audit-24BCE10976/

├── README.md

├── Project_Report.pdf

├── scripts/

│   ├── script1_system_identity.sh

│   ├── script2_package_inspector.sh

│   ├── script3_disk_auditor.sh

│   ├── script4_log_analyzer.sh

│   └── script5_manifesto_generator.sh

└── screenshots/

├── script1_run.png

├── script2_run.png

├── script3_run.png

├── script4_run.png

└── script5_run.png

```

---

## Script Descriptions

### Script 1 – System Identity Report

This script prints basic system info.

It prints Fedora version, kernel version and current user.

It also prints home directory, uptime and current date and time.

Then it prints license info for Fedora and Linux.

Finally it prints a details about LibreOffice.

I used variables and command substitution to write this script.

I used a bit of formatting with echo

To run this script use this command:

```bash

./scripts/script1_system_identity.sh

```

### Script 2 – FOSS Package Inspector

This script checks if LibreOffice is installed.

If it is the script shows the version, release, license and summary.

I used if-else and rpm commands to write this script.

I also used grep and case commands.

To run this script use this command:

```bash

./scripts/script2_package_inspector.sh

```

### Script 3 – Disk and Permission Auditor

This script goes through some Linux directories.

It reports the size of each directory and the owner.

It also reports the permissions and whether the LibreOffice config folder exists.

I used arrays. For loops to write this script.

I used du ls, awk and cut commands too.

To run this script use this command:

```bash

./scripts/script3_disk_auditor.sh

```

### Script 4 – Log File Analyzer

This script reads a log file line by line.

It counts how times a keyword appears.

The default keyword is "error".

It also shows the 5 matching lines.

I used command-line arguments. While read loops to write this script.

I used grep and tail commands too.

To run this script use this command:

```bash

sudo./scripts/script4_log_analyzer.sh /var/log/messages

```

You can also pass a keyword:

```bash

sudo./scripts/script4_log_analyzer.sh /var/log/messages warning

```

### Script 5 – Open Source Manifesto Generator

This script asks three questions.

Then it builds a open source manifesto" based on the answers.

The result is saved to a text file. Displayed on screen.

I used read. Variables to write this script.

I used string concatenation. Writing to files too.

To run this script use this command:

```bash

./scripts/script5_manifesto_generator.sh

```

---

## Dependencies

You need the following tools to run these scripts.

Most of them are already present on a Fedora system.

You need Bash and LibreOffice.

You also need RPM package manager and some basic commands like grep and awk.

You need sudo too. Only for script 4.

---

## How to Run Everything

1.. Download this repository.

2. Open a terminal inside the project folder.

3. Make all scripts executable with this command:

```bash

chmod +x scripts/*.sh

```

4. Run the scripts one by one:

```bash

./scripts/script1_system_identity.sh

./scripts/script2_package_inspector.sh

./scripts/script3_disk_auditor.sh

sudo./scripts/script4_log_analyzer.sh /var/log/messages

./scripts/script5_manifesto_generator.sh

```

---

## Screenshots

The screenshots folder contains a screenshot for each script.

You can see what the output looks like.

The files are named script1_run.png through script5_run.png.

---

## Final Thoughts

This project helped me get comfortable with open source software and Linux.

LibreOffice is an example of how a community-driven project can offer a solid alternative to proprietary software.

I learned a lot about LibreOffice. Shell scripts.

I am happy, with what I accomplished.

LibreOffice is a tool and I will continue to use it.