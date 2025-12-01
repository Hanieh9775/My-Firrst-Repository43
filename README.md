<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Neon AI Dashboard</title>

<style>
body {
    margin: 0;
    background: #050505;
    font-family: "Poppins", sans-serif;
    color: #fff;
}

.header {
    text-align: center;
    padding: 40px 0;
    font-size: 2.5rem;
    color: #00eaff;
    text-shadow: 0 0 15px #00eaff;
}

.container {
    width: 90%;
    max-width: 1100px;
    margin: auto;
    display: grid;
    gap: 20px;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
}

.card {
    background: rgba(255,255,255,0.06);
    border-radius: 20px;
    padding: 25px;
    box-shadow: 0 0 25px rgba(0,255,255,0.1);
    backdrop-filter: blur(10px);
    transition: 0.3s;
    transform-style: preserve-3d;
    cursor: pointer;
}

.card:hover {
    transform: translateY(-10px) scale(1.04);
    box-shadow: 0 0 40px rgba(0,255,255,0.3);
}

.card h2 {
    color: #00eaff;
    margin-bottom: 10px;
    font-size: 1.4rem;
}

.card p {
    opacity: 0.8;
    font-size: 0.9rem;
}

.prompt-box {
    margin-top: 50px;
    background: rgba(255,255,255,0.07);
    border-radius: 20px;
    padding: 30px;
    backdrop-filter: blur(12px);
    box-shadow: 0 0 30px rgba(0,255,255,0.15);
}

.prompt-box h3 {
    color: #00eaff;
    margin-bottom: 15px;
}

textarea {
    width: 100%;
    height: 120px;
    background: #000;
    color: #00eaff;
    border: 2px solid #00eaff;
    border-radius: 12px;
    padding: 12px;
    resize: none;
    font-size: 15px;
    outline: none;
}

button {
    margin-top: 15px;
    padding: 12px 20px;
    background: #00eaff;
    color: #000;
    font-weight: bold;
    border: none;
    border-radius: 12px;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    background: #00b8cc;
}

.output {
    margin-top: 20px;
    padding: 15px;
    background: rgba(0,255,255,0.1);
    border-radius: 12px;
    min-height: 60px;
    color: #00eaff;
    font-size: 0.95rem;
}

</style>
</head>

<body>

<div class="header">NEON AI DASHBOARD</div>

<div class="container">
    <div class="card">
        <h2>AI Text Tools</h2>
        <p>Smart text utilities powered by AI-like effects.</p>
    </div>

    <div class="card">
        <h2>Vision Analyzer</h2>
        <p>Process images with futuristic visual systems.</p>
    </div>

    <div class="card">
        <h2>Audio Processor</h2>
        <p>Advanced sound enhancement and transformation.</p>
    </div>

    <div class="card">
        <h2>Data Insights</h2>
        <p>Interactive analytics and intelligent summaries.</p>
    </div>
</div>

<div class="container">
    <div class="prompt-box">
        <h3>AI Prompt Simulator</h3>
        <textarea id="prompt" placeholder="Write your prompt here..."></textarea>
        <button onclick="generate()">Run</button>
        <div class="output" id="output">Your AI response will appear here.</div>
    </div>
</div>

<script>
function generate() {
    const prompt = document.getElementById("prompt").value.trim();
    const output = document.getElementById("output");

    if (!prompt) {
        output.textContent = "Please enter a prompt first.";
        return;
    }

    // Fake AI response generator effect
    output.textContent = "Thinking...";
    setTimeout(() => {
        output.textContent = "AI Response: " + 
            prompt.split("").reverse().join("") + 
            " (simulated)";
    }, 800);
}
</script>

</body>
</html>
