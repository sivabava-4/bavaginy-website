<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Human Mood Tracker</title>
  <style>
    {
      box-sizing: border-box;
    }
    html {
      scroll-behavior: smooth;
    }
    body {
      margin: 0;
     font-family: "Segoe UI", Arial, sans-serif;
    color: #075e78;
    background-color: #edf7f8;
    }

    h1,
    h2,
    h3 {
      color: #075e78;
      line-height: 1.2;
    }

    p {
      color: #607782;
    line-height: 1.7;
    }
    a {
      color: inherit;
      text-decoration: none;
    }
    button {
      border: none;
      border-radius: 10px;
      padding: 13px 18px;
      font-family: "Segoe UI", Arial, sans-serif;
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
      transition: background-color 0.2s, transform 0.2s;
    }
    header {
      position: sticky;
      top: 0;
      z-index: 20;
      background-color: rgba(255, 255, 255, 0.96);
      border-bottom: 1px solid #d9e8ea;
      box-shadow: 0 4px 18px rgba(9, 99, 126, 0.06);
    }
    .header-inner {
      max-width: 1180px;
      min-height: 76px;
      margin: 0 auto;
      padding: 12px 24px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 800;
    }
    .brand-icon {
      width: 46px;
      height: 46px;
      display: flex;
      align-items: center;
      justify-content: center;
      background-color: #ffffff;
      border: 1px solid #d9e8ea;
      border-radius: 14px;
      overflow: hidden;
    }
    .brand-icon img {
      width: 90%;
      height: 90%;
      object-fit: contain;
    }
    nav {
      display: flex;
      gap: 6px;
    }
    nav a {
      padding: 9px 11px;
      border-radius: 8px;
      font-size: 14px;
    }
    nav a:hover {
      color: #d6336c;
      background-color: #fff5f8;
    }
    .hero {
      min-height: 590px;
      padding: 70px 24px;
      display: flex;
      align-items: center;
      background: linear-gradient(135deg, #edf7f8, #ffffff, #fff5f8);
    }
    .hero-inner {
      max-width: 1150px;
      width: 100%;
      margin: 0 auto;
      display: grid;
      grid-template-columns: 1.12fr 0.88fr;
      align-items: center;
      gap: 50px;
    }
    .eyebrow {
      color: #d6336c;
      font-size: 12px;
      font-weight: 800;
      letter-spacing: 2px;
    }
    .hero h1 {
      max-width: 650px;
      margin: 18px 0;
      font-size: 54px;
      line-height: 1.08;
    }
    .hero h1 span {
      color: #d6336c;
    }
    .hero p {
      max-width: 520px;
      font-size: 17px;
    }
    .hero img {
      width: 100%;
      max-height: 500px;
      object-fit: contain;
      filter: drop-shadow(0 20px 24px rgba(9, 99, 126, 0.12));
    }
    .primary {
      display: inline-block;
      background-color: #075e78;
      color: #ffffff;
      border-radius: 10px;
      box-shadow: 0 10px 24px rgba(7, 94, 120, 0.16);
    }
    .primary:hover {
      background-color: #088395;
      transform: translateY(-2px);
    }
    .primary:disabled {
      background-color: #9dbfc4;
      cursor: not-allowed;
      box-shadow: none;
      transform: none;
    }
    .hero .primary {
      margin-top: 18px;
      background-color: #d6336c;
      padding: 14px 20px;
      font-weight: 700;
    }
    .secondary {
      background-color: #ffdbe5;
      color: #a62350;
    }
    .secondary:hover {
      background-color: #ffc7d6;
    }
    .danger {
      background-color: #fff5f8;
      color: #d6336c;
    }
    .full {
      width: 100%;
      margin-top: 10px;
    }
    .section {
      padding: 82px 24px;
      scroll-margin-top: 76px;
    }
    .container {
      max-width: 1100px;
      margin: 0 auto;
    }
    .section-title {
      max-width: 680px;
      margin: 0 auto 42px;
      text-align: center;
    }
    .section-title span {
      color: #d6336c;
      font-size: 12px;
      font-weight: 800;
      letter-spacing: 2px;
    }
    .section-title h2 {
      margin: 12px 0;
      font-size: 36px;
    }
    .section-title p {
      max-width: 600px;
      margin: 0 auto;
    }
    .card {
      background-color: #edf7f8;
      border: 1px solid #d9e8ea;
      border-radius: 18px;
      padding: 26px;
    }
    .tracker {
      background: linear-gradient(180deg, #edf7f8, #fff5f8);
    }
    main {
      max-width: 650px;
      margin: 0 auto;
      padding: 38px;
      background-color: #ffffff;
      border-radius: 24px;
      box-shadow: 0 22px 60px rgba(9, 99, 126, 0.12);
    }
    main section[hidden] {
      display: none;
    }
    main h1 {
      margin-top: 0;
      text-align: center;
      font-size: 30px;
    }
    .center {
      text-align: center;
    }
    .welcome-card {
      margin: 22px 0;
    }
    .small-info {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 8px;
      margin: 20px 0;
    }
    .small-info span {
      background-color: #ffffff;
      border: 1px solid #dcebec;
      border-radius: 20px;
      padding: 8px 11px;
      font-size: 12px;
      font-weight: 700;
    }
    .row {
      display: flex;
      gap: 12px;
      margin-top: 18px;
    }
    .row button {
      flex: 1;
    }
    .option {
      display: flex;
      align-items: center;
      gap: 12px;
      margin: 10px 0;
      padding: 15px;
      background-color: #ffffff;
      border: 1px solid #bfd8da;
      border-radius: 12px;
      cursor: pointer;
    }
    .option:hover {
      background-color: #f7fbfb;
      border-color: #7ab2b2;
    }
    .option.selected {
      background-color: #fff5f8;
      border: 2px solid #ed5a8b;
    }
    input[type="radio"] {
      accent-color: #d6336c;
    }
    .box {
      margin-top: 18px;
      padding: 18px;
      background-color: #ffffff;
      border: 1px solid #e7eeee;
      border-radius: 14px;
      text-align: left;
    }
    .score {
      display: flex;
      align-items: center;
      gap: 10px;
      margin: 12px 0;
      font-size: 13px;
    }
    .score span:first-child {
      width: 95px;
      font-weight: 700;
    }
    .track {
      flex: 1;
      height: 10px;
      overflow: hidden;
      background-color: #deedef;
      border-radius: 20px;
    }
    .fill {
      height: 100%;
      border-radius: 20px;
      background: linear-gradient(90deg, #d6336c, #f26a9a);
    }
    .history,
    .week-day {
      margin: 10px 0;
      padding: 15px;
      border-radius: 12px;
    }
    .history {
      background-color: #edf7f8;
      border-left: 4px solid #d6336c;
    }
    .history h3 {
      margin: 0 0 4px;
    }
    .history p {
      margin: 4px 0;
      font-size: 13px;
    }
    .week-day {
      display: flex;
      justify-content: space-between;
      background-color: #ffffff;
      border: 1px solid #e7eeee;
    }
    small {
      color: #607782;
    }
    .about {
      background-color: #fff5f8;
    }
    .about-inner {
      max-width: 760px;
      margin: 0 auto;
    }
    .about-inner h2 {
      font-size: 34px;
    }
    .about-point {
      margin-top: 10px;
      padding: 14px 16px;
      background-color: #ffffff;
      border: 1px solid #f0dce3;
      border-radius: 12px;
      font-weight: 600;
    }
    footer {
      height: 48px;
      background: linear-gradient(90deg, #075e78, #087f94);
    }
    @media (max-width: 900px) {
      .header-inner {
        min-height: auto;
        padding: 10px 18px;
        flex-direction: column;
        gap: 8px;
      }
      nav {
        width: 100%;
        justify-content: center;
        flex-wrap: wrap;
      }
      .hero {
        min-height: auto;
        padding: 55px 20px;
      }
      .hero-inner {
        grid-template-columns: 1fr;
        text-align: center;
      }
      .hero h1 {
        font-size: 44px;
      }
      .hero p {
        margin-left: auto;
        margin-right: auto;
      }
      .hero img {
        max-height: 390px;
      }
    }
    @media (max-width: 600px) {
      .brand {
        font-size: 16px;
      }
      .brand-icon {
        width: 42px;
        height: 42px;
      }
      nav a {
        padding: 7px 8px;
        font-size: 12px;
      }
      .hero {
        padding: 42px 16px;
      }
      .hero h1 {
        font-size: 34px;
      }
      .hero p {
        font-size: 15px;
      }
      .section {
        padding: 52px 15px;
      }
      .section-title h2,
      .about-inner h2 {
        font-size: 27px;
      }
      main {
        padding: 20px;
        border-radius: 18px;
      }
      .card {
        padding: 20px;
      }
      .row {
        flex-direction: column;
      }
      .score span:first-child {
        width: 82px;
      }
      .week-day {
        align-items: flex-start;
        flex-direction: column;
      }
    }
  </style>
</head>
<body id="home">
  <header>
    <div class="header-inner">
      <a href="#home" class="brand">
        <span class="brand-icon">
          <img src="Four-Leaf Clover in Vibrant Teal and Pink.png" alt="Mood tracker logo">
        </span>
        Human Mood Tracker
      </a>
      <nav>
        <a href="#home">Home</a>
        <a href="#tracker">Mood Check</a>
        <a href="#about">About</a>
      </nav>
    </div>
  </header>
  <section class="hero">
    <div class="hero-inner">
      <div>
        <span class="eyebrow">YOUR PERSONAL WELLBEING COMPANION</span>
        <h1>Understand Your <span>Feelings.</span><br><span>Take Care of </span>Yourself.</h1>
        <p>Emotions shape our everyday lives. Take a quiet moment to reflect on how you feel and learn a little more
          about yourself.</p>
        <a href="#tracker" class="primary">Check Your Mood →</a>
      </div>
      <img src="Cozy Woman with Heart Mug.png" alt="A woman enjoying a heart mug">
    </div>
  </section>
  <section id="tracker" class="section tracker">
    <div class="section-title">
      <span>MOOD ASSESSMENT</span>
      <h2>Take Your Daily Mood Check</h2>
      <p>Choose what feels closest to you. There are no right or wrong answers.</p>
    </div>
    <main>
      <section id="welcome">
        <div class="center">
          <h1>Human Mood Tracker</h1>
          <p>Understand your feelings. Take care of yourself.</p>
        </div>
        <div class="card welcome-card center">
          <h2>Welcome!</h2>
          <p>Your feelings are important. These five questions can help you think about how you feel today.</p>
          <div class="small-info">
            <span>📝 5 Questions</span>
            <span>⏱ 2 Minutes</span>
            <span>Personal Wellbeing</span>
          </div>
          <button id="startButton" onclick="startQuiz()" class="primary full">Start Mood Check →</button>
        </div>
        <button id="welcomeHistory" onclick="showHistory()" class="secondary full">View Previous Results</button>
        <button id="welcomeWeekly" onclick="showWeeklyReport()" class="secondary full">📊 View Weekly Report</button>
        <p class="center"><small>Give yourself a little time to check in.</small></p>
      </section>
      <section id="quiz" hidden>
        <h1>Daily Mood Check</h1>
        <p class="center">Think about how you have been feeling lately.</p>
        <div class="card">
          <h2 id="question"></h2>
          <p>Choose the answer that sounds most like you.</p>
          <div id="options"></div>
        </div>
        <div class="row">
          <button id="backButton" onclick="goBack()" class="secondary">← Back</button>
          <button id="nextButton" onclick="goNext()" class="primary" disabled>Next →</button>
        </div>
      </section>
      <section id="result" hidden>
        <p class="center"><small>YOUR MOOD RESULT</small></p>
        <h1>How Are You Feeling?</h1>
        <div class="card center">
          <div id="emoji" style="font-size: 65px;"></div>
          <h2 id="mood"></h2>
          <p id="description"></p>
          <div class="box">
            <h3>Your Wellbeing Tip</h3>
            <p id="tip"></p>
          </div>
          <div class="box">
            <h3>📊 Mood Score Breakdown</h3>
            <div id="scores"></div>
          </div>
          <p><small>Assessment completed: 5 / 5 questions</small></p>
        </div>
        <button id="retakeButton" onclick="startQuiz()" class="primary full">Take the Check Again ↻</button>
        <button id="resultHistory" onclick="showHistory()" class="secondary full">View Previous Results</button>
        <button id="resultWeekly" onclick="showWeeklyReport()" class="secondary full">📊 View Weekly Report</button>
        <p class="center"><small>This is for reflection, not a medical diagnosis.</small></p>
      </section>
      <section id="historyScreen" hidden>
        <h1>Mood History</h1>
        <p class="center">The mood checks you have completed before.</p>
        <div id="historyList"></div>
        <button class="primary full returnButton" onclick="goHome()">Back</button>
        <button id="clearButton" onclick="clearHistory()" class="danger full">Clear History</button>
      </section>
      <section id="weekly" hidden>
        <h1>Weekly Mood Report</h1>
        <p class="center">A summary of the last seven days.</p>
        <div class="card center">
          <h2 id="weeklyMood">No Data</h2>
          <p id="weeklyTotal"></p>
        </div>
        <div class="card">
          <h3>Mood Breakdown</h3>
          <div id="weeklyScores"></div>
        </div>
        <div class="card">
          <h3>Daily Mood History</h3>
          <div id="weeklyDays"></div>
        </div>
        <button class="primary full returnButton" onclick="goHome()">Back</button>
      </section>
    </main>
  </section>
  <section id="about" class="section about">
    <div class="about-inner">
      <span class="eyebrow">ABOUT THIS WEBSITE</span>
      <h2>What Is Human Mood Tracker?</h2>
      <p>Human Mood Tracker is a simple online tool to notice your feelings and build awareness of your wellbeing.</p>
      <p>It asks five questions and finds the mood category you chose most often.</p>
      <p>Your results can help you reflect, find a helpful next step and keep track of how you have been feeling.</p>
      <div class="about-point">💓 A little more emotional awareness</div>
      <div class="about-point">📊 Mood checks and weekly reports</div>
      <div class="about-point">🔒 Results stay in your browser</div>
      <p><small>This tool is for personal reflection and is not a medical diagnosis.</small></p>
    </div>
  </section>
  <footer></footer>
  <script>
    const questions = [
      {
        text: "How are you feeling today?",
        choices: [
          { label: "😊 Very happy and positive", mood: "Happy" },
          { label: "😌 Peaceful and relaxed", mood: "Calm" },
          { label: "😴 Tired and low in energy", mood: "Tired" },
          { label: "😟 Sad or stressed", mood: "Sad" }
        ]
      },
      {
        text: "How would you describe your energy level?",
        choices: [
          { label: "⚡ Full of energy", mood: "Happy" },
          { label: "🌿 Comfortable and balanced", mood: "Calm" },
          { label: "💤 Very tired and sleepy", mood: "Tired" },
          { label: "😣 Low energy and worried", mood: "Stressed" }
        ]
      },
      {
        text: "How are you managing your studies or work?",
        choices: [
          { label: "🌟 Everything is going well", mood: "Happy" },
          { label: "😌 Managing things peacefully", mood: "Calm" },
          { label: "😴 I need a break", mood: "Tired" },
          { label: "😰 I feel pressure and stress", mood: "Stressed" }
        ]
      },
      {
        text: "How was your sleep recently?",
        choices: [
          { label: "😊 I slept very well", mood: "Happy" },
          { label: "🌙 I had peaceful sleep", mood: "Calm" },
          { label: "🥱 Not enough sleep", mood: "Tired" },
          { label: "😟 Sleep disturbed by worries", mood: "Stressed" }
        ]
      },
      {
        text: "How do you feel about tomorrow?",
        choices: [
          { label: "🌈 Excited and looking forward to it", mood: "Happy" },
          { label: "🌿 Relaxed and confident", mood: "Calm" },
          { label: "😴 I need more rest", mood: "Tired" },
          { label: "💭 Worried or uncertain", mood: "Sad" }
        ]
      }
    ];
    const moodInfo = {
      Happy: {
        emoji: "😊",
        desc: "You seem happy and positive today.",
        tip: "Keep doing the things that bring you joy and notice the small good moments."
      },
      Calm: {
        emoji: "😌",
        desc: "You seem calm and peaceful today.",
        tip: "Make time for relaxing activities and keep a steady routine."
      },
      Tired: {
        emoji: "😴",
        desc: "You seem tired or low on energy.",
        tip: "Take a break, drink some water and try to get enough rest."
      },
      Sad: {
        emoji: "😢",
        desc: "You may be feeling sad today.",
        tip: "Be gentle with yourself and reach out to someone you trust."
      },
      Stressed: {
        emoji: "😟",
        desc: "You may be feeling stressed.",
        tip: "Take a few slow breaths, break tasks into smaller steps and make room to relax."
      },
      Mixed: {
        emoji: "🌈",
        desc: "Your answers show a mix of feelings.",
        tip: "Give yourself time to reflect and care for whatever you are experiencing."
      }
    };
    const moods = ["Happy", "Calm", "Tired", "Sad", "Stressed"];
    const allMoods = ["Happy", "Calm", "Tired", "Sad", "Stressed", "Mixed"];
    let questionNumber = 0;
    let answers = [];
    let quizFinished = false;
    let savedResults = readHistory();
    function get(id) {
      return document.getElementById(id);
    }
    function showScreen(name) {
      let screens = document.querySelectorAll("main > section");
      for (let i = 0; i < screens.length; i++) {
        screens[i].hidden = screens[i].id !== name;
      }
    }
    function readHistory() {
      try {
        let data = JSON.parse(localStorage.getItem("moodHistory"));
        if (Array.isArray(data)) {
          return data;
        }
      } catch (error) {
        console.log("Could not read saved history.");
      }
      return [];
    }
    function startQuiz() {
      questionNumber = 0;
      answers = [null, null, null, null, null];
      showScreen("quiz");
      showQuestion();
    }
    function showQuestion() {
      let question = questions[questionNumber];
      get("question").textContent = question.text;
      let options = "";
      for (let i = 0; i < question.choices.length; i++) {
        let checked = "";
        let style = "option";
        if (answers[questionNumber] === i) {
          checked = "checked";
          style = "option selected";
        }
        options += '<label class="' + style + '">';
        options += '<input type="radio" name="answer" value="' + i + '" ' + checked + ' onchange="chooseAnswer(this)">';
        options += ' ' + question.choices[i].label + '</label>';
      }
      get("options").innerHTML = options;
      get("backButton").style.visibility = "visible";
      if (questionNumber === 0) {
        get("backButton").style.visibility = "hidden";
      }
      get("nextButton").disabled = answers[questionNumber] === null;
      get("nextButton").textContent = "Next →";
      if (questionNumber === questions.length - 1) {
        get("nextButton").textContent = "Find My Mood →";
      }
    }
    function chooseAnswer(radio) {
      answers[questionNumber] = Number(radio.value);
      get("nextButton").disabled = false;
      let options = document.querySelectorAll("#options .option");
      for (let i = 0; i < options.length; i++) {
        options[i].classList.remove("selected");
      }
      radio.parentElement.classList.add("selected");
    }
    function goBack() {
      if (questionNumber > 0) {
        questionNumber--;
        showQuestion();
      }
    }
    function goNext() {
      if (answers[questionNumber] === null) {
        return;
      }
      if (questionNumber === questions.length - 1) {
        finishQuiz();
      } else {
        questionNumber++;
        showQuestion();
      }
    }
    function findTopMoods(scores, names) {
      let highest = 0;
      let top = [];
      for (let i = 0; i < names.length; i++) {
        let name = names[i];
        if (scores[name] > highest) {
          highest = scores[name];
          top = [name];
        } else if (scores[name] === highest && highest > 0) {
          top.push(name);
        }
      }
      return top;
    }
    function showScores(id, names, scores, total, showTotal) {
      let html = "";
      for (let i = 0; i < names.length; i++) {
        let name = names[i];
        let count = scores[name];
        let percent = 0;
        if (total > 0) {
          percent = count / total * 100;
        }
        let value = count;
        if (showTotal) {
          value = count + "/" + total;
        }
        html += '<div class="score"><span>' + moodInfo[name].emoji + ' ' + name + '</span>';
        html += '<div class="track"><div class="fill" style="width: ' + percent + '%"></div></div>';
        html += '<span>' + value + '</span></div>';
      }
      get(id).innerHTML = html;
    }
    function finishQuiz() {
      let scores = { Happy: 0, Calm: 0, Tired: 0, Sad: 0, Stressed: 0 };
      for (let i = 0; i < answers.length; i++) {
        let mood = questions[i].choices[answers[i]].mood;
        scores[mood]++;
      }
      let top = findTopMoods(scores, moods);
      let mood = "Mixed";
      if (top.length === 1) {
        mood = top[0];
      }
      get("emoji").textContent = moodInfo[mood].emoji;
      get("tip").textContent = moodInfo[mood].tip;
      if (mood === "Mixed") {
        get("mood").textContent = "Mixed Emotions";
        get("description").textContent = moodInfo[mood].desc + " Main feelings: " + top.join(", ") + ".";
      } else {
        get("mood").textContent = "You are feeling " + mood;
        get("description").textContent = moodInfo[mood].desc;
      }
      showScores("scores", moods, scores, questions.length, true);
      let now = new Date();
      savedResults.unshift({ mood: mood, date: now.toLocaleString(), timestamp: now.getTime() });
      if (savedResults.length > 30) {
        savedResults = savedResults.slice(0, 30);
      }
      localStorage.setItem("moodHistory", JSON.stringify(savedResults));
      quizFinished = true;
      showScreen("result");
    }
    function showHistory() {
      let html = "";
      if (savedResults.length === 0) {
        html = '<div class="card center">No previous mood results found.</div>';
      }
      for (let i = 0; i < savedResults.length; i++) {
        let item = savedResults[i];
        let date = new Date(item.timestamp).toLocaleString();
        html += '<div class="history"><h3>' + moodInfo[item.mood].emoji + ' ' + item.mood + '</h3>';
        html += '<p>' + date + '</p></div>';
      }
      get("historyList").innerHTML = html;
      showScreen("historyScreen");
    }
    function showWeeklyReport() {
      let now = new Date();
      let start = new Date();
      start.setHours(0, 0, 0, 0);
      start.setDate(start.getDate() - 6);
      let scores = { Happy: 0, Calm: 0, Tired: 0, Sad: 0, Stressed: 0, Mixed: 0 };
      let total = 0;
      let html = "";
      for (let i = 0; i < savedResults.length; i++) {
        let item = savedResults[i];
        if (item.timestamp >= start.getTime() && item.timestamp <= now.getTime()) {
          scores[item.mood]++;
          total++;
          let date = new Date(item.timestamp).toLocaleDateString();
          html += '<div class="week-day"><span>' + date + '</span>';
          html += '<strong>' + moodInfo[item.mood].emoji + ' ' + item.mood + '</strong></div>';
        }
      }
      let top = findTopMoods(scores, allMoods);
      if (total === 0) {
        get("weeklyMood").textContent = "No assessments this week";
        html = "<p>No mood assessments recorded this week.</p>";
      } else if (top.length === 1) {
        get("weeklyMood").textContent = moodInfo[top[0]].emoji + " " + top[0];
      } else {
        get("weeklyMood").textContent = "🌈 Mixed Mood Pattern";
      }
      get("weeklyTotal").textContent = total + " assessments in the last 7 days";
      get("weeklyDays").innerHTML = html;
      showScores("weeklyScores", allMoods, scores, total, false);
      showScreen("weekly");
    }
    function goHome() {
      if (quizFinished) {
        showScreen("result");
      } else {
        showScreen("welcome");
      }
    }
    function clearHistory() {
      if (confirm("Clear all mood history?")) {
        savedResults = [];
        localStorage.removeItem("moodHistory");
        showHistory();
      }
    }
  </script>
</body>
</html>
