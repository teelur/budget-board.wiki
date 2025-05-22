Accounts and transactions can be manually created.

## Creating an Account

1. Navigate to the `Accounts Settings` page by clicking the gear in the top right of the accounts card on the dashboard.
2. Click the `Create Account` button at the top of the page to bring up the form.
3. Fill out the name for the account and the institution.
   - Many accounts can be part of a single institution. If the specified institution does not already exist, it will be created.

## Creating a Transaction

### Manually Create

1. Navigate to the Transactions page and click the plus icon in the top right corner.
2. Fill out the information for the new transaction.

> [!NOTE]
> Manually created transactions will automatically update the balance of manually created accounts.

### Import via .CSV

#### File Format

The CSV file must contain columns with at least one of the following fields:

- Date
- Description
- Category
- Amount

The file is _required_ to contain a column that defines the account name that the transaction belongs to.

#### Importing

The dialog can be opened by clicking the Import button on the Transactions page.

##### CSV Options

The CSV File field is used to load the CSV file containing transaction data.

The Delimiter field is used to specify the delimiter used in the CSV file.

##### Transactions

This table will display the transactions read from the file. You must specify the columns in the `Columns Fields` section for the data to be populated.

You can delete transactions by clicking the red X on the left of the row.

##### Columns Fields

This section is used to select the columns that will be used to populate the different transaction fields. Leaving a field empty will not import data for that field.

##### Columns Options

Invert Amount will invert the sign of the imported amounts.

Include Income/Expenses Column allows you to specify a column and value that is used to determine whether a transaction is an expense or income.

- Transactions designated as income import the amount as-is.
- Transactions designated as expenses invert the sign on the amount.

Filter duplicates will filter out any imported transactions that match all of the selected fields on existing transactions.

### Note about balances

Manually created transactions will automatically update the balance of the account. Updating or deleting the transactions will update all relevant balances.
