🏦 Banking Transaction Analysis
📌 Project Overview

This project is a simple banking system simulation built using Python and NumPy.
It analyzes customer balances, debit/credit transactions, monthly averages, applies interest on savings, and checks for minimum balance penalties.

📂 Dataset

customers = np.array(["Suyash", "Rajesh", "Dinesh", "Ravish", "Amrish"])
balances = np.array([2500, 800, 12000, 500, 4500])
transactions = np.array([
    [800, 400, 600, 1000, -500, 200],     
    [1000, -200, -300, 150, 100, 50],       
    [5000, -1000, 2000, 2000, 1500, 2500],   
    [-100, -200, -300, 600, 200, 300],    
    [1000, -500, 500, 1000, 1500, 1000]      
])


🚀 Features

Store customer balances and transactions.

Calculate total debit (money withdrawn).

Calculate total credit (money deposited).

Show average monthly balance.

💰 Interest Calculation → 4% annual interest (0.33% monthly).

❌ Minimum Balance Penalty → -100 if balance < 1000.

Add a remark column:

✅ Good Standing → if balance ≥ 2000

⚠️ Low Balance → if balance < 2000



📂 Technologies Used

Python 3 (core language)

NumPy (for fast numerical calculations)

📝 Sample Output

Customer   Debit    	  Credit   	  Balance    	Interest  		Penalty   		Final Balance  		Avg Monthly Balance 		 Remark
Suyash     -500       	   3000       	   2500      	 8.33       		 0	      		2508.33         		2916.67              	Good Standing
Rajesh     -500       	   1300      	   800        	 2.67      		-100       		702.67          		933.33               	Low Balance
Dinesh     -1000      	   13000      	   12000      	 40.00      		 0          		12040.00       			14000.00             	Good Standing
Ravish     -600       	   1100       	   500        	 1.67       		-100       		401.67          		583.33             	Low Balance
Amrish     -500       	   5000       	   4500       	 15.00      		 0          		4515.00         		5250.00             	Good Standing

⚡ How It Works...

Balances & Transactions → Stored in NumPy arrays.

Debit & Credit Calculation → Using NumPy filtering (<0 for debit, >0 for credit).

Average Monthly Balance → Balance + mean of transactions.

Interest Calculation → interest = balance * (0.04/12).

Minimum Balance Penalty → penalty = -100 if balance < 1000.

Final Balance → balance + interest + penalty.

Remark System → Simple condition check (if balance >= 2000).

Final Report → Clean table output with aligned columns.

📖 Learning Outcome

Handling financial data with NumPy arrays.

Applying conditional checks for remarks.

Performing interest calculations & penalties.

Building a structured bank statement simulation.