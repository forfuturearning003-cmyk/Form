<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Login Page</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap" rel="stylesheet">
  
  <!-- Firebase SDK -->
  <script type="module">
    // Import the functions you need from the SDKs you need
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-app.js";
    import { getAnalytics } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-analytics.js";
    import { getFirestore, collection, addDoc } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-firestore.js";

    // Your web app's Firebase configuration
    const firebaseConfig = {
      apiKey: "AIzaSyBq7YwikApdX6DfWPN5LNlHf_5mCDdipUE",
      authDomain: "form-ba60c.firebaseapp.com",
      projectId: "form-ba60c",
      storageBucket: "form-ba60c.firebasestorage.app",
      messagingSenderId: "833063671953",
      appId: "1:833063671953:web:01a67632424530f48ec730",
      measurementId: "G-5C5TRGT6E1"
    };

    // Initialize Firebase
    const app = initializeApp(firebaseConfig);
    const analytics = getAnalytics(app);
    const db = getFirestore(app);
    
    // Make the Firestore instance available globally
    window.db = db;
    window.addDoc = addDoc;
    window.collection = collection;
  </script>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Inter', sans-serif;
    }

    body {
      background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .container {
      display: flex;
      max-width: 1000px;
      width: 100%;
      background: white;
      border-radius: 20px;
      overflow: hidden;
      box-shadow: 0 15px 30px rgba(0, 0, 0, 0.2);
    }

    .left {
      flex: 1;
      padding: 50px;
      display: flex;
      flex-direction: column;
      justify-content: center;
    }

    .right {
      flex: 1;
      background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .right img {
      max-width: 100%;
      height: auto;
      border-radius: 10px;
    }

    h3 {
      color: #2575fc;
      font-size: 18px;
      margin-bottom: 10px;
    }

    h1 {
      font-size: 32px;
      font-weight: 800;
      margin-bottom: 10px;
      color: #1a1a1a;
    }

    p {
      color: #666;
      margin-bottom: 30px;
    }

    form {
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    input {
      padding: 15px;
      border: 2px solid #e1e1e1;
      border-radius: 10px;
      font-size: 16px;
      transition: all 0.3s;
    }

    input:focus {
      border-color: #2575fc;
      outline: none;
      box-shadow: 0 0 0 3px rgba(37, 117, 252, 0.2);
    }

    .checkbox-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 14px;
    }

    .checkbox-row label {
      display: flex;
      align-items: center;
      gap: 8px;
      color: #666;
    }

    .checkbox-row a {
      color: #2575fc;
      text-decoration: none;
    }

    .checkbox-row a:hover {
      text-decoration: underline;
    }

    button {
      background: linear-gradient(to right, #2575fc, #6a11cb);
      color: white;
      border: none;
      padding: 15px;
      border-radius: 10px;
      font-size: 16px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.3s;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
    }

    button:hover {
      transform: translateY(-2px);
      box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
    }

    button:disabled {
      background: #cccccc;
      cursor: not-allowed;
      transform: none;
      box-shadow: none;
    }

    .signup {
      text-align: center;
      margin-top: 30px;
      color: #666;
    }

    .signup a {
      color: #2575fc;
      text-decoration: none;
      font-weight: 600;
    }

    .signup a:hover {
      text-decoration: underline;
    }

    .alert {
      position: fixed;
      top: 20px;
      right: 20px;
      padding: 15px 25px;
      border-radius: 10px;
      font-weight: 600;
      box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
      z-index: 1000;
      display: none;
    }

    .alert-success {
      background-color: #d4edda;
      color: #155724;
      border: 1px solid #c3e6cb;
    }

    .alert-error {
      background-color: #f8d7da;
      color: #721c24;
      border: 1px solid #f5c6cb;
    }

    .loading {
      display: inline-block;
      width: 20px;
      height: 20px;
      border: 3px solid #ffffff;
      border-radius: 50%;
      border-top-color: transparent;
      animation: spin 1s ease-in-out infinite;
    }

    @keyframes spin {
      to { transform: rotate(360deg); }
    }

    @media (max-width: 768px) {
      .container {
        flex-direction: column;
      }
      
      .right {
        order: -1;
        padding: 40px 20px;
      }
      
      .left {
        padding: 40px 30px;
      }
    }
  </style>
</head>
<body>

  <div class="alert" id="alert"></div>

  <div class="container">
    <div class="left">
      <h3>Amarjeet Kumar</h3>
      <h1>Welcome Back</h1>
      <p>Hey, welcome back to your special place</p>
      <form id="loginForm">
        <input type="email" id="email" placeholder="example@gmail.com" required>
        <input type="password" id="password" placeholder="••••••••••••" required>
        <div class="checkbox-row">
          <label><input type="checkbox" id="remember"> Remember me</label>
          <a href="#">Forgot Password?</a>
        </div>
        <button type="submit" id="submitBtn">
          <span id="btnText">Sign In</span>
          <span id="btnLoading" class="loading" style="display: none;"></span>
        </button>
      </form>
      <div class="signup">
        Don't have an account? <a href="#">Sign Up</a>
      </div>
    </div>
  </div>

  <script>
    document.addEventListener('DOMContentLoaded', function() {
      const loginForm = document.getElementById('loginForm');
      const alertDiv = document.getElementById('alert');
      const submitBtn = document.getElementById('submitBtn');
      const btnText = document.getElementById('btnText');
      const btnLoading = document.getElementById('btnLoading');
      
      // Form submission handler
      loginForm.addEventListener('submit', async function(e) {
        e.preventDefault();
        
        // Disable submit button to prevent multiple submissions
        submitBtn.disabled = true;
        btnText.textContent = 'Signing In...';
        btnLoading.style.display = 'inline-block';
        
        try {
          // Get form values
          const email = document.getElementById('email').value;
          const password = document.getElementById('password').value;
          const remember = document.getElementById('remember').checked;
          
          // Create data object
          const loginData = {
            email,
            password: '••••••••', // In a real app, you would hash this
            remember,
            timestamp: new Date().toISOString(),
            ip: await getClientIP()
          };
          
          // Save to Firestore
          await saveToFirestore(loginData);
          
        } catch (error) {
          console.error('Error during login:', error);
          showAlert('Error signing in. Please try again.', 'error');
        } finally {
          // Re-enable submit button
          submitBtn.disabled = false;
          btnText.textContent = 'Sign In';
          btnLoading.style.display = 'none';
        }
      });
      
      // Function to get client IP (simplified)
      async function getClientIP() {
        try {
          const response = await fetch('https://api.ipify.org?format=json');
          const data = await response.json();
          return data.ip;
        } catch (error) {
          return 'Unknown';
        }
      }
      
      // Function to save data to Firestore
      async function saveToFirestore(data) {
        try {
          // Add a new document with a generated id to the "logins" collection
          const docRef = await addDoc(collection(db, "logins"), data);
          console.log("Login data saved with ID: ", docRef.id);
          
          // Show success message
          showAlert('Login successful! Data saved to database.', 'success');
          
          // Reset form
          loginForm.reset();
          
        } catch (error) {
          console.error("Error saving login data: ", error);
          throw error;
        }
      }
      
      // Function to show alert messages
      function showAlert(message, type) {
        alertDiv.textContent = message;
        alertDiv.className = 'alert';
        
        if (type === 'success') {
          alertDiv.classList.add('alert-success');
        } else if (type === 'error') {
          alertDiv.classList.add('alert-error');
        }
        
        alertDiv.style.display = 'block';
        
        // Hide alert after 5 seconds
        setTimeout(() => {
          alertDiv.style.display = 'none';
        }, 5000);
      }
    });
  </script>

</body>
</html>
