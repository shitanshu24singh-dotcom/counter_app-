<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Counter App</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      background: #f4f4f9;
    }
    .counter-container {
      text-align: center;
      background: #fff;
      padding: 30px;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }
    h1 {
      font-size: 3rem;
      margin: 20px 0;
    }
    button {
      font-size: 1rem;
      padding: 10px 20px;
      margin: 5px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      transition: 0.3s;
    }
    button:hover {
      opacity: 0.8;
    }
    .increase { background: #4CAF50; color: white; }
    .decrease { background: #f44336; color: white; }
    .reset { background: #2196F3; color: white; }
  </style>
</head>
<body>
  <div class="counter-container">
    <h1 id="counter">0</h1>
    <button class="increase" onclick="increase()">Increase</button>
    <button class="decrease" onclick="decrease()">Decrease</button>
    <button class="reset" onclick="reset()">Reset</button>
    <script>
    let count = 0;
    const counter = document.getElementById("counter");

    function increase() {
      count++;
      counter.textContent = count;
    }

    function decrease() {
      count--;
      counter.textContent = count;
    }

    function reset() {
      count = 0;
      counter.textContent = count;
    </script>
  </div>
</body>
</html>
