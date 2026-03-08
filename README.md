# Arthapoly – Interactive Financial Literacy Simulation Game

Arthapoly is an educational simulation game designed to teach financial literacy through interactive decision‑making and real‑time consequences. The project combines concepts from economics, mathematics, probability, and behavioral science to create a safe environment where users can experiment with financial decisions.

The goal of the project is to transform theoretical financial concepts into experiential learning through a gamified simulation platform.

---

# Project Overview

Arthapoly is built as a 2D interactive simulation where players manage their virtual finances and learn important real‑world financial skills. The game introduces users to various financial domains such as banking, investing, insurance, financial security, and gambling risk awareness.

Players make financial decisions within the game environment, and the system simulates realistic outcomes using mathematical models and probability‑based algorithms.

---

# Key Features

• Interactive financial simulation environment  
• Multi‑domain financial learning system  
• Real‑time stock market simulation  
• Decision‑based consequence modeling  
• Modular tutorial system with quizzes  
• Risk‑based financial event generation  
• Portfolio tracking and financial dashboard

---

# Learning Modules

The game consists of five core financial domains:

### Banking
- Account creation simulation  
- Debit card usage and transactions  
- Interest calculation (simple and compound)

### Insurance
- Risk assessment  
- Premium calculation  
- Claim simulation

### Stock Market
- Investment and portfolio management  
- Stock price simulation using stochastic models  
- Sector‑based market behavior

### Financial Security
- Scam detection scenarios  
- Fraud awareness  
- Safe digital transaction practices

### Awareness from risky investments
- Probability and expected value concepts  
- Risk behavior modeling  
- Financial consequences of risky investments

---

# Stock Market Simulation

The stock market system simulates realistic price behavior using mathematical models.

### Core Model
Geometric Brownian Motion (GBM)
S(t+1) = S(t) * exp((μ − 0.5σ²)Δt + σ√Δt Z)

Where:
- μ = drift (expected return)
- σ = volatility
- Z = random normal variable

### Additional Simulation Logic

• Company health score influencing growth trend  
• Sector correlation effects  
• Probability‑based market shocks  
• Dynamic volatility adjustment  
• User‑action impact on risk parameters

---

# Technical Architecture

### Frontend
- Unity 2D game engine
- C# for UI logic and gameplay interaction

### Backend
- Python for financial computation and simulation
- REST API communication between frontend and backend

### Data Handling
- JSON for data exchange
- Structured financial state management

---

# Core Algorithms Used

• Geometric Brownian Motion (stock simulation)  
• Probability‑based event modeling  
• Expected value calculations  
• Simple and compound interest formulas  
• Risk score parameter adjustment  
• Portfolio value computation

---

# System Workflow

1. User performs a financial action  
2. Input parameters are validated  
3. Risk and portfolio parameters are updated  
4. Mathematical models simulate financial outcomes  
5. Portfolio value and market prices update  
6. Results are displayed through dashboards and graphs

---

# Educational Objective

The project aims to:

• Improve financial literacy among students  
• Provide experiential learning through simulation  
• Demonstrate consequences of financial decisions  
• Introduce mathematical concepts used in finance  
• Encourage responsible financial behavior

---

# Target Audience

Age Group: **12 – 30 years**

The system supports different learning levels by adjusting the complexity of financial scenarios and mathematical models.

---

# Future Expansion

Possible additional modules include:

• Cryptocurrency simulation  
• Taxation systems  
• Real estate investment  
• Macroeconomic events  
• Credit score modeling

---

# Contributors

Project developed as part of Toycathon 2026

Team Members:
- Ayush Sadavarte
- Ved Panchwadkar
- Vedashree Dangat
- Varad Tanawade
- Aarya Bhave
