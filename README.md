# Hardcoded stock prices
stock_prices = {
    "AAPL": 180,
    "TSLA": 250,
    "GOOGL": 140,
    "MSFT": 420
}

total_investment = 0

print("=== Stock Portfolio Tracker ===")
print("Available Stocks:", ", ".join(stock_prices.keys()))

# Number of different stocks
n = int(input("Enter number of stocks you want to add: "))

portfolio = {}

for i in range(n):
    stock = input("\nEnter stock symbol: ").upper()

    if stock in stock_prices:
        quantity = int(input("Enter quantity: "))
        value = stock_prices[stock] * quantity

        portfolio[stock] = {
            "Quantity": quantity,
            "Value": value
        }

        total_investment += value
    else:
        print("Stock not available!")

# Display portfolio summary
print("\n=== Portfolio Summary ===")
for stock, details in portfolio.items():
    print(f"{stock}: Quantity = {details['Quantity']}, Value = ${details['Value']}")

print(f"\nTotal Investment Value = ${total_investment}")

# Save result to a text file
with open("portfolio.txt", "w") as file:
    file.write("=== Portfolio Summary ===\n")
    for stock, details in portfolio.items():
        file.write(f"{stock}: Quantity = {details['Quantity']}, Value = ${details['Value']}\n")
    file.write(f"\nTotal Investment Value = ${total_investment}")

print("\nPortfolio saved successfully in 'portfolio.txt'")
