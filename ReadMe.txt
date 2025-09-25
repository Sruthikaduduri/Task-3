<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Interactive Responsive Web Project</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    /* ----- Global Styles ----- */
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      text-align: center;
      background: #f4f4f9;
      color: #333;
    }
    header {
      background: #4CAF50;
      color: white;
      padding: 15px;
      font-size: 24px;
    }
    section {
      margin: 20px;
      padding: 20px;
      background: white;
      border-radius: 8px;
      box-shadow: 0px 2px 6px rgba(0,0,0,0.2);
    }

    /* ----- Responsive Design ----- */
    .grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 15px;
    }
    .grid div {
      background: #e0e0e0;
      padding: 20px;
      border-radius: 6px;
    }

    /* Tablet */
    @media (max-width: 768px) {
      .grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }
    /* Mobile */
    @media (max-width: 480px) {
      .grid {
        grid-template-columns: 1fr;
      }
      header {
        font-size: 18px;
      }
    }

    /* ----- Quiz Styles ----- */
    .quiz-container {
      text-align: left;
    }
    .quiz-question {
      font-weight: bold;
    }
    .quiz-options {
      margin: 10px 0;
    }
    button {
      padding: 10px 15px;
      background: #4CAF50;
      border: none;
      color: white;
      cursor: pointer;
      border-radius: 5px;
      margin-top: 10px;
    }
    button:hover {
      background: #45a049;
    }

    /* ----- API Section ----- */
    #joke {
      font-style: italic;
      margin: 15px 0;
    }
  </style>
</head>
<body>

  <header>🌐 Responsive Interactive Web Project</header>

  <!-- Responsive Grid -->
  <section>
    <h2>Responsive Grid</h2>
    <div class="grid">
      <div>📱 Mobile Friendly</div>
      <div>💻 Tablet Friendly</div>
      <div>🖥 Desktop Friendly</div>
    </div>
  </section>

  <!-- Interactive Quiz -->
  <section>
    <h2>Interactive Quiz</h2>
    <div class="quiz-container" id="quiz">
      <p class="quiz-question" id="question">Loading question...</p>
      <div class="quiz-options" id="options"></div>
      <button onclick="nextQuestion()">Next</button>
      <p id="score"></p>
    </div>
  </section>

  <!-- Fetch Data from API -->
  <section>
    <h2>Random Joke API</h2>
    <p id="joke">Click the button to get a joke!</p>
    <button onclick="getJoke()">Get Joke</button>
  </section>

  <script>
    /* ----- Quiz Logic ----- */
    const quizData = [
      {
        question: "Which language is used for styling web pages?",
        options: ["HTML", "CSS", "Python", "Java"],
        answer: "CSS"
      },
      {
        question: "Which language is used for web apps?",
        options: ["PHP", "Python", "JavaScript", "All"],
        answer: "All"
      },
      {
        question: "Which company developed JavaScript?",
        options: ["Netscape", "Google", "Microsoft", "Apple"],
        answer: "Netscape"
      }
    ];

    let currentQuestion = 0;
    let score = 0;

    function loadQuestion() {
      const q = quizData[currentQuestion];
      document.getElementById("question").textContent = q.question;
      const optionsDiv = document.getElementById("options");
      optionsDiv.innerHTML = "";
      q.options.forEach(opt => {
        const btn = document.createElement("button");
        btn.textContent = opt;
        btn.onclick = () => checkAnswer(opt);
        optionsDiv.appendChild(btn);
      });
    }

    function checkAnswer(answer) {
      if (answer === quizData[currentQuestion].answer) {
        score++;
      }
      document.getElementById("score").textContent = Score: ${score};
    }

    function nextQuestion() {
      currentQuestion++;
      if (currentQuestion < quizData.length) {
        loadQuestion();
      } else {
        document.getElementById("quiz").innerHTML =
          <h3>Quiz Completed!</h3><p>Your final score is ${score}/${quizData.length}</p>;
      }
    }

    // Load first question
    loadQuestion();

    /* ----- Fetch Data from API ----- */
    async function getJoke() {
      const response = await fetch("https://official-joke-api.appspot.com/random_joke");
      const data = await response.json();
      document.getElementById("joke").textContent = ${data.setup} - ${data.punchline};
    }
  </script>

</body>
</html>