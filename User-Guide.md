Welcome! I’d like to introduce you to YTX, a stand-alone software designed to simplify your work, inspired by [GnuCash](https://gnucash.org). It functions as a lightweight ERP system to streamline your operations. I hope YTX will be a valuable tool in helping you manage your tasks more efficiently. Dive in and start exploring — Excited to help you get the most out of your experience! 

## Introduction

1. Most features are unavailable until the database is opened.
2. Files
    - New: **`Ctrl + Alt+ N`**
    - Open
        1. Drag and drop
        2. Double-click
        3. Open from recent files
        4. Shortcut: **`Ctrl + O`**
3. File Lock: A lock file with a .lock extension is created alongside your database file to prevent it from being opened by multiple instances simultaneously, ensuring data integrity.
4. Configuration Directory
    - Mac: `/home/.config/YTX/` (Show hidden folders: **`cmd + shift + .`**)
    - Win: `\usr\AppData\Local\YTX`

## Actions

1. Preferences
    - Default Unit: Set the default unit.
2. Node
    - Insert: **`Alt + N`**, Append: **`Alt + P`**
    - Rules(**R**)
        1. Define how balances are calculated in the transaction table. New nodes inherit rules from their parent nodes by default.
        2. When properly configured, the total of all nodes is typically positive.
        3. Two common rules:
            - **DICD**: _Debit Increase, Credit Decrease_. Used for assets and expenses, calculated as "left side minus right side".
            - **DDCI**: _Debit Decrease, Credit Increase_. Used for liabilities, income, and owner’s equity, calculated as "right side minus left side".
    - Type
        1. **B**: Branch nodes (grouping nodes; cannot record transactions).
        2. **L**: Leaf nodes (used to record transactions).
        3. **S**: Support nodes (easy viewing; no transactions; supports specific actions).
    - Unit(**U**)
        - Finance/Product/Task/Order node inherits its parent node’s unit by default.
        - Stakeholder node inherits default unit.
3. Transaction
    - Append: **`Ctrl + N`**
    - Reference date and related node.
    - Date
        1. By default, the time is displayed and stored in the database with second-level precision.
        2. Shortcut keys (for English input method):
            - T: Now
            - J: Yesterday
            - K: Tomorrow
            - H: End of last month
            - L: First of next month
            - W: Last week
            - B: Next week
            - E: Last year
            - N: next year
    - Ratio: Represents the conversion rate between the node’s unit and the base unit (e.g., 1 USD = 7.2 RMB).
    - Document(**D**)
        1. No restrictions on type and quantity.
        2. Local only, but files can be backed up via cloud services like Dropbox or Google Drive.
    - Status(**S**)
        1. Used for reconciliation (sort by date, then reconcile).
    - Related Node
        1. If no related node is specified, the row will not be saved when the table is closed.
    - Debit, Credit, Balance
        1. Display values in the node’s current unit, where the base unit value = ratio × node value.
4. Status bar
    - The middle section shows the node’s total value in the current unit.
    - The right section shows the result of operations between two nodes.