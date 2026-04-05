# FF-APP-repository
Repository
Fellowship Academy Payroll Automation
This repository hosts the automated workflow for The Fellowship Music & Arts Academy. It uses Playwright to extract payroll data and Python to process instructor adjustments and tax withholdings.
🚀 How It Works
Extraction: A Playwright script logs into the payroll provider and exports a detailed CSV.
Processing: A Python script cleans the data, calculates FICA, and applies instructor-specific adjustments (makeup credits/cancellations).
Handoff: The processed data is sent to the custom Payroll App for paystub generation.
🛠 Setup & Installation
Prerequisites:
Node.js (LTS)
Python 3.11+
Playwright Browsers
Local Development
To run the extraction and processing locally:# Install Node dependencies
npm install
npx playwright install

# Install Python dependencies
pip install -r requirements.txt

# Run the full process
npx playwright test
python process_payroll.py

🤖 Automation Schedule
This project is automated via GitHub Actions.
• Frequency: Bi-monthly (1st and 15th of every month).
• Workflow File: .github/workflows/payroll_automation.yml
🔐 Security (Environment Variables)
The following secrets must be configured in GitHub Settings > Secrets:
• PAYROLL_USER: Login email for the provider.
• PAYROLL_PASS: Login password.
• DB_CONNECTION_STRING: Destination for processed data.
