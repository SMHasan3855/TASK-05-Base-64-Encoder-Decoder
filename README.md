# 🔠 Base64 Encoder / Decoder

A simple GUI tool to encode and decode text using Base64 — built with Python for Cybersecurity Internship Task 5.

---

## 📸 Features

- ✅ Encode any text to Base64 format
- ✅ Decode Base64 back to original text
- ✅ Handles invalid input gracefully
- ✅ One-click copy output
- ✅ No extra libraries — uses built-in base64 module

---

## 🛠️ Requirements

- Python 3.x (no extra installs)

---

## ▶️ How to Run

bash
python base64_tool.py


---

## 🧠 How It Works

*Encoding:*

Text  →  bytes  →  Base64 string
"Hello"  →  b"Hello"  →  "SGVsbG8="


*Decoding:*

Base64 string  →  bytes  →  Text
"SGVsbG8="  →  b"Hello"  →  "Hello"


Base64 converts binary data into a string of 64 safe characters (A–Z, a–z, 0–9, +, /).  
It is widely used in emails, JWTs, and data transmission in cybersecurity.

---

## 📁 File Structure


base64-encoder-decoder/
│
├── base64_tool.py   # Main application
└── README.md


Cybersecurity Internship — Task 5  
Built with Python & Tkinter
