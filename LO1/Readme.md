# Homework 1: AI Use-Case Memo — Warehouse Inventory Assistant

## 1. Situation
I work as a warehouse keeper (*skladchik*) and manage over 200 different material items in an Excel spreadsheet. Every day, I open the Excel file to track warehouse operations:
- Adding newly arrived items to the Excel table.
- Subtracting issued items that leave the warehouse.
- Recording temporarily borrowed items (who took the item and where it went).

Doing this manually every day is slow and repetitive. It is easy to make typing mistakes, forget to update a row, or mix up item names, quantities, and locations when entering daily notes into the spreadsheet.

## 2. Split the Task (1.0 / 2.0 / 3.0)
- **Software 1.0 (Code / Excel Formulas / SQL):** Performs all math (`SUM`, adding/subtracting quantities), checks stock limits, updates the Excel table, and creates unique record IDs. Code guarantees 100% exact arithmetic at zero API cost.
- **Software 2.0 (Classical ML):** Not strictly needed for daily data entry. In the future, a simple ML model could run on historical Excel data to predict which items will run out of stock soon and forecast monthly demand.
- **Software 3.0 (GenAI / LLM):** Reads short, messy human notes about warehouse movements (e.g., *"Ali took 3 drills temporarily for Site B"*). The LLM extracts the key facts and converts them into a strict, structured format.

## 3. Inputs & Output
- **Inputs:** Short daily operator notes describing arrivals, departures, or temporary loans, plus the list of 200+ official item names from the Excel catalog.
- **Output:** A structured **JSON** object validated by a strict schema containing:
  - `action`: `add` | `remove` | `temporary_loan`
  - `item_name`: string (matched to the official catalog)
  - `quantity`: integer (must be a positive whole number)
  - `person_and_location`: string (who took it and where it went)

## 4. Control & Taboo
- **Human-in-the-Loop (Yellow / Red Zone):**
  - Turning a daily note into a draft row is **Yellow Zone**: the system shows a preview to me (the warehouse keeper), and I check the item name, quantity, and person before clicking **Approve**.
  - Changing the actual Excel inventory file is **Red Zone**: only deterministic code (Software 1.0) executes the update *after* I click Approve.
- **Strictly Forbidden (Taboo):**
  - The LLM is never allowed to do stock math or calculate final totals.
  - The LLM has zero direct write or delete access to the live Excel file.
  - The system must never confirm an issue or loan if the requested quantity is greater than the available stock.
