## Training
```
                ┌───────────────────────────┐
                │   START: Free Resources   │
                │   (Open Mainframe Project │
                │    + GNUCobol compiler)   │
                └─────────────┬─────────────┘
                              │
                              ▼
                ┌───────────────────────────┐
                │   Step 1: Basics          │
                │   - Learn COBOL syntax    │
                │   - Hello World program   │
                │   - Free tutorials (e.g., │
                │     Open Mainframe, GNU)  │
                └─────────────┬─────────────┘
                              │
                              ▼
                ┌───────────────────────────┐
                │   Step 2: Data Division   │
                │   - Variables, records    │
                │   - Free GNUCobol docs    │
                │   - Practice with text    │
                │     files on Linux/Unix   │
                └─────────────┬─────────────┘
                              │
                              ▼
                ┌───────────────────────────┐
                │   Step 3: Procedure Div.  │
                │   - Control flow (IF, PERFORM) │
                │   - Free online exercises │
                │   - Run with GNUCobol     │
                └─────────────┬─────────────┘
                              │
                              ▼
                ┌───────────────────────────┐
                │   Step 4: File Handling   │
                │   - Sequential files      │
                │   - Free sample datasets  │
                │   - Practice batch jobs   │
                └─────────────┬─────────────┘
                              │
                              ▼
                ┌───────────────────────────┐
                │   Step 5: Projects        │
                │   - Build payroll system  │
                │   - Student records app   │
                │   - Use only free OS +    │
                │     GNUCobol compiler     │
                └─────────────┬─────────────┘
                              │
                              ▼
                ┌───────────────────────────┐
                │   Step 6: Community       │
                │   - Join Open Mainframe   │
                │   - Contribute to GitHub  │
                │   - Share free resources  │
                └─────────────┬─────────────┘
                              │
                              ▼
                ┌───────────────────────────┐
                │   GOAL: COBOL Fluency     │
                │   - Legacy maintenance    │
                │   - Modernization skills  │
                │   - 100% free stack       │
                └───────────────────────────┘

```

## Git Profiles
| Consultant / Group | Platform | Focus Area | GitHub Profile (COBOL Mention) |
|--------------------|----------|------------|--------------------------------|
| Michael Coughlan (COBOL Tutorial Author) | GitHub contributor | COBOL education, tutorials, modernization strategies | https://github.com/Apress/beg-cobol-for-programmers  |
| Abhishek Ranjan (Mainframe Blogger) | GitHub contributor | COBOL, JCL, DB2, mainframe modernization | https://www.linkedin.com/pulse/compromising-artificial-intelligence-security-part-1-2-ranjan  |
| Joe Gulla (TechChannel) | TechChannel articles and “z/OS and Friends” | COBOL and z/OS modernization | https://github.com/joeproit/COBOL  |
| Johnny B. (Ionică Bizău) | Codementor consultant, blogging/podcasting | COBOL, mentoring, modernization strategies | https://github.com/IonicaBizau  |
| Sheldon Linker | Independent consultant/blogger | COBOL and database modernization | https://github.com/sheldonLinkerInvista  |

## Emulators
| Rank | Language/Standard | Automatability % | Reasoning | Runtime Limitations | Free Emulator / Online Compiler URL | Average Job Openings per Year (US, 2025) |
|------|-------------------|------------------|-----------|---------------------|-------------------------------------|------------------------------------------|
| 1    | VBScript          | 90%              | Simple, lightweight scripting language; highly automatable by AI due to limited syntax and narrow scope | Windows-only runtime, deprecated in modern environments, limited cross-platform support | https://www.tutorialspoint.com/vbscript/try_vbscript.php | ~500–1,000 (mostly legacy maintenance) |
| 2    | Perl              | 85%              | Text-processing powerhouse; AI can easily generate regex and automation scripts, though legacy quirks exist | Inconsistent portability, performance overhead with large datasets, regex complexity can cause runtime errors | https://onecompiler.com/perl | ~2,000–3,000 (finance, bioinformatics, sysadmin niches) |
| 3    | Delphi            | 75%              | High-level, strongly typed language; AI can automate GUI and business logic, but ecosystem is smaller today | Windows-centric runtime, limited modern library support, weaker community maintenance | https://blog.cybelesoft.com/running-delphi-application-web-browser/ | ~1,000–2,000 (ERP, manufacturing, niche enterprise apps) |
| 4    | Ada               | 65%              | Verbose, safety-critical language; AI can generate boilerplate and enforce patterns, but complexity is higher | Strict compiler checks, runtime safety constraints, limited ecosystem outside defense/aerospace | https://onecompiler.com/ada | ~500–1,000 (defense, aerospace, safety-critical systems) |
| 5    | Fortran           | 55%              | Scientific/numerical language; AI can automate routines, but legacy dialects and performance tuning add difficulty | Multiple dialects, runtime differences across compilers, optimization required for HPC workloads | https://onecompiler.com/fortran | ~1,000–1,500 (HPC, scientific computing, aerospace research) |
| 6    | Cobol             | 45%              | Business data processing language; verbose and rigid, AI can automate record layouts, but legacy quirks reduce ease | Mainframe dependency, runtime tied to proprietary systems, batch processing constraints | https://onecompiler.com/cobol | ~2,000–3,000 (banking, insurance, government mainframes) |
| 7    | 6502 Assembly     | 20%              | Low-level assembly for an 8-bit processor; extremely granular, hardware-specific, and least automatable | Hardware-specific runtime, manual memory management, no abstraction layers, error-prone execution | https://www.masswerk.at/6502/assembler.html | <100 (retro hobbyist/emulator projects only) |

