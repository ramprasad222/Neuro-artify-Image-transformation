# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.


Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh
commands to use:
Before running the application, ensure the following software is installed on the system:

Python 3.10 (64-bit) – Required for TensorFlow compatibility

react.js (LTS version – v16 or v18) – Required to run the frontend

npm – Comes bundled with Node.js

Web Browser – Chrome / Edge / Firefox

Operating System – Windows 10 or Windows 11
Backend Execution (Flask Server)

Open a terminal in VS Code.

Navigate to the project root directory:




Create a virtual environment:

python -m venv venv


Activate the virtual environment:

venv\Scripts\activate


Install backend dependencies:

pip install -r requirements.txt
pip install tensorflow-cpu==2.13.0


Run the backend server:

python main.py


Backend will run at:

http://127.0.0.1:5000


 Note: A 404 error at / is normal because the backend exposes API endpoints only.

4 Frontend Execution (React Application)

Open a new terminal in VS Code.



cd frontend


Install frontend dependencies:

npm install


Start the frontend server:

npm run dev


Open the application in the browser:

http://localhost:5173

Instructions:

1.Start the backend server first

2.Then start the frontend server

3.Access the website through the frontend URL
