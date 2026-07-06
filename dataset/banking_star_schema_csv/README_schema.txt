Banking Star Schema Sample CSVs

Dimensions:
- dim_date.csv: Date dimension. Primary key: date_key.
- dim_customer.csv: Customer dimension. Primary key: customer_key.
- dim_branch.csv: Branch dimension. Primary key: branch_key.
- dim_product.csv: Product dimension. Primary key: product_key.
- dim_account.csv: Account dimension. Primary key: account_key. Foreign keys: customer_key, branch_key, product_key.
- dim_channel.csv: Transaction channel dimension. Primary key: channel_key.
- dim_employee.csv: Employee dimension. Primary key: employee_key.

Facts:
- fact_transactions.csv: Transaction-level fact table. Foreign keys: date_key, account_key, customer_key, branch_key, product_key, channel_key.
- fact_daily_account_balance.csv: Periodic snapshot fact. Foreign keys: date_key, account_key, customer_key, branch_key, product_key.
- fact_loan_payments.csv: Loan repayment fact. Foreign keys: date_key, account_key, customer_key, branch_key, product_key.

Suggested Power BI / Warehouse joins:
- fact_transactions[date_key] -> dim_date[date_key]
- fact_transactions[customer_key] -> dim_customer[customer_key]
- fact_transactions[account_key] -> dim_account[account_key]
- fact_transactions[branch_key] -> dim_branch[branch_key]
- fact_transactions[product_key] -> dim_product[product_key]
- fact_transactions[channel_key] -> dim_channel[channel_key]