## COBOL
### JSON Equivalents
```
{
  "analogy": {
    "javascript": {
      "associated_format": "JSON",
      "description": "JavaScript naturally produces and consumes JSON for structured data exchange."
    },
    "cobol": {
      "associated_formats": [
        "fixed-width records",
        "copybooks",
        "batch files",
        "VSAM datasets"
      ],
      "definitions": [
        {
          "format": "fixed-width records",
          "definition": "Data stored in strict column positions and lengths, commonly used in COBOL for payroll and banking."
        },
        {
          "format": "copybooks",
          "definition": "Reusable COBOL code blocks that define record layouts and field structures for consistent data handling."
        },
        {
          "format": "batch files",
          "definition": "Collections of records processed sequentially in scheduled jobs, typical in mainframe COBOL systems."
        },
        {
          "format": "VSAM datasets",
          "definition": "IBM's Virtual Storage Access Method files, used by COBOL programs for indexed and sequential data storage."
        }
      ]
    }
  }
}
```

### Switch/Case
```
PROCEDURE DIVISION.
    DECLARE-VARIABLES SECTION.
        01 OPTION PIC X VALUE '1'.

    Main-Process.
        DISPLAY "Choose an option (1, 2, 3): ".
        ACCEPT OPTION.
        EVALUATE OPTION
            WHEN '1' GO TO Option-One
            WHEN '2' GO TO Option-Two
            WHEN '3' GO TO Option-Three
            WHEN OTHER GO TO Invalid-Option
        END-EVALUATE.

    Option-One.
        DISPLAY "Option 1 Selected".
        GO TO Main-Process.

    Option-Two.
        DISPLAY "Option 2 Selected".
        GO TO Main-Process.

    Option-Three.
        DISPLAY "Option 3 Selected".
        GO TO Main-Process.

    Invalid-Option.
        DISPLAY "Invalid Option".
        GO TO Main-Process.

    STOP RUN.
```

### Loops
#### GOTO Statement
```
IDENTIFICATION DIVISION.
PROGRAM-ID. SpacebarLoop.

DATA DIVISION.
WORKING-STORAGE SECTION.
01 KEY-CHAR PIC X.
01 CONTINUE-LOOP PIC X VALUE 'Y'.

PROCEDURE DIVISION.
    Main-Loop.
        DISPLAY "Press any key (press SPACE to stop): "
        ACCEPT KEY-CHAR
        IF KEY-CHAR = SPACE
            MOVE 'N' TO CONTINUE-LOOP
        ELSE
            MOVE 'Y' TO CONTINUE-LOOP
        END-IF
        IF CONTINUE-LOOP = 'Y'
            GO TO Main-Loop
        END-IF.
    STOP RUN.
```
#### PERFORM Statement
IDENTIFICATION DIVISION.
PROGRAM-ID. SpacebarLoop.

DATA DIVISION.
WORKING-STORAGE SECTION.
01 KEY-CHAR PIC X.
01 CONTINUE-LOOP PIC X VALUE 'Y'.

PROCEDURE DIVISION.
    PERFORM UNTIL CONTINUE-LOOP = 'N'
        DISPLAY "Press any key (press SPACE to stop): "
        ACCEPT KEY-CHAR
        IF KEY-CHAR = SPACE
            MOVE 'N' TO CONTINUE-LOOP
        ELSE
            MOVE 'Y' TO CONTINUE-LOOP
        END-IF
    END-PERFORM.
    STOP RUN.


## Fortran
### ISO Date
<pre>
program validate_iso_date
    implicit none
    character(len=19) :: isoDate
    integer :: year, month, day, hour, minute, second
    logical :: isValid

    isoDate = '2023-12-31T23:59:59'

    read(isoDate(1:4), '(I4)') year
    read(isoDate(6:7), '(I2)') month
    read(isoDate(9:10), '(I2)') day
    read(isoDate(12:13), '(I2)') hour
    read(isoDate(15:16), '(I2)') minute
    read(isoDate(18:19), '(I2)') second

    isValid = .false.
    if (year >= 1000 .and. year <= 9999) then
        if (month >= 1 .and. month <= 12) then
            if (day >= 1 .and. day <= 31) then
                if (hour >= 0 .and. hour <= 23) then
                    if (minute >= 0 .and. minute <= 59) then
                        if (second >= 0 .and. second <= 59) then
                            isValid = .true.
                        endif
                    endif
                endif
            endif
        endif
    endif

    if (isValid) then
        print *, 'Valid ISO 8601 date'
    else
        print *, 'Invalid ISO 8601 date'
    endif
end program validate_iso_date
</pre>

## Obscurity
* https://news.ycombinator.com/item?id=22782336
* https://www.reddit.com/r/programming/comments/64jymy/major_banks_and_parts_of_federal_govt_still_rely/