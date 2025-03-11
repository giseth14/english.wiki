<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>English Practice App</title>
    <style>
        body {
            font-family: 'Arial', sans-serif;
            text-align: center;
            margin: 20px;
            background-color: #f4f4f4;
        }
        h1 {
            color: #333;
        }
        .container {
            background: white;
            width: 50%;
            margin: auto;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0px 0px 10px rgba(0, 0, 0, 0.1);
        }
        .question {
            font-size: 22px;
            margin-bottom: 15px;
        }
        .options button {
            display: block;
            margin: 10px auto;
            padding: 12px;
            font-size: 18px;
            width: 80%;
            border: none;
            border-radius: 5px;
            background: #007BFF;
            color: white;
            cursor: pointer;
            transition: 0.3s;
        }
        .options button:hover {
            background: #0056b3;
        }
        .feedback {
            margin-top: 15px;
            font-weight: bold;
            font-size: 18px;
        }
        .score {
            font-size: 18px;
            margin-top: 10px;
        }
        .next-btn {
            margin-top: 15px;
            padding: 12px;
            font-size: 18px;
            border: none;
            border-radius: 5px;
            background: #28a745;
            color: white;
            cursor: pointer;
            transition: 0.3s;
        }
        .next-btn:hover {
            background: #218838;
        }
    </style>
</head>
<body>
    <h1>English Practice</h1>
    <div class="container">
        <h2>Listening Exercise</h2>
        <audio controls>
            <source src="audio_example.mp3" type="audio/mpeg">
            Your browser does not support the audio element.
        </audio>
        
        <h2>Multiple Choice Questions</h2>
        <p class="question" id="questionText"></p>
        <div class="options" id="optionsContainer"></div>
        
        <p class="feedback" id="feedback"></p>
        <p class="score">Score: <span id="score">0</span></p>
        <button class="next-btn" onclick="nextQuestion()">Next Question</button>
    </div>
    
    <script>
        const questions = [
            {
                question: "Choose the correct verb: 'She ___ to school every day.'",
                options: ["go", "goes", "going"],
                correct: 1
            },
            {
                question: "Complete the sentence: 'I ___ a book now.'",
                options: ["read", "am reading", "reads"],
                correct: 1
            },
            {
                question: "Choose the correct word: 'They ___ very happy today.'",
                options: ["is", "are", "am"],
                correct: 1
            }
        ];
        
        let currentQuestion = 0;
        let score = 0;
        
        function loadQuestion() {
            const questionElement = document.getElementById("questionText");
            const optionsContainer = document.getElementById("optionsContainer");
            
            questionElement.textContent = questions[currentQuestion].question;
            optionsContainer.innerHTML = "";
            
            questions[currentQuestion].options.forEach((option, index) => {
                const button = document.createElement("button");
                button.textContent = option;
                button.onclick = () => checkAnswer(index);
                optionsContainer.appendChild(button);
            });
        }
        
        function checkAnswer(selectedIndex) {
            const feedback = document.getElementById("feedback");
            if (selectedIndex === questions[currentQuestion].correct) {
                feedback.textContent = "✅ Correct! Well done!";
                feedback.style.color = "green";
                score++;
            } else {
                feedback.textContent = "❌ Incorrect! Try again.";
                feedback.style.color = "red";
            }
            document.getElementById("score").textContent = score;
        }
        
        function nextQuestion() {
            if (currentQuestion < questions.length - 1) {
                currentQuestion++;
                loadQuestion();
                document.getElementById("feedback").textContent = "";
            } else {
                alert("Quiz Completed! Your final score is: " + score);
            }
        }
        
        loadQuestion();
    </script>
</body>
</html>