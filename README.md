🚑 Kadexs Medevac – AI-Driven Inventory Management
Kadexs Medevac is a web-based ambulance inventory management system powered by Firebase and enhanced with AI analytics. It provides real-time tracking of medical supplies, intelligent stock predictions, and security monitoring to support emergency response teams.

🌐 Live Demo
🔗 https://kadex.netlify.app

📦 Features
🔐 Authentication & MFA
Firebase Authentication for user sign-in/sign-up
Role-based access control (Admin, Dispatcher, Paramedic)
Email-based OTP (multi-factor authentication) via EmailJS

📊 Dashboard & Inventory
Real-time item tracking using Firebase Firestore
AI-powered analytics (via GROQ API)
Visualized data using Chart.js:
Usage trends
Category distribution
Expiration timelines
Stock level gauges and progress bars

🤖 AI Analytics
Demand Forecasting – 30-day stock prediction
Usage Patterns – consumption and wastage analysis
Waste Report – expiration and efficiency tracking

⚙️ Admin Tools
Threshold configuration for critical/warning stock levels
Real-time activity log (login, stock updates, restocks)
Secure CRUD operations on all inventory items

🧠 Design & UX
Modern red gradient UI (stylesheet.css)
Fully responsive across desktop, tablet, and mobile
Built using HTML, CSS, and modular Firebase SDKs

🧩 Tech Stack
Component	Technology
Frontend	HTML5, CSS3, Vanilla JS
Charts	Chart.js v4
Backend	Firebase (Auth, Firestore, Analytics)
AI API	GROQ OpenAI-compatible endpoint
Email Service	EmailJS
Hosting	Netlify
🧰 Installation
# Clone the repository
git clone https://github.com/ImnotLearn16/Kadexs-Medevac-Ambulance-AI-Driven-Inventory-Management.git
cd Kadexs-Medevac-Ambulance-AI-Driven-Inventory-Management


Open index.html directly in your browser or use a local server (VSCode Live Server).

🔑 Configuration

Create a .env or edit inline values in index.html:

const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_BUCKET.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};


Replace:

Firebase keys from your console

EmailJS credentials (EMAILJS_PUBLIC_KEY, EMAILJS_SERVICE_ID, EMAILJS_TEMPLATE_ID)

GROQ_API_KEY with your valid token

🧪 Usage

Sign Up with your name, email, and role

Verify OTP sent via EmailJS

Access Dashboard to monitor medical stocks

Add/Edit/Restock items as needed

Generate AI reports for demand forecasting and usage analytics

🧠 Project Structure
Kadexs-Medevac/
│
├── index.html          # Main UI and Firebase logic
├── stylesheet.css      # UI styling and responsive design
├── /images             # (optional) App icons or assets
└── README.md           # Project documentation

👨‍💻 Developers

Kadexs Medevac Team

Josh Eomer Oliveros
Carlitos Miguel V. Araña
Wade Johnzie C. Villanueva
Miggy Lino Tancontian

🛡️ License
This project is licensed under the MIT License – feel free to use, modify, and improve.

⭐ Acknowledgments
Firebase
Chart.js
EmailJS
GROQ Cloud
Netlify
