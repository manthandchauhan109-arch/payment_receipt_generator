# Payment Receipt Generator

A simple **Payment Receipt Generator** web app built with Python and [Streamlit](https://streamlit.io/).

## Features

- Enter **Customer Name**, **Payment Amount**, and select a **Payment Method** (`Credit Card`, `Debit Card`, `PayPal`, or `Cash`).
- Validates that the customer name is provided before generating the receipt.
- Formats and displays a clean text receipt (`PaymentReceipt.generate_receipt()`) with two decimal places.

## Project Structure

```text
payment_receipt_generator/
├── main.py            # Streamlit PaymentReceipt app
├── requirements.txt   # Python dependencies
├── .gitignore         # Git ignore rules
└── README.md          # Project documentation
```

## Getting Started

### Prerequisites

- Python 3.8 or higher

### Installation & Running Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/manthandchauhan109-arch/payment_receipt_generator.git
   cd payment_receipt_generator
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the Streamlit app:
   ```bash
   streamlit run main.py
   ```

4. Open the local URL shown in your terminal (usually `http://localhost:8501`) in a browser.
