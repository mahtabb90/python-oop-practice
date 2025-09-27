# Project 7 – ISS & User Management System 

Detta projekt är byggt i **Python** och använder:
- **Flask** för att köra en enkel server
- **MySQL** för att hantera användare i en databas
- **JSON** för att lagra data i filer
- **Requests** + **API** för att hämta information om ISS (International Space Station)
- **Reverse Geocoder** för att visa var ISS befinner sig just nu

---

# Funktioner
Spara användare i en **JSON-fil**  
Hämta och spara ISS-data från ett **API**  
Se ISS plats på jorden via koordinater → platsnamn  
Koppla till **MySQL-databas** och lagra användare där  
Enkel server via Flask (`http://127.0.0.1:5000/ping`)

---

# Så här kör du projektet
1. Klona projektet:
   ```bash
   git clone https://github.com/mahtabb90/Python.git
   cd Python
   git checkout project7

2.  python -m venv venv
   source venv/Scripts/activate   # Windows

3. pip install -r requirements.txt

4. python main.py

5. python app.py


# Databas

Projektet använder en MySQL-databas:


CREATE DATABASE iot;
USE iot;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    password VARCHAR(50) NOT NULL
);

