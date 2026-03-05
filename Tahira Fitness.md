Tahira Fitness   
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Tahira Fitness</title>  
  
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>  
  
<style>  
body{  
  margin:0;  
  font-family:Arial, Helvetica, sans-serif;  
  background:#0b0b0b;  
  color:white;  
}  
  
header{  
  text-align:center;  
  padding:70px 20px;  
  background:linear-gradient(135deg,#111,#000);  
}  
  
header h1{  
  font-size:48px;  
  margin-bottom:10px;  
}  
  
header p{  
  color:#bbb;  
}  
  
nav{  
  display:flex;  
  justify-content:center;  
  background:#121212;  
  padding:15px;  
  flex-wrap:wrap;  
}  
  
nav a{  
  color:white;  
  text-decoration:none;  
  margin:10px 15px;  
  font-weight:bold;  
}  
  
nav a:hover{  
  color:#00ff9c;  
}  
  
.container{  
  max-width:1000px;  
  margin:auto;  
  padding:40px 20px;  
}  
  
section{  
  margin-bottom:60px;  
}  
  
h2{  
  border-left:4px solid #00ff9c;  
  padding-left:10px;  
}  
  
.card{  
  background:#151515;  
  padding:25px;  
  border-radius:10px;  
  margin-top:15px;  
}  
  
.gallery{  
  display:grid;  
  grid-template-columns:repeat(auto-fit,minmax(200px,1fr));  
  gap:15px;  
  margin-top:20px;  
}  
  
.gallery img{  
  width:100%;  
  border-radius:10px;  
}  
  
table{  
  width:100%;  
  border-collapse:collapse;  
  margin-top:15px;  
}  
  
table th, table td{  
  padding:12px;  
  border-bottom:1px solid #333;  
  text-align:left;  
}  
  
.goal{  
  margin-top:10px;  
}  
  
.progress{  
  background:#333;  
  border-radius:20px;  
  overflow:hidden;  
  height:12px;  
  margin-top:5px;  
}  
  
.progress-bar{  
  height:100%;  
  background:#00ff9c;  
}  
  
footer{  
  text-align:center;  
  padding:30px;  
  background:#111;  
  color:#888;  
}  
  
</style>  
</head>  
  
<body>  
  
<header>  
<h1>Tahira Fitness</h1>  
<p>My Personal Fitness & Health Journey</p>  
</header>  
  
<nav>  
<a href="#about">About</a>  
<a href="#progress">Progress</a>  
<a href="#workouts">Workout Log</a>  
<a href="#gallery">Gallery</a>  
<a href="#goals">Goals</a>  
<a href="#contact">Contact</a>  
</nav>  
  
<div class="container">  
  
<section id="about">  
<h2>About Me</h2>  
<div class="card">  
<p>  
Welcome to my fitness journey. I train consistently with weight training and cardio to improve my health, strength, and confidence. My goal is to reach my best physical condition while building discipline and a healthy lifestyle.  
</p>  
</div>  
</section>  
  
<section id="progress">  
<h2>Weight Progress</h2>  
<div class="card">  
<canvas id="weightChart"></canvas>  
</div>  
</section>  
  
<section id="workouts">  
<h2>Workout Log</h2>  
<div class="card">  
  
<table>  
<tr>  
<th>Day</th>  
<th>Workout</th>  
<th>Focus</th>  
</tr>  
  
<tr>  
<td>Monday</td>  
<td>Weights + Cardio</td>  
<td>Lower Body</td>  
</tr>  
  
<tr>  
<td>Tuesday</td>  
<td>Strength Training</td>  
<td>Upper Body</td>  
</tr>  
  
<tr>  
<td>Wednesday</td>  
<td>Cardio + Core</td>  
<td>Fat Burn</td>  
</tr>  
  
<tr>  
<td>Thursday</td>  
<td>Weights</td>  
<td>Glutes & Legs</td>  
</tr>  
  
<tr>  
<td>Friday</td>  
<td>Weights + HIIT</td>  
<td>Full Body</td>  
</tr>  
  
</table>  
  
</div>  
</section>  
  
<section id="gallery">  
<h2>Fitness Gallery</h2>  
  
<div class="card">  
  
<div class="gallery">  
  
<img src="https://images.unsplash.com/photo-1517960413843-0aee8e2b3285">  
<img src="https://images.unsplash.com/photo-1571019614242-c5c5dee9f50b">  
<img src="https://images.unsplash.com/photo-1558611848-73f7eb4001ab">  
<img src="https://images.unsplash.com/photo-1517836357463-d25dfeac3438">  
  
</div>  
  
</div>  
  
</section>  
  
<section id="goals">  
<h2>Fitness Goals</h2>  
  
<div class="card">  
  
<div class="goal">  
Target Weight: 170 lbs  
<div class="progress">  
<div class="progress-bar" style="width:60%"></div>  
</div>  
</div>  
  
<div class="goal">  
Strength Training 5 Days / Week  
<div class="progress">  
<div class="progress-bar" style="width:80%"></div>  
</div>  
</div>  
  
<div class="goal">  
Improve Cardio Endurance  
<div class="progress">  
<div class="progress-bar" style="width:50%"></div>  
</div>  
</div>  
  
</div>  
  
</section>  
  
<section id="contact">  
<h2>Contact</h2>  
  
<div class="card">  
<p>Email: your@email.com</p>  
<p>Instagram: @tahirafitness</p>  
</div>  
  
</section>  
  
</div>  
  
<footer>  
© 2026 Tahira Fitness  
</footer>  
  
<script>  
  
const ctx = document.getElementById('weightChart');  
  
new Chart(ctx, {  
type: 'line',  
data: {  
labels: ['Start','Month 1','Month 2','Month 3','Goal'],  
datasets: [{  
label: 'Weight Progress',  
data: [200,190,182,175,170],  
borderWidth:3  
}]  
},  
options: {  
scales: {  
y: {  
beginAtZero:false  
}  
}  
}  
});  
  
</script>  
  
</body>  
</html>  
