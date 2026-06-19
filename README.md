# Ezasekasi AI-Powered Spaza Shop Management System

## Overview

Ezasekasi is an AI-powered Spaza Shop Management System designed to modernize and empower township businesses through intelligent inventory management, sales tracking, customer credit management, and predictive analytics. The platform helps informal retailers make data-driven decisions while improving operational efficiency and profitability.

## Features

### Inventory Management

* Add, update, and remove products
* Real-time stock tracking
* Low stock notifications
* Supplier management

### Point of Sale (POS)

* Fast and efficient checkout process
* Sales transaction recording
* Receipt generation
* Daily sales monitoring

### Customer Credit Management

* Customer registration
* Credit purchase tracking
* Payment history management
* Outstanding balance monitoring

### AI-Powered Features

* Low Stock Alerts
* Trending Products Dashboard
* Dynamic Product Recommendations
* Demand Forecasting
* Theft Pattern Detection
* Creditworthiness Scoring

### Reporting & Analytics

* Sales reports
* Inventory reports
* Supplier reports
* Business performance dashboard

## Technology Stack

| Component            | Technology                       |
| -------------------- | -------------------------------- |
| Frontend             | HTML, CSS, JavaScript, Bootstrap |
| Backend              | Python Flask                     |
| Database             | MySQL / PostgreSQL               |
| IDE                  | VS Code                          |
| Machine Learning     | TensorFlow Lite                  |
| Real-Time Processing | Apache Spark Streaming           |

## System Architecture

The application follows a three-tier architecture:

1. Presentation Layer (User Interface)
2. Business Logic Layer (Flask Application)
3. Data Layer (MySQL/PostgreSQL Database)

Machine learning services are integrated to provide predictive analytics and intelligent recommendations.

## Installation

### Prerequisites

* Python 3.10+
* MySQL or PostgreSQL
* VS Code
* Git

### Clone Repository

```bash
git clone https://github.com/yourusername/EzasekasiSystem.git
cd EzasekasiSystem
```

### Create Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

Windows:

```bash
venv\Scripts\activate
```

Linux/Mac:

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Database

Update the database connection settings in:

```python
config.py
```

### Run Application

```bash
python app.py
```

The application will start at:

```text
http://localhost:5000
```

## Future Enhancements

* Mobile application integration
* QR code payments
* WhatsApp stock notifications
* Cloud deployment
* Advanced AI recommendation engine
* Real-time business intelligence dashboard

## Project Objectives

* Improve inventory control for township businesses
* Reduce stock shortages
* Increase sales through intelligent recommendations
* Support customer credit management
* Enable data-driven decision making
* Promote sustainable township economic growth

## Contributors

* Dimpho Percy
* Project Team Members

## License

This project is developed for educational and research purposes. Feel free to modify and extend it according to your requirements.
