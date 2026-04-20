<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GlobalCash Network - Registration</title>
    <style>
        body { margin: 0; padding: 0; font-family: 'Inter', sans-serif; background: #0a0a0a; color: white; }
        
        /* CSS Text Logo Style */
        .text-logo-circle {
            width: 75px; height: 75px; 
            background: linear-gradient(135deg, #0066ff, #00aaff); 
            border-radius: 20px; 
            margin: 0 auto; 
            display: flex; 
            align-items: center; 
            justify-content: center; 
            font-size: 38px; 
            font-weight: 800; 
            box-shadow: 0 10px 25px rgba(0, 102, 255, 0.4);
            color: white;
            text-shadow: 2px 2px 5px rgba(0,0,0,0.3);
        }

        .glass-card { 
            border-radius: 22px; 
            box-shadow: 0 15px 35px rgba(0,0,0,0.6); 
            box-sizing: border-box; 
        }

        #dashboard-section { display: none; padding: 25px; text-align: center; }

        input {
            width: 100%; 
            background: rgba(255,255,255,0.06); 
            border: 1px solid #333; 
            padding: 16px; 
            border-radius: 16px; 
            color: white; 
            outline: none; 
            transition: 0.3s;
            box-sizing: border-box;
            font-size: 14px;
        }

        input:focus { border-color: #0066ff; background: rgba(255,255,255,0.1); }

        .btn-signup {
            width: 100%; 
            background: linear-gradient(135deg, #0066ff, #00aaff); 
            color: white; 
            border: none; 
            padding: 18px; 
            border-radius: 16px; 
            font-weight: bold; 
            font-size: 16px; 
            box-shadow: 0 8px 20px rgba(0, 102, 255, 0.3); 
            cursor: pointer; 
            transition: 0.3s;
        }

        .btn-signup:hover { transform: translateY(-2px); box-shadow: 0 10px 25px rgba(0, 102, 255, 0.5); }
    </style>
</head>
<body>

<div id="auth-section" style="padding: 20px; min-height: 100vh; display: flex; flex-direction: column; justify-content: center;">
    <div style="text-align: center; margin-bottom: 35px;">
        <div class="text-logo-circle">G</div>
        <h2 style="margin-top: 20px; font-size: 1.6rem; letter-spacing: 1px; color: white; margin-bottom: 5px;">GlobalCash Network</h2>
        <p style="color: #888; font-size: 13px;">Create an account to start earning</p>
    </div>

    <div class="glass-card" style="padding: 30px; background: rgba(20, 21, 33, 0.98); border: 1px solid rgba(0, 102, 255, 0.15); max-width: 420px; margin: 0 auto; width: 100%;">
        
        <div style="margin-bottom: 20px;">
            <input type="text" id="full-name" placeholder="Full Name">
        </div>

        <div style="margin-bottom: 20px;">
            <input type="text" id="username" placeholder="Username">
        </div>

        <div style="margin-bottom: 20px;">
            <input type="text" id="email-phone" placeholder="Email or Phone Number">
        </div>

        <div style="margin-bottom: 20px; position: relative;">
            <input type="password" id="password" placeholder="Create Password" style="padding-right: 50px;">
            <span onclick="togglePassword('password', this)" style="position: absolute; right: 18px; top: 50%; transform: translateY(-50%); color: #666; cursor: pointer; font-size: 20px;">👁️</span>
        </div>

        <div style="margin-bottom: 25px; position: relative;">
            <input type="password" id="confirm-password" placeholder="Confirm Password" style="padding-right: 50px;">
            <span onclick="togglePassword('confirm-password', this)" style="position: absolute; right: 18px; top: 50%; transform: translateY(-50%); color: #666; cursor: pointer; font-size: 20px;">👁️</span>
        </div>

        <button class="btn-signup" onclick="saveUserToFirebase()">Sign Up Now</button>

        <p style="text-align: center; margin-top: 25px; font-size: 14px; color: #888;">
            Already a member? <a href="#" style="color: #00aaff; text-decoration: none; font-weight: bold;">Login</a>
        </p>
    </div>
</div>

<div id="dashboard-section">
    <h1 id="welcome-user" style="color: #00aaff;">Welcome!</h1>
    <div style="background: linear-gradient(135deg, #0066ff, #003366); padding: 40px; border-radius: 25px; display: inline-block; min-width: 280px; box-shadow: 0 15px 30px rgba(0,0,0,0.4);">
        <p style="margin: 0; opacity: 0.8;">Current Balance</p>
        <h2 style="font-size: 3rem; margin: 15px 0;">৳0.00</h2>
        <div style="background: rgba(255,255,255,0.1); padding: 6px 18px; border-radius: 50px; font-size: 12px; display: inline-block;">Status: Verified</div>
    </div>
</div>

<script src="https://www.gstatic.com/firebasejs/8.10.0/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/8.10.0/firebase-database.js"></script>

<script>
    const firebaseConfig = {
        apiKey: "AIzaSyAIpxLz67TbTPP0_CVDmrZjZaZV6UhS-XY",
        authDomain: "globalcash-network.firebaseapp.com",
        databaseURL: "https://globalcash-network-default-rtdb.firebaseio.com/",
        projectId: "globalcash-network",
        storageBucket: "globalcash-network.firebasestorage.app",
        messagingSenderId: "538037924005",
        appId: "1:538037924005:web:dee97523fcc10462451d4c"
    };

    firebase.initializeApp(firebaseConfig);
    const database = firebase.database();

    function togglePassword(fieldId, iconElement) {
        const passwordField = document.getElementById(fieldId);
        if (passwordField.type === "password") {
            passwordField.type = "text";
            iconElement.textContent = "🙈";
        } else {
            passwordField.type = "password";
            iconElement.textContent = "👁️";
        }
    }

    function saveUserToFirebase() {
        const name = document.getElementById('full-name').value.trim();
        const user = document.getElementById('username').value.trim();
        const contact = document.getElementById('email-phone').value.trim();
        const pass = document.getElementById('password').value;
        const confirmPass = document.getElementById('confirm-password').value;

        if(!name || !user || !contact || !pass) {
            alert("সবগুলো তথ্য পূরণ করুন!"); return;
        }
        if(pass !== confirmPass) {
            alert("পাসওয়ার্ড দুটি মিলছে না!"); return;
        }

        // ইউজারনেম দিয়ে ফায়ারবেসে ডাটা সেভ
        database.ref('users/' + user).set({
            fullName: name,
            username: user,
            contact: contact,
            password: pass,
            balance: 0,
            joinedDate: new Date().toLocaleDateString()
        }).then(() => {
            alert("Account Created Successfully!");
            document.getElementById('auth-section').style.display = 'none';
            document.getElementById('dashboard-section').style.display = 'block';
            document.getElementById('welcome-user').innerText = "Hi, " + name + "!";
        }).catch(err => alert("Error: " + err.message));
    }
</script>
</body>
</html>
