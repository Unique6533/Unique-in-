<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MTN MoMo Web App</title>
<style>
    body {
        font-family: Arial, sans-serif;
        background: #f7f9fc;
        display: flex;
        justify-content: center;
        align-items: center;
        min-height: 100vh;
        margin: 0;
    }
    .container {
        background: #fff;
        padding: 30px;
        border-radius: 15px;
        box-shadow: 0px 4px 15px rgba(0,0,0,0.2);
        width: 350px;
        text-align: center;
    }
    h1 {
        color: #ffcd00;
        margin-bottom: 20px;
    }
    input[type="text"], input[type="email"], input[type="password"], input[type="number"] {
        width: 90%;
        padding: 12px;
        margin: 10px 0;
        border-radius: 8px;
        border: 1px solid #ccc;
    }
    button {
        background-color: #ffcd00;
        color: #333;
        border: none;
        padding: 12px 25px;
        border-radius: 8px;
        cursor: pointer;
        font-weight: bold;
        margin-top: 15px;
    }
    button:hover { background-color: #e6b800; }
    p { margin-top: 15px; font-size: 0.9em; }
    a { color: #0077cc; text-decoration: none; cursor: pointer; }
    .hidden { display: none; }
</style>
</head>
<body>

<div class="container">
    <h1>MTN MoMo Web App</h1>

    <!-- Registration Form -->
    <form id="registerForm">
        <input type="text" id="regName" placeholder="Full Name" required><br>
        <input type="email" id="regEmail" placeholder="Email Address" required><br>
        <input type="text" id="regPhone" placeholder="Phone Number" required><br>
        <input type="password" id="regPassword" placeholder="Password" required><br>
        <button type="submit">Create Account</button>
        <p>Already have an account? <a id="toLogin">Login</a></p>
    </form>

    <!-- Login Form -->
    <form id="loginForm" class="hidden">
        <input type="email" id="loginEmail" placeholder="Email Address" required><br>
        <input type="password" id="loginPassword" placeholder="Password" required><br>
        <button type="submit">Login</button>
        <p>Don't have an account? <a id="toRegister">Register</a></p>
    </form>

    <!-- Payment Form -->
    <form id="paymentForm" class="hidden">
        <input type="number" id="amount" placeholder="Amount to Pay (XAF)" required><br>
        <button type="submit">Pay with MoMo</button>
        <p><a id="logout">Logout</a></p>
    </form>

</div>

<script>
    let users = []; // To store registered users temporarily
    let currentUser = null;

    const registerForm = document.getElementById('registerForm');
    const loginForm = document.getElementById('loginForm');
    const paymentForm = document.getElementById('paymentForm');

    // Switch to login
    document.getElementById('toLogin').addEventListener('click', () => {
        registerForm.classList.add('hidden');
        loginForm.classList.remove('hidden');
    });

    // Switch to register
    document.getElementById('toRegister').addEventListener('click', () => {
        loginForm.classList.add('hidden');
        registerForm.classList.remove('hidden');
    });

    // Registration
    registerForm.addEventListener('submit', (e) => {
        e.preventDefault();
        const name = document.getElementById('regName').value;
        const email = document.getElementById('regEmail').value;
        const phone = document.getElementById('regPhone').value;
        const password = document.getElementById('regPassword').value;

        if(users.some(u => u.email === email)) {
            alert('Email already registered!');
            return;
        }

        users.push({name, email, phone, password});
        alert('Account created! Please login.');
        registerForm.reset();
        registerForm.classList.add('hidden');
        loginForm.classList.remove('hidden');
    });

    // Login
    loginForm.addEventListener('submit', (e) => {
        e.preventDefault();
        const email = document.getElementById('loginEmail').value;
        const password = document.getElementById('loginPassword').value;

        const user = users.find(u => u.email === email && u.password === password);
        if(user) {
            currentUser = user;
            alert(`Welcome ${user.name}!`);
            loginForm.classList.add('hidden');
            paymentForm.classList.remove('hidden');
        } else {
            alert('Invalid email or password');
        }
    });

    // Payment
    paymentForm.addEventListener('submit', (e) => {
        e.preventDefault();
        const amount = document.getElementById('amount').value;
        if(amount <= 0) {
            alert('Enter a valid amount');
            return;
        }
        alert(`Payment of XAF ${amount} by ${currentUser.name} successful via MoMo!`);
        paymentForm.reset();
    });

    // Logout
    document.getElementById('logout').addEventListener('click', () => {
        currentUser = null;
        paymentForm.classList.add('hidden');
        loginForm.classList.remove('hidden');
    });
</script>

</body>
</html>
