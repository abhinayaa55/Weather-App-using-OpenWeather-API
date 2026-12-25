# Week 4 – Complete Python Projects

This repository contains all **five Week 4 mini projects** from the practice PDF and the **Employee Data Analysis capstone** from the course PDF.

## Project structure

```text
week4_complete_python_projects/
├── mini_projects/
│   ├── contact_book/
│   │   └── main.py
│   ├── calculator/
│   │   └── main.py
│   ├── email_automation/
│   │   ├── main.py
│   │   ├── recipients.csv
│   │   └── .env.example
│   ├── weather_app/
│   │   └── main.py
│   └── crypto_tracker/
│       └── main.py
├── capstone_employee_analysis/
│   ├── data/employees.csv
│   ├── src/main.py
│   └── outputs/
├── requirements.txt
├── .gitignore
└── README.md
```

## Setup

Open this folder in VS Code. In its terminal, install dependencies:

```powershell
python -m pip install -r requirements.txt
```

## Run each project

Run one command at a time from the main `week4_complete_python_projects` folder:

| Project | Command |
|---|---|
| 1. Contact Book | `python .\mini_projects\contact_book\main.py` |
| 2. Calculator | `python .\mini_projects\calculator\main.py` |
| 3. Email Automation | `python .\mini_projects\email_automation\main.py` |
| 4. Weather App | `python .\mini_projects\weather_app\main.py` |
| 5. Crypto Price Tracker | `python .\mini_projects\crypto_tracker\main.py` |
| Capstone: Employee Analysis | `python .\capstone_employee_analysis\src\main.py` |

## Notes for API and email projects

### Email automation
The default mode is a **dry run**: it previews personalized emails and does not send anything. To send real email, configure `EMAIL_ADDRESS`, `EMAIL_PASSWORD`, `SMTP_HOST`, and `SMTP_PORT` as environment variables, then set `DRY_RUN=false`. Use an email-provider app password where required. Never commit passwords or app passwords to GitHub.

### Weather app
Requires an OpenWeatherMap API key. Get one from https://openweathermap.org/api and set it in PowerShell for the current terminal session:

```powershell
$env:OPENWEATHER_API_KEY="YOUR_API_KEY"
python .\mini_projects\weather_app\main.py
```

### Cryptocurrency tracker
Uses the public CoinGecko API to retrieve current Bitcoin, Ethereum and Solana prices in USD and INR. Internet access and API availability are required; rate limits may apply.

## Capstone features
The Employee Data Analysis project uses Pandas and OOP to load CSV data, calculate average salary, count employees by department, filter by salary threshold and export the filtered records to a new CSV.

## Week 4 coverage
- Contact Book using a dictionary
- Calculator using functions
- Email automation using `smtplib`
- Weather app using OpenWeather API
- Live cryptocurrency price fetching
- Employee Data Analysis capstone using Pandas and CSV handling

The sample employee dataset is included so the capstone can run immediately.
