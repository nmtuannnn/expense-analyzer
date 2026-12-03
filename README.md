# expense-analyzer

A command-line tool in C that reads bank transactions from a CSV file, puts each one into a spending category using keyword rules, and prints the total for each category.

I built this project to practise file input, strings and structs in C on a real problem: seeing where my money goes each month.

## Features

- Reads transactions from `sample.csv` (date, description, amount)
- Loads keyword and category rules from `rules.txt`
- Stores money as whole cents (`long`), not `double`, so totals do not have rounding errors
- Checks every amount and skips bad lines (letters, two dots, or more than 2 decimal places)
- Prints all transactions with a total, then the total for each category

## Build and run

```bash
gcc -Wall -Wextra -o expense-analyzer main.c
./expense-analyzer
```

`rules.txt` and `sample.csv` must be in the folder you run the program from.

## Input formats

**sample.csv**: the first line is a header, so the program skips it.

```
date,description,amount
2026-11-01,GRAB RIDE,12.50
2026-11-03,KOPI TIAM,4
```

**rules.txt**: one `keyword,category` pair on each line. Lines that start with `#` are comments. A transaction gets the category of the first keyword found in its description. If no keyword matches, the category is `Other`.

```
# keyword,category
GRAB,Transport
NTUC,Groceries
KOPI,Food
```

## Example output

```
Loaded 4 rules
Date         Description          Category              Amount
----------   -------------------- ----------------- ----------
2026-11-01   GRAB RIDE            Transport              12.50
2026-11-02   NTUC FAIRPRICE       Groceries              34.20
2026-11-03   KOPI TIAM            Food                    4.00
2026-11-04   MRT TOP-UP           Transport              20.00
2026-11-05   BOOKSHOP             Other                  15.90
                                                    ----------
TOTAL                                                    86.60
Saved 5 transactions

Category                Amount
-----------------   ----------
Transport                32.50
Groceries                34.20
Food                      4.00
Other                    15.90
```

## How it works

1) `load_rules()` reads `rules.txt` into an array of `Rule` structs.
2) `strtok()` splits each CSV line into date, description and amount.
3) `parse_amount()` turns text such as `12.5` into `1250` cents. It returns `-1` if the text is not a valid amount.
4) `categorize()` uses `strstr()` to find the first keyword that appears in the description.
5) The program adds up the total for each category and prints both tables.

## Limitations and next steps

- Keyword matching is case-sensitive, so `grab` does not match `GRAB`.
- Negative amounts (refunds) and descriptions that contain commas are not supported yet.
- The file names are fixed in the code. My next step is to read them from command-line arguments.
- The error messages do not say which line failed. I plan to print the line number.
