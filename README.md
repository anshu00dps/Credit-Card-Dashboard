# Credit Card Financial Dashboard

## Project Overview
This project provides a comprehensive financial dashboard for credit card transactions and customer analytics using Power BI. The dashboard visualizes key financial metrics, customer demographics, transaction patterns, and spending behaviors to support data-driven decision making for credit card business management.

## Data Description
The project is built on two primary datasets:

### Credit Card Transaction Data
- **File**: `credit_card.csv` and `cc_add.csv` (Week-53 data)
- **Key Fields**:
  - Client_Num: Unique customer identifier
  - Card_Category: Type of credit card (Blue, Silver, etc.)
  - Annual_Fees: Annual fees charged for the card
  - Credit_Limit: Maximum credit limit for the card
  - Total_Trans_Amt: Total transaction amount
  - Total_Trans_Ct: Total transaction count
  - Avg_Utilization_Ratio: Average utilization of available credit
  - Use_Chip: Transaction method (Chip, Swipe, Online)
  - Exp_Type: Expense category (Travel, Grocery, Bills, etc.)
  - Interest_Earned: Interest earned on transactions

### Customer Data
- **File**: `customer.csv` and `cust_add.csv` (Week-53 data)
- **Key Fields**:
  - Client_Num: Unique customer identifier
  - Customer_Age: Age of the customer
  - Gender: Gender of the customer
  - Education_Level: Educational qualification
  - Marital_Status: Marital status
  - Income: Annual income
  - state_cd: State code where customer resides
  - Car_Owner/House_Owner: Asset ownership status
  - Cust_Satisfaction_Score: Customer satisfaction rating

## Database Structure
The project uses a PostgreSQL database with two main tables:
- `cc_detail`: Stores credit card transaction data
- `cust_detail`: Stores customer demographic and profile data

The SQL script (`SQL Query - Financial Dashboard Data.sql`) provides the schema definitions and data import instructions.

## Dashboard Components
The project includes three dashboard reports:

1. **Customer Dashboard** (`Credit Card Financial Dashboard-Customer.pdf`)
   - Customer demographics and segmentation
   - Satisfaction analysis
   - Income distribution and asset ownership

2. **Transaction Dashboard** (`Credit Card Financial Dashboard-Transaction.pdf`)
   - Transaction patterns and trends
   - Spending categories analysis
   - Payment method distribution

3. **Weekly Dashboard Report** (`Credit Card Financial Weekly Dashboard Report.pdf`)
   - Weekly KPI tracking
   - Temporal trends and patterns
   - Performance metrics over time

## Usage
1. Import the CSV data into a PostgreSQL database using the provided SQL script
2. Open the Power BI dashboard files to visualize and analyze the data
3. Use the insights to inform credit card marketing strategies, customer retention efforts, and financial planning

## Technologies Used
- Power BI for data visualization and dashboard creation
- PostgreSQL for data storage and management
- SQL for data querying and analysis
