## Node, Sqlite3 And Enum

| Node            |  name   |   id    |  code   | description  |  note   |  rule   |  type   |  unit   |  party  | employee  | date_time |  color  |  document   |    first     |   second    | discount  | finished  | initial_total | final_total |
| --------------- | :-----: | :-----: | :-----: | :----------: | :-----: | :-----: | :-----: | :-----: | :-----: | :-------: | :-------: | :-----: | :---------: | :----------: | :---------: | :-------: | :-------: | :-----------: | :---------: |
| EnumSearch      |  kName  |   kID   |  kCode  | kDescription |  kNote  |  kRule  |  kType  |  kUnit  | kParty  | kEmployee | kDateTime | KColor  |  kDocument  |    kFirst    |   kSecond   | kDiscount | kFinished | kInitialTotal | kFinalTotal |
|                 |         |         |         |              |         |         |         |         |         |           |           |         |             |              |             |           |           |               |             |
| Qt              | QString |   int   | QString |   QString    | QString |  bool   |   int   |   int   |   int   |    int    |  QString  | QString | QStringList |    double    |   double    |  double   |   bool    |    double     |   double    |
| Sqlite3         |  TEXT   | INTEGER |  TEXT   |     TEXT     |  TEXT   | BOOLEAN | INTEGER | INTEGER | INTEGER |  INTEGER  |   DATE    |  TEXT   |    TEXT     |   NUMERIC    |   NUMERIC   |  NUMERIC  |  BOOLEAN  |    NUMERIC    |   NUMERIC   |
|                 |         |         |         |              |         |         |         |         |         |           |           |         |             |              |             |           |           |               |             |
| finance         |  name   |   id    |  code   | description  |  note   |  rule   |  type   |  unit   |    X    |     X     |     X     |    X    |      X      |      X       |      X      |     X     |     X     | initial_total | final_total |
| TreeEnum        |  kName  |   kID   |  kCode  | kDescription |  kNote  |  kRule  |  kType  |  kUnit  |    X    |     X     |     X     |    X    |      X      |      X       |      X      |     X     |     X     | kInitialTotal | kFinalTotal |
|                 |         |         |         |              |         |         |         |         |         |           |           |         |             |              |             |           |           |               |             |
| task            |  name   |   id    |  code   | description  |  note   |  rule   |  type   |  unit   |    X    |     X     | date_time |  color  |  document   |  unit_cost   |      X      |     X     | finished  | initial_total | final_total |
| TreeEnumTask    |  kName  |   kID   |  kCode  | kDescription |  kNote  |  kRule  |  kType  |  kUnit  |    X    |     X     | kDateTime | kColor  |  kDocument  |  kUnitCost   |      X      |     X     | kFinished | kInitialTotal | kFinalTotal |
|                 |         |         |         |              |         |         |         |         |         |           |           |         |             |              |             |           |           |               |             |
| product         |  name   |   id    |  code   | description  |  note   |  rule   |  type   |  unit   |    X    |     X     |     X     |  color  |      X      |  unit_price  | commission  |     X     |     X     | initial_total | final_total |
| EnumProduct     |  kName  |   kID   |  kCode  | kDescription |  kNote  |  kRule  |  kType  |  kUnit  |    X    |     X     |     X     | kColor  |      X      |  kUnitPrice  | kCommission |     X     |     X     | kInitialTotal | kFinalTotal |
|                 |         |         |         |              |         |         |         |         |         |           |           |         |             |              |             |           |           |               |             |
| stakeholder     |  name   |   id    |  code   | description  |  note   |  rule   |  type   |  unit   |    X    | employee  | deadline  |    X    |      X      | payment_term |  tax_rate   |     X     |     X     |       X       |      X      |
| EnumStakeholder |  kName  |   kID   |  kCode  | kDescription |  kNote  |  kRule  |  kType  |  kUnit  |    X    | kEmployee | kDeadline |    X    |      X      | kPaymentTerm |  kTaxRate   |     X     |     X     |       X       |      X      |
|                 |         |         |         |              |         |         |         |         |         |           |           |         |             |              |             |           |           |               |             |
| purchase        |  name   |   id    |  code   | description  |  note   |  rule   |  type   |  unit   |  party  | employee  | date_time |    X    |      X      |    first     |   second    | discount  | finished  |    amount     |   settled   |
| EnumOrder       |  kName  |   kID   |  kCode  | kDescription |  kNote  |  kRule  |  kType  |  kUnit  | kParty  | kEmployee | kDateTime |    X    |      X      |    kFirst    |   kSecond   | kDiscount | kFinished |    kAmount    |  kSettled   |
|                 |         |         |         |              |         |         |         |         |         |           |           |         |             |              |             |           |           |               |             |
| sales           |  name   |   id    |  code   | description  |  note   |  rule   |  type   |  unit   |  party  | employee  | date_time |    X    |      X      |    first     |   second    | discount  | finished  |    amount     |   settled   |
| EnumOrder       |  kName  |   kID   |  kCode  | kDescription |  kNote  |  kRule  |  kType  |  kUnit  | kParty  | kEmployee | kDateTime |    X    |      X      |    kFirst    |   kSecond   | kDiscount | kFinished |    kAmount    |  kSettled   |

## Trans, Sqlite3 And Enum

