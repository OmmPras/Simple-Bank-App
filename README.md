<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simple Bank App</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary-color: #4a6bff;
            --secondary-color: #f8f9fa;
            --dark-color: #343a40;
            --success-color: #28a745;
            --danger-color: #dc3545;
            --light-color: #ffffff;
            --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f5f7fa;
            color: var(--dark-color);
            line-height: 1.6;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 0;
            margin-bottom: 30px;
        }

        .logo {
            font-size: 24px;
            font-weight: bold;
            color: var(--primary-color);
        }

        .user-info {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .user-avatar {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background-color: var(--primary-color);
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
        }

        .dashboard {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        @media (max-width: 768px) {
            .dashboard {
                grid-template-columns: 1fr;
            }
        }

        .card {
            background-color: var(--light-color);
            border-radius: 10px;
            padding: 20px;
            box-shadow: var(--shadow);
            margin-bottom: 20px;
        }

        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .card-title {
            font-size: 18px;
            font-weight: 600;
        }

        .balance {
            font-size: 32px;
            font-weight: 700;
            margin: 20px 0;
            color: var(--primary-color);
        }

        .balance-small {
            font-size: 14px;
            color: #6c757d;
        }

        .btn {
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s ease;
        }

        .btn-primary {
            background-color: var(--primary-color);
            color: white;
        }

        .btn-primary:hover {
            background-color: #3a56d4;
        }

        .btn-outline {
            background-color: transparent;
            border: 1px solid var(--primary-color);
            color: var(--primary-color);
        }

        .btn-outline:hover {
            background-color: var(--primary-color);
            color: white;
        }

        .transaction-list {
            list-style: none;
        }

        .transaction-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
            border-bottom: 1px solid #e9ecef;
        }

        .transaction-item:last-child {
            border-bottom: none;
        }

        .transaction-details {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .transaction-icon {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
        }

        .transaction-icon.income {
            background-color: var(--success-color);
        }

        .transaction-icon.expense {
            background-color: var(--danger-color);
        }

        .transaction-info h4 {
            font-size: 16px;
            margin-bottom: 5px;
        }

        .transaction-info p {
            font-size: 14px;
            color: #6c757d;
        }

        .transaction-amount {
            font-weight: 600;
        }

        .transaction-amount.income {
            color: var(--success-color);
        }

        .transaction-amount.expense {
            color: var(--danger-color);
        }

        .transfer-form {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .form-group {
            display: flex;
            flex-direction: column;
            gap: 5px;
        }

        .form-group label {
            font-weight: 600;
            font-size: 14px;
        }

        .form-control {
            padding: 10px 15px;
            border: 1px solid #ced4da;
            border-radius: 5px;
            font-size: 16px;
        }

        .form-control:focus {
            outline: none;
            border-color: var(--primary-color);
        }

        .quick-actions {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
            margin-top: 20px;
        }

        .action-btn {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 15px 10px;
            background-color: var(--secondary-color);
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .action-btn:hover {
            background-color: #e9ecef;
        }

        .action-btn i {
            font-size: 20px;
            margin-bottom: 5px;
            color: var(--primary-color);
        }

        .action-btn span {
            font-size: 12px;
            font-weight: 600;
        }

        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            padding: 15px 20px;
            background-color: var(--success-color);
            color: white;
            border-radius: 5px;
            box-shadow: var(--shadow);
            transform: translateX(200%);
            transition: transform 0.3s ease;
            z-index: 1000;
        }

        .notification.show {
            transform: translateX(0);
        }

        .hidden {
            display: none;
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <div class="logo">SimpleBank</div>
            <div class="user-info">
                <div class="user-avatar">JD</div>
                <span>John Doe</span>
            </div>
        </header>

        <div class="dashboard">
            <div class="left-column">
                <div class="card">
                    <div class="card-header">
                        <div class="card-title">Account Balance</div>
                        <div class="balance-small">Primary Account</div>
                    </div>
                    <div class="balance" id="accountBalance">$5,280.50</div>
                    <div class="quick-actions">
                        <div class="action-btn" onclick="showTransferForm()">
                            <i class="fas fa-exchange-alt"></i>
                            <span>Transfer</span>
                        </div>
                        <div class="action-btn">
                            <i class="fas fa-money-bill-wave"></i>
                            <span>Pay Bills</span>
                        </div>
                        <div class="action-btn">
                            <i class="fas fa-qrcode"></i>
                            <span>Scan QR</span>
                        </div>
                        <div class="action-btn">
                            <i class="fas fa-history"></i>
                            <span>History</span>
                        </div>
                    </div>
                </div>

                <div class="card hidden" id="transferCard">
                    <div class="card-header">
                        <div class="card-title">Transfer Money</div>
                        <button class="btn btn-outline" onclick="hideTransferForm()">Cancel</button>
                    </div>
                    <form class="transfer-form" id="transferForm">
                        <div class="form-group">
                            <label for="recipient">Recipient Account</label>
                            <input type="text" id="recipient" class="form-control" placeholder="Enter account number" required>
                        </div>
                        <div class="form-group">
                            <label for="amount">Amount</label>
                            <input type="number" id="amount" class="form-control" placeholder="0.00" min="0.01" step="0.01" required>
                        </div>
                        <div class="form-group">
                            <label for="note">Note (Optional)</label>
                            <input type="text" id="note" class="form-control" placeholder="Add a note">
                        </div>
                        <button type="submit" class="btn btn-primary">Transfer Now</button>
                    </form>
                </div>

                <div class="card">
                    <div class="card-header">
                        <div class="card-title">Recent Transactions</div>
                        <button class="btn btn-outline">View All</button>
                    </div>
                    <ul class="transaction-list" id="transactionList">
                        <!-- Transactions will be added here by JavaScript -->
                    </ul>
                </div>
            </div>

            <div class="right-column">
                <div class="card">
                    <div class="card-header">
                        <div class="card-title">Savings Account</div>
                        <div class="balance-small">3.2% APY</div>
                    </div>
                    <div class="balance">$12,450.75</div>
                    <button class="btn btn-outline" style="width: 100%; margin-top: 15px;">Manage Savings</button>
                </div>

                <div class="card">
                    <div class="card-header">
                        <div class="card-title">Credit Card</div>
                        <div class="balance-small">Due in 12 days</div>
                    </div>
                    <div class="balance" style="color: var(--danger-color);">$1,245.00</div>
                    <button class="btn btn-primary" style="width: 100%; margin-top: 15px;">Pay Now</button>
                </div>

                <div class="card">
                    <div class="card-header">
                        <div class="card-title">Budget Overview</div>
                        <button class="btn btn-outline">Details</button>
                    </div>
                    <div style="margin: 20px 0;">
                        <div style="display: flex; justify-content: space-between; margin-bottom: 5px;">
                            <span>Monthly Budget</span>
                            <span>$3,000.00</span>
                        </div>
                        <div style="height: 10px; background-color: #e9ecef; border-radius: 5px; overflow: hidden;">
                            <div style="width: 65%; height: 100%; background-color: var(--primary-color);"></div>
                        </div>
                        <div style="display: flex; justify-content: space-between; margin-top: 5px;">
                            <span>Spent: $1,950.00</span>
                            <span>Remaining: $1,050.00</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div class="notification" id="notification">Transfer successful!</div>

    <script>
        // Sample transaction data
        const transactions = [
            {
                id: 1,
                title: "Grocery Store",
                date: "Today, 10:45 AM",
                amount: -85.32,
                category: "Food"
            },
            {
                id: 2,
                title: "Salary Deposit",
                date: "May 1, 9:00 AM",
                amount: 3200.00,
                category: "Income"
            },
            {
                id: 3,
                title: "Electric Bill",
                date: "Apr 28, 2:30 PM",
                amount: -120.50,
                category: "Utilities"
            },
            {
                id: 4,
                title: "Coffee Shop",
                date: "Apr 26, 8:15 AM",
                amount: -4.75,
                category: "Food"
            },
            {
                id: 5,
                title: "Freelance Payment",
                date: "Apr 25, 11:20 AM",
                amount: 450.00,
                category: "Income"
            }
        ];

        // DOM elements
        const transactionList = document.getElementById('transactionList');
        const transferCard = document.getElementById('transferCard');
        const transferForm = document.getElementById('transferForm');
        const accountBalance = document.getElementById('accountBalance');
        const notification = document.getElementById('notification');

        // Display transactions
        function displayTransactions() {
            transactionList.innerHTML = '';
            transactions.forEach(transaction => {
                const isIncome = transaction.amount > 0;
                const transactionItem = document.createElement('li');
                transactionItem.className = 'transaction-item';
                transactionItem.innerHTML = `
                    <div class="transaction-details">
                        <div class="transaction-icon ${isIncome ? 'income' : 'expense'}">
                            <i class="fas ${isIncome ? 'fa-arrow-down' : 'fa-arrow-up'}"></i>
                        </div>
                        <div class="transaction-info">
                            <h4>${transaction.title}</h4>
                            <p>${transaction.date} • ${transaction.category}</p>
                        </div>
                    </div>
                    <div class="transaction-amount ${isIncome ? 'income' : 'expense'}">
                        ${isIncome ? '+' : ''}${transaction.amount.toFixed(2)}
                    </div>
                `;
                transactionList.appendChild(transactionItem);
            });
        }

        // Show transfer form
        function showTransferForm() {
            transferCard.classList.remove('hidden');
        }

        // Hide transfer form
        function hideTransferForm() {
            transferCard.classList.add('hidden');
            transferForm.reset();
        }

        // Show notification
        function showNotification(message) {
            notification.textContent = message;
            notification.classList.add('show');
            setTimeout(() => {
                notification.classList.remove('show');
            }, 3000);
        }

        // Handle form submission
        transferForm.addEventListener('submit', function(e) {
            e.preventDefault();
            
            const recipient = document.getElementById('recipient').value;
            const amount = parseFloat(document.getElementById('amount').value);
            const note = document.getElementById('note').value;
            
            // Validate amount
            if (amount <= 0) {
                showNotification('Amount must be greater than 0');
                return;
            }
            
            // In a real app, you would send this data to a server
            console.log(`Transferring $${amount.toFixed(2)} to account ${recipient} with note: ${note}`);
            
            // Update UI
            const currentBalance = parseFloat(accountBalance.textContent.replace(/[^0-9.-]+/g,""));
            const newBalance = currentBalance - amount;
            accountBalance.textContent = `$${newBalance.toFixed(2)}`;
            
            // Add to transaction history
            transactions.unshift({
                id: transactions.length + 1,
                title: `Transfer to ${recipient}`,
                date: 'Just now',
                amount: -amount,
                category: 'Transfer'
            });
            
            displayTransactions();
            hideTransferForm();
            showNotification('Transfer completed successfully!');
        });

        // Initialize the app
        displayTransactions();
    </script>
</body>
</html>
