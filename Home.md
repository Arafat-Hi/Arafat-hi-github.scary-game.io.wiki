Welcome to the Arafat-hi-github.scary-game.io wiki!<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Scary Game</title>
    <style>
        body {
            background-color: black;
            color: white;
            font-family: Arial, sans-serif;
            text-align: center;
            margin-top: 100px;
        }

        button {
            padding: 10px 20px;
            font-size: 18px;
            margin: 10px;
            border: 2px solid white;
            background-color: transparent;
            color: white;
            cursor: pointer;
        }

        button.hidden {
            display: none;
        }
    </style>
</head>
<body>
    <h1>Scary Game</h1>
    <button id="startBtn">Start</button>
    <button id="scareBtn" class="hidden">Scare!</button>
    <button id="resetBtn" class="hidden">Reset</button>

    <script>
        document.getElementById('startBtn').addEventListener('click', function() {
            document.getElementById('startBtn').classList.add('hidden');
            document.getElementById('scareBtn').classList.remove('hidden');
        });

        document.getElementById('scareBtn').addEventListener('click', function() {
            alert('Boo! You got scared!');
            document.getElementById('scareBtn').classList.add('hidden');
            document.getElementById('resetBtn').classList.remove('hidden');
        });

        document.getElementById('resetBtn').addEventListener('click', function() {
            document.getElementById('resetBtn').classList.add('hidden');
            document.getElementById('startBtn').classList.remove('hidden');
        });
    </script>
</body>
</html>
