<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Our Movie Nights</title>
  <style>
    body {
      font-family: 'Arial', sans-serif;
      background: linear-gradient(to right, #ffe6e6, #fff0f5);
      margin: 0;
      padding: 0;
      overflow-x: hidden;
    }

    h1, h2, h3, p, label {
      color: #d6336c;
    }

    .container {
      max-width: 600px;
      margin: 40px auto;
      background: #fff;
      padding: 20px;
      border-radius: 20px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.1);
      text-align: center;
    }

    input, button, select {
      padding: 10px;
      margin-top: 10px;
      border-radius: 10px;
      border: 1px solid #ddd;
      width: 90%;
    }

    button {
      background: #ff80ab;
      color: white;
      cursor: pointer;
      border: none;
      transition: background 0.3s ease;
    }

    button:hover {
      background: #ff4d88;
    }

    #floating-hearts, #floating-initials {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      overflow: hidden;
      z-index: -1;
    }

    .heart, .initial {
      position: absolute;
      font-size: 20px;
      animation: float 10s infinite;
      opacity: 0.7;
      color: #ff4d88;
    }

    .initial {
      color: #d6336c;
      font-weight: bold;
    }

    @keyframes float {
      0% {
        transform: translateY(100vh) scale(1);
        opacity: 0.8;
      }
      100% {
        transform: translateY(-10vh) scale(1.2);
        opacity: 0;
      }
    }

    .time-display {
      margin-top: 15px;
      font-size: 14px;
      color: #555;
    }
  </style>
</head>
<body>
  <div id="floating-hearts"></div>
  <div id="floating-initials"></div>

  <div class="container">
    <h1>Hi Nomuunzul & Uno, let's plan our next date! ❤️</h1>
    <h3>Pick a date and time (Vancouver time)</h3>
    <input type="date" id="datePicker">
    <input type="time" id="timePicker">

    <div class="time-display">
      <p><strong>Vancouver Time:</strong> <span id="vanTime">--:--</span></p>
      <p><strong>Seoul Time:</strong> <span id="seoulTime">--:--</span></p>
    </div>

    <h3>Pick a movie</h3>
    <select id="movieList"></select>
    <button onclick="pickRandomMovie()">Surprise Me</button>

    <h3>Your Date Invite</h3>
    <p id="inviteMessage">No date set yet.</p>
    <button onclick="generateInvite()">Generate Invitation</button>
  </div>

  <script>
    const defaultMovies = ["La La Land", "The Notebook", "Pride & Prejudice", "About Time", "The Vow"];

    function populateMovieList() {
      const movieList = document.getElementById('movieList');
      movieList.innerHTML = '';
      defaultMovies.forEach(movie => {
        const option = document.createElement('option');
        option.value = movie;
        option.textContent = movie;
        movieList.appendChild(option);
      });
    }

    function pickRandomMovie() {
      const randomIndex = Math.floor(Math.random() * defaultMovies.length);
      document.getElementById('movieList').selectedIndex = randomIndex;
    }

    function updateTimeDisplay() {
      const date = document.getElementById('datePicker').value;
      const time = document.getElementById('timePicker').value;
      if (!date || !time) return;

      const vancouverDateTime = new Date(`${date}T${time}:00`);

      // Convert Vancouver time to Seoul time
      const seoulOptions = { timeZone: 'Asia/Seoul', hour: '2-digit', minute: '2-digit', weekday: 'short', month: 'short', day: 'numeric' };
      const vanOptions = { timeZone: 'America/Vancouver', hour: '2-digit', minute: '2-digit', weekday: 'short', month: 'short', day: 'numeric' };

      const vanFormatted = new Intl.DateTimeFormat('en-US', vanOptions).format(vancouverDateTime);
      const seoulFormatted = new Intl.DateTimeFormat('en-US', seoulOptions).format(vancouverDateTime);

      document.getElementById('vanTime').innerText = vanFormatted;
      document.getElementById('seoulTime').innerText = seoulFormatted;
    }

    function generateInvite() {
      const date = document.getElementById('datePicker').value;
      const time = document.getElementById('timePicker').value;
      const movie = document.getElementById('movieList').value;

      if (!date || !time || !movie) {
        document.getElementById('inviteMessage').innerText = 'Please select a date, time, and movie first.';
        return;
      }

      const vancouverDateTime = new Date(`${date}T${time}:00`);

      const seoulOptions = { timeZone: 'Asia/Seoul', hour: '2-digit', minute: '2-digit', weekday: 'long', month: 'short', day: 'numeric' };
      const vanOptions = { timeZone: 'America/Vancouver', hour: '2-digit', minute: '2-digit', weekday: 'long', month: 'short', day: 'numeric' };

      const vanFormatted = new Intl.DateTimeFormat('en-US', vanOptions).format(vancouverDateTime);
      const seoulFormatted = new Intl.DateTimeFormat('en-US', seoulOptions).format(vancouverDateTime);

      document.getElementById('inviteMessage').innerText =
        `Hey Nomuunzul, our next date is on ${vanFormatted} (Vancouver time), which is ${seoulFormatted} (Seoul time). Let's watch "${movie}" together! ❤️ - Uno`;
    }

    function createFloatingElements(containerId, contentArray, className) {
      const container = document.getElementById(containerId);
      setInterval(() => {
        const element = document.createElement('div');
        element.classList.add(className);
        element.style.left = Math.random() * 100 + 'vw';
        element.style.animationDuration = 5 + Math.random() * 5 + 's';
        element.innerText = contentArray[Math.floor(Math.random() * contentArray.length)];
        container.appendChild(element);
        setTimeout(() => container.removeChild(element), 10000);
      }, 500);
    }

    document.getElementById('datePicker').addEventListener('change', updateTimeDisplay);
    document.getElementById('timePicker').addEventListener('change', updateTimeDisplay);

    window.onload = function() {
      populateMovieList();
      createFloatingElements('floating-hearts', ['❤️', '💕', '💖', '💘'], 'heart');
      createFloatingElements('floating-initials', ['N', 'U'], 'initial');
    };
  </script>
</body>
</html>