| Trans           |   id    | date_time |  code   | lhs_node | lhs_ratio | lhs_debit | lhs_credit | description  | unit_price |   support_id    | discount_price | settled  |  document   |  state  | rhs_credit | rhs_debit | rhs_ratio |    rhs_node    |
| --------------- | :-----: | :-------: | :-----: | :------: | :-------: | :-------: | :--------: | :----------: | :--------: | :-------------: | :------------: | :------: | :---------: | :-----: | :--------: | :-------: | :-------: | :------------: |
| EnumSearch      |   kID   | kDateTime |  KCode  | kLhsNode | kLhsRatio | kLhsDebit | kLhsCredit | kDescription | kUnitPrice |   kSupportID    | kDiscountPrice | kSettled |  kDocument  | kState  | kRhsCredit | kRhsDebit | kRhsRatio |    kRhsNode    |
|                 |         |           |         |          |           |           |            |              |            |                 |                |          |             |         |            |           |           |                |
| Qt              |   int   |  QString  | QString |   int    |  double   |  double   |   double   |   QString    |   double   |       int       |     double     |  double  | QStringList |  bool   |   double   |  double   |  double   |      int       |
| Sqlite3         | INTEGER |   TEXT    |  TEXT   | INTEGER  |  NUMERIC  |  NUMERIC  |  NUMERIC   |     TEXT     |  NUMERIC   |    INTERGER     |    NUMERIC     | NUMERIC  |    TEXT     | BOOLEAN |  NUMERIC   |  NUMERIC  |  NUMERIC  |    INTEGER     |
|                 |         |           |         |          |           |           |            |              |            |                 |                |          |             |         |            |           |           |                |
| finance         |   id    | date_time |  code   | lhs_node | lhs_ratio | lhs_debit | lhs_credit | description  |     X      |   support_id    |       X        |    X     |  document   |  state  | rhs_credit | rhs_debit | rhs_ratio |    rhs_node    |
| TableEnum       |   kID   | kDateTime |  kCode  |    X     | kLhsRatio |  kDebit   |  kCredit   | kDescription |     X      |   kSupportID    |       X        |    X     |  kDocument  | kState  |     X      |     X     |     X     |    kRhsNode    |
|                 |         |           |         |          |           |           |            |              |            |                 |                |          |             |         |            |           |           |                |
| task            |   id    | date_time |  code   | lhs_node |     X     | lhs_debit | lhs_credit | description  | unit_cost  |   support_id    |       X        |    X     |  document   |  state  | rhs_credit | rhs_debit |     X     |    rhs_node    |
| TableEnum       |   kID   | kDateTime |  kCode  |    X     |     X     |  kDebit   |  kCredit   | kDescription | kUnitCost  |   kSupportID    |       X        |    X     |  kDocument  | kState  |     X      |     X     |     X     |    kRhsNode    |
|                 |         |           |         |          |           |           |            |              |            |                 |                |          |             |         |            |           |           |                |
| product         |   id    | date_time |  code   | lhs_node |     X     | lhs_debit | lhs_credit | description  | unit_cost  |        X        |       X        |    X     |  document   |  state  | rhs_credit | rhs_debit |     X     |    rhs_node    |
| TableEnum       |   kID   | kDateTime |  kCode  |    X     |     X     |  kDebit   |  kCredit   | kDescription | kUnitCost  |        X        |       X        |    X     |  kDocument  | kState  |     X      |     X     |     X     |    kRhsNode    |
|                 |         |           |         |          |           |           |            |              |            |                 |                |          |             |         |            |           |           |                |
| stakeholder     |   id    | date_time |  code   | lhs_node |     X     |     X     |     X      | description  | unit_price | outside_product |       X        |    X     |  document   |  state  |     X      |     X     |     X     | inside_product |
| EnumStakeholder |   kID   | kDateTime |  kCode  |    X     |     X     |     X     |     X      | kDescription | kUnitPrice | kOutsideProduct |       X        |    X     |  kDocument  | kState  |     X      |     X     |     X     | kInsideProduct |
|                 |         |           |         |          |           |           |            |              |            |                 |                |          |             |         |            |           |           |                |
| purchase        |   id    |     X     |  code   | lhs_node |     X     |   first   |   second   | description  | unit_price | outside_product | discount_price | settled  |      X      |    X    |   amount   | discount  |     X     | inside_product |
| EnumOrder       |   kID   |     X     |  kCode  |    X     |     X     |  kFirst   |  kSecond   | kDescription | kUnitPrice | kOutsideProduct | kDiscountPrice | kSettled |      X      |    X    |  kAmount   | kDiscount |     X     | kInsideProduct |
|                 |         |           |         |          |           |           |            |              |            |                 |                |          |             |         |            |           |           |                |
| sales           |   id    |     X     |  code   | lhs_node |     X     |   first   |   second   | description  | unit_price | outside_product | discount_price | settled  |      X      |    X    |   amount   | discount  |     X     | inside_product |
| EnumOrder       |   kID   |     X     |  kCode  |    X     |     X     |  kFirst   |  kSecond   | kDescription | kUnitPrice | kOutsideProduct | kDiscountPrice | kSettled |      X      |    X    |  kAmount   | kDiscount |     X     | kInsideProduct |

## Build Requirements

This is a pure Qt project. Only a compatible version of Qt and a compiler are required.

- Qt: 6.5+
    1. Desktop
    2. Additional Libraries
        - Qt Charts
        - Qt Image Formats
        - Developer and Designer Tools
    3. Qt Creator 15.X.X
- CMake: 3.19+
- Compiler: GCC 12+ or LLVM/Clang 14+