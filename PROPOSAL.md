# Personal Finance Analyst Agent

## Team

| Name | Roll Number | GitHub |
|---|---|---|
| Muhammad Ali | 005 | [assam-dev](https://github.com/assam-dev/AI-F26-Project-005-033-053-021-106-205/) |
| Ruhaab | 021 | [assam-dev](https://github.com/assam-dev/AI-F26-Project-005-033-053-021-106-205/) |
| Muhammad Assam | 033 | [assam-dev](https://github.com/assam-dev/AI-F26-Project-005-033-053-021-106-205/) |
| Ifrah | 053 | [assam-dev](https://github.com/assam-dev/AI-F26-Project-005-033-053-021-106-205/) |
| Eman Shakeel | 106 | [assam-dev](https://github.com/assam-dev/AI-F26-Project-005-033-053-021-106-205/) |
| Izrar Shahzad | 205 | [assam-dev](https://github.com/assam-dev/AI-F26-Project-005-033-053-021-106-205/) |


## Idea

The Personal Finance Analyst Agent is a Python-based AI agent that analyzes financial transactions, automatically categorizes expenses, detects unusual spending patterns, and generates useful financial reports.

Who uses it and why:

This agent is designed for students, individuals, and anyone who wants to manage their personal finances more effectively. Many people struggle to track their daily expenses, understand where their money goes, and identify unnecessary spending.

Our agent will simplify this process by analyzing exported bank or digital wallet transaction files and providing categorized expenses, spending insights, unusual transaction warnings, and monthly financial summaries.


## Agent Design

**Input (what it reads):**

- A CSV file with columns: `date`, `description`, `amount`, `type` (income or expense)
- The user's menu choice (for example: report, category total, alerts)

We will use fictional sample data only.

**Decision (how it thinks):**

1. Read the CSV file with Pandas and remove rows with missing data.
2. Put each transaction into a category (Food, Transport, Shopping, Bills, Entertainment, Other) by checking keywords in the description. Example: "KFC" goes to Food, "Uber" goes to Transport.
3. Calculate total income, total expenses, and balance.
4. Find unusual spending: if an expense is more than **2 times the average** of its category, mark it as unusual.

**Output (what it does):**

- Shows spending per category
- Shows income, expenses, and balance
- Shows a list of unusual transactions
- Answers simple questions from the menu, such as "How much did I spend on Food?"
- Saves a monthly report as a CSV file

## Flowchart

-- ctrl + shift + v to preview flowchart --

![My Image](flowchart.png)

```mermaid
flowchart TD
    A(["Start"]) --> B["Load CSV file"]
    B --> C{"File valid?"}
    C -- "No" --> D["Show error message"]
    D --> B
    C -- "Yes" --> E["Categorize transactions"]
    E --> F["Calculate income, expenses, balance"]
    F --> G["Find unusual spending"]
    G --> H{"Menu: choose option"}
    H -- "1 Summary" --> I["Show summary"]
    H -- "2 Category total" --> J["Show total for chosen category"]
    H -- "3 Unusual spending" --> K["Show alerts"]
    H -- "4 Save monthly report" --> L["Save CSV report"]
    H -- "5 Exit" --> M(["End"])
    I --> H
    J --> H
    K --> H
    L --> H
```

## Tools and Libraries

| Need | What we will use |
|---|---|
| Language | Python |
| Read CSV and calculations | Pandas |
| Categorization | Keyword matching (simple if/else rules) |
| Unusual spending | Compare with 2x category average |
| User interface | Terminal menu |
| Reports | Pandas to CSV |

**How to run it:**

```bash
pip install -r requirements.txt
python main.py --file data/sample_transactions.csv
```

### Project Files

```text
personal-finance-agent/
├── main.py                       # menu and program start
├── categorizer.py                # puts transactions in categories
├── analyzer.py                   # totals and unusual spending
├── data/sample_transactions.csv  # fictional data
├── reports/                      # saved reports
├── requirements.txt
├── .gitignore
└── README.md
```

## Constraints Check

- [x] Runs from a Python script on a local computer.
- [x] Does not use n8n, Zapier, GitHub Actions, or a hosting service.
- [x] Setup instructions in README.md and a requirements.txt file.
- [x] No API keys are used or committed.
- [x] Can be demonstrated in about five minutes.


## Plan

| Milestone | Goal | Owner |
|---|---|---|
| 1 | Project structure, sample data, CSV loading | Roll No. 005 |
| 2 | Categorization and income/expense calculations | Roll No. 021 |
| 3 | Categorization and income/expense calculations | Roll No. 033 |
| 4 | Menu and monthly report | Roll No. 053 |
| 5 | README, final testing, and demo | Roll No. 106 |
| 6 | Unusual spending detection | Roll No. 205 |

All members help with testing and final fixes.

## Risks

| What could go wrong | What we will do |
|---|---|
| CSV has missing or wrong data | Check the file and skip bad rows with a warning |
| A transaction gets the wrong category | Keep unknown ones as "Other" and allow adding keywords |
| Too many false unusual-spending alerts | Keep the multiplier (2x) easy to change |
| Parts do not work together | Test each part alone first, then together |
| Not enough time | Finish the main features first, extras later |
| Private financial data | Use only fictional data in the public repository |
