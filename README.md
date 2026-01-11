# election-poll-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Election Poll</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body{
  font-family: Arial, sans-serif;
  background:#f4f6f8;
  padding:20px;
}
.container{
  max-width:500px;
  margin:auto;
  background:#fff;
  padding:20px;
  border-radius:10px;
  box-shadow:0 0 10px rgba(0,0,0,0.1);
}
h2{text-align:center;}
.candidate{margin:15px 0;}
.name{display:flex;justify-content:space-between;}
.bar{
  background:#ddd;
  border-radius:20px;
  overflow:hidden;
}
.fill{
  height:15px;
  width:0%;
  background:#4CAF50;
}
button{
  width:100%;
  padding:10px;
  margin-top:15px;
  border:none;
  border-radius:5px;
  background:#007bff;
  color:white;
  font-size:16px;
}
button:disabled{background:gray;}
</style>
</head>
<body>

<div class="container">
<h2>Election Poll</h2>

<div class="candidate">
  <div class="name"><span>Abdul Razik</span><span id="p0">0%</span></div>
  <div class="bar"><div class="fill" id="b0"></div></div>
</div>

<div class="candidate">
  <div class="name"><span>Yakub Khan</span><span id="p1">0%</span></div>
  <div class="bar"><div class="fill" id="b1"></div></div>
</div>

<div class="candidate">
  <div class="name"><span>Aazad Khan</span><span id="p2">0%</span></div>
  <div class="bar"><div class="fill" id="b2"></div></div>
</div>

<div class="candidate">
  <div class="name"><span>Shiakh Aziz</span><span id="p3">0%</span></div>
  <div class="bar"><div class="fill" id="b3"></div></div>
</div>

<div class="candidate">
  <div class="name"><span>Farukh Khan</span><span id="p4">0%</span></div>
  <div class="bar"><div class="fill" id="b4"></div></div>
</div>

<div class="candidate">
  <div class="name"><span>Shahrukh</span><span id="p5">0%</span></div>
  <div class="bar"><div class="fill" id="b5"></div></div>
</div>

<button onclick="vote()">Vote Now</button>
<p id="msg" style="text-align:center;color:red;"></p>
</div>

<script>
let votes = JSON.parse(localStorage.getItem("votes")) || [0,0,0,0,0,0];
let voted = localStorage.getItem("voted");

function vote(){
  if(voted){
    document.getElementById("msg").innerText="You have already voted!";
    return;
  }
  let choice = prompt("Enter candidate number (1-6)");
  if(choice>=1 && choice<=6){
    votes[choice-1]++;
    localStorage.setItem("votes",JSON.stringify(votes));
    localStorage.setItem("voted",true);
    update();
  }
}

function update(){
  let total = votes.reduce((a,b)=>a+b,0);
  votes.forEach((v,i)=>{
    let per = total ? ((v/total)*100).toFixed(1) : 0;
    document.getElementById("p"+i).innerText = per+"%";
    document.getElementById("b"+i).style.width = per+"%";
  });
}
update();
</script>

</body>
</html>
