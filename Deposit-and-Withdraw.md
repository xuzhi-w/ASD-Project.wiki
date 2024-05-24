### Deposit and Withdraw

• When a deposit or withdrawal is done to a company account, the system sends the company an Email about the transaction.

• When a deposit or withdrawal is done to a personal account, and the amount was larger than $500 or the resulting amount is negative, the bank sends the person an Email about the transaction.

• Observer pattern: In our system, we used the Observer pattern to handle notifications for account transactions. Whenever a deposit or withdrawal is made on an account, the system automatically sends an email to notify the relevant parties. The account acts as the subject in this pattern. When its state changes due to a transaction, it promptly notifies all registered observers by sending an email about the transaction details.

Deposit
![MicrosoftTeams-image](https://github.com/xuzhi-w/ASD-Project/assets/152223076/87ff7cce-cef2-427b-b035-3136c8b815a3)

Withdraw

![MicrosoftTeams-image (1)](https://github.com/xuzhi-w/ASD-Project/assets/152223076/7e396c18-df5c-4166-9cc6-a311d9426a92)
