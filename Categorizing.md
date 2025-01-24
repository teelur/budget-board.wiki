## Categorizing Transactions

Transaction categories are used to group transactions into their respective budgets for a given month.

### Category structure

Transaction categories have the following structure:

- Category
  - Subcategory1
  - Subcategory2
  - Subcategory3
  - ...

A transaction can be assigned either a parent category or one of its subcategories. Transactions store information about both the subcategory and their respective parent category (if you assign a parent category to a transaction, the subcategory field remains empty).

This allows you to track spending under an existing budget (i.e., I have a monthly budget of $300 for Food & Dining, but I would like no more than $100 of that to be at Restaurants).

### Custom Categories

Custom categories can be created from the `Transactions Configuration` page. Navigate to this page by selecting the button with the gear icon in the top right corner of the `Transactions` page.

You can create a parent category by leaving the parent category input blank, or you can add your new category as a subcategory of an existing built-in category or created custom category.

> [!NOTE]
> You cannot add a subcategory to another subcategory.

## Categorizing Accounts

Account categories are used for generating different net worth metrics.

### Category structure

The structure for categories is identical to that of the transaction categories, and the same principle applies in that you can assign either a category or subcategory to an account.

Account categories are used to determine the different net worth metrics such as liquid funds, liabilities, investments, etc.
