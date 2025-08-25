# Physics-quiz
 Science/Physics Capacity Building Training Quizzes Ch2025
<!DOCTYPE html>
<html>
<head>
  <title>Science/Physics Capacity Building Training Quiz Ch2025</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 20px; background: #f9f9f9; }
    h2 { color: #333; }
    .question { margin-bottom: 20px; padding: 10px; background: #fff; border-radius: 8px; }
    .timer { font-size: 20px; color: red; font-weight: bold; margin-bottom: 20px; }
    .hidden { display: none; }
    button { padding: 10px 20px; margin-top: 20px; border: none; border-radius: 8px; background: #0077cc; color: white; font-size: 16px; }
  </style>
</head>
<body>

<h2>Science/Physics Capacity Building Training Quiz Ch2025</h2>
<p><b>Write your name and father's name:</b></p>
<input type="text" id="studentName" placeholder="Your name"> 
<input type="text" id="fatherName" placeholder="Father's name"> 
<button onclick="startQuiz()">Start Quiz</button>

<div id="quiz" class="hidden">
  <div class="timer" id="timer">Time left: </div>
  <form id="quizForm"></form>
  <button type="button" onclick="submitQuiz()">Submit Quiz</button>
</div>

<div id="result" class="hidden"></div>

<script>
const questions = [
  {
    q: "1. Which of the following best defines physics?",
    options: ["A. Study of living organisms", "B. Study of matter, energy & forces", "C. Study of chemical processes", "D. Study of Earth structure"],
    answer: 1
  },
  {
    q: "2. Which is an innovative method in classical mechanics?",
    options: ["A. Reading textbook", "B. Building Rube Goldberg machines", "C. Ball on inclined plane demo", "D. Long lecture on Newton's laws"],
    answer: 1
  },
  // 👉 Add the rest of your 60 questions in same format here
];

let timeLeft = 60 * 30; // 30 minutes (change as you want)
let timer;

function startQuiz() {
  if(!document.getElementById("studentName").value || !document.getElementById("fatherName").value){
    alert("Please enter your name and father's name!");
    return;
  }
  document.getElementById("quiz").classList.remove("hidden");
  document.querySelector("button").classList.add("hidden");
  displayQuestions();
  startTimer();
}

function displayQuestions() {
  let quizForm = document.getElementById("quizForm");
  questions.forEach((q, i) => {
    let div = document.createElement("div");
    div.className = "question";
    div.innerHTML = `<p>${q.q}</p>` +
      q.options.map((opt, j) =>
        `<label><input type="radio" name="q${i}" value="${j}"> ${opt}</label><br>`
      ).join("");
    quizForm.appendChild(div);
  });
}

function startTimer() {
  timer = setInterval(() => {
    timeLeft--;
    document.getElementById("timer").textContent = "Time left: " + Math.floor(timeLeft/60) + "m " + (timeLeft%60) + "s";
    if(timeLeft <= 0) {
      clearInterval(timer);
      submitQuiz();
    }
  }, 1000);
}

function submitQuiz() {
  clearInterval(timer);
  let score = 0;
  questions.forEach((q, i) => {
    let answer = document.querySelector(`input[name="q${i}"]:checked`);
    if(answer && parseInt(answer.value) === q.answer) {
      score++;
    }
  });
  document.getElementById("quiz").classList.add("hidden");
  document.getElementById("result").classList.remove("hidden");
  document.getElementById("result").innerHTML = `<h3>Result</h3>
    <p>Name: ${document.getElementById("studentName").value}</p>
    <p>Father's Name: ${document.getElementById("fatherName").value}</p>
    <p>Score: ${score} / ${questions.length}</p>`;
}
</script>
</body>
</html>
