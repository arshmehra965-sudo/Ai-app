<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Video Generator</title>
    <style>
        body {
            background-color: #0d1117;
            color: #ffffff;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            justify-content: center;
            align-content: center;
            padding: 20px;
        }
        .container {
            background: #161b22;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 8px 24px rgba(0,0,0,0.5);
            max-width: 500px;
            width: 100%;
            border: 1px solid #30363d;
        }
        h2 { color: #58a6ff; text-align: center; }
        textarea {
            width: 95%; height: 100px;
            background: #0d1117; color: white;
            border: 1px solid #30363d; border-radius: 8px;
            padding: 10px; font-size: 16px;
        }
        select, button {
            width: 100%; padding: 12px; margin-top: 15px;
            border-radius: 8px; font-size: 16px; border: none;
        }
        select { background: #21262d; color: white; border: 1px solid #30363d;}
        button {
            background: #238636; color: white;
            font-weight: bold; cursor: pointer; transition: 0.3s;
        }
        button:hover { background: #2ea44f; }
    </style>
</head>
<body>

<div class="container">
    <h2>🤖 AI Video & Audio Generator</h2>
    <p style="color: #8b949e; text-align: center;">अपनी स्क्रिप्ट लिखें और फ्री एआई वीडियो बनाएं</p>
    
    <label>यहाँ अपनी स्क्रिप्ट (Script) लिखें:</label>
    <textarea placeholder="ट्रेडिंग सीखें और प्रॉफिट कमाएं..."></textarea>

    <label>AI की आवाज़ चुनें:</label>
    <select>
        <option>नरेंद्र (Professional Hindi Male)</option>
        <option>काव्या (Smooth Hindi Female)</option>
    </select>

    <button onclick="alert('आपका वीडियो बैकएंड सेटअप होने के बाद जनरेट होना शुरू हो जाएगा!')">Generate AI Video 🚀</button>
</div>

</body>
</html>
