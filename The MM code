<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>March Madness Bracket Simulator</title>

<style>
body {
  font-family: Arial, sans-serif;
  background: #0b1d3a;
  color: white;
  text-align: center;
}

h1 {
  margin-bottom: 5px;
}

.region {
  margin: 20px auto;
  padding: 10px;
  max-width: 900px;
  border: 1px solid #1f3c88;
  border-radius: 8px;
}

.region h2 {
  margin-bottom: 10px;
}

.seed-row {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 6px;
}

select {
  width: 200px;
  padding: 5px;
}

button {
  padding: 12px 25px;
  font-size: 16px;
  margin: 20px;
  border: none;
  border-radius: 6px;
  background: #fdb827;
  cursor: pointer;
}

.bracket {
  display: flex;
  justify-content: center;
  gap: 40px;
  margin-top: 30px;
}

.round {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.team {
  background: #1f3c88;
  padding: 8px;
  border-radius: 6px;
  cursor: pointer;
}

.team:hover {
  background: #fdb827;
  color: black;
}

.winner {
  background: #28a745 !important;
  cursor: default;
}
</style>
</head>

<body>

<h1>March Madness Bracket Simulator</h1>
<p>Select any 64 NCAA teams, assign seeds, then click winners</p>

<div id="regions"></div>

<button onclick="generateBracket()">Generate Bracket</button>

<div class="bracket" id="bracket"></div>

<script>
// =======================
// FULL NCAA D1 TEAM LIST
// =======================
const teams = [
"Alabama","Alabama A&M","Alabama State","Albany","American","Appalachian State","Arizona","Arizona State",
"Arkansas","Arkansas State","Auburn","Ball State","Baylor","Belmont","Boise State","Boston College",
"Boston University","Bowling Green","Bradley","Brown","Bryant","Bucknell","Buffalo","Butler",
"BYU","Cal Poly","Cal State Bakersfield","Cal State Fullerton","Cal State Northridge","California",
"Campbell","Canisius","Central Connecticut","Central Michigan","Charleston","Charlotte","Chattanooga",
"Cincinnati","Clemson","Cleveland State","Coastal Carolina","Colgate","Colorado","Colorado State",
"Columbia","Connecticut","Cornell","Creighton","Dartmouth","Davidson","Dayton","Delaware",
"DePaul","Detroit Mercy","Drake","Drexel","Duke","Duquesne","East Carolina","East Tennessee State",
"Eastern Kentucky","Eastern Michigan","Elon","Evansville","Fairfield","Florida","Florida Atlantic",
"Florida Gulf Coast","Florida State","Fordham","Fresno State","Furman","Gardner-Webb","George Mason",
"George Washington","Georgetown","Georgia","Georgia Southern","Georgia State","Georgia Tech",
"Gonzaga","Grambling State","Grand Canyon","Green Bay","Hampton","Harvard","Hawaii","High Point",
"Houston","Howard","Idaho","Idaho State","Illinois","Illinois State","Indiana","Indiana State",
"Iona","Iowa","Iowa State","Jackson State","James Madison","Kansas","Kansas State","Kennesaw State",
"Kent State","Kentucky","La Salle","Lehigh","Liberty","Lipscomb","Long Beach State","Longwood",
"Louisiana","Louisiana Tech","Louisville","Loyola Chicago","Loyola Marymount","Maine","Manhattan",
"Marist","Marquette","Marshall","Maryland","McNeese","Memphis","Mercer","Miami","Miami (OH)",
"Michigan","Michigan State","Middle Tennessee","Milwaukee","Minnesota","Mississippi State",
"Missouri","Monmouth","Montana","Montana State","Morehead State","Murray State","Navy","Nebraska",
"Nevada","New Mexico","New Mexico State","North Carolina","North Carolina State","North Dakota State",
"Northeastern","Northern Arizona","Northern Colorado","Northern Iowa","Northwestern","Notre Dame",
"Oakland","Ohio","Ohio State","Oklahoma","Oklahoma State","Old Dominion","Ole Miss","Oregon",
"Oregon State","Pacific","Penn State","Pepperdine","Pittsburgh","Portland","Portland State",
"Princeton","Providence","Purdue","Quinnipiac","Rhode Island","Rice","Richmond","Rider",
"Robert Morris","Rutgers","Sacramento State","Sacred Heart","Saint Joseph’s","Saint Louis",
"Saint Mary’s","Sam Houston","San Diego","San Diego State","San Francisco","San Jose State",
"Santa Clara","Seattle","Seton Hall","Siena","SMU","South Alabama","South Carolina","South Dakota State",
"South Florida","Southeastern Louisiana","Southern Illinois","Southern Miss","St. Bonaventure",
"St. John’s","Stanford","Stephen F. Austin","Stetson","Syracuse","TCU","Temple","Tennessee",
"Texas","Texas A&M","Texas Tech","Toledo","Towson","Troy","Tulane","Tulsa","UAB","UCF",
"UCLA","UMass","UNLV","USC","Utah","Utah State","UTSA","VCU","Vanderbilt","Vermont","Villanova",
"Virginia","Virginia Tech","Wake Forest","Washington","Washington State","Weber State","West Virginia",
"Wichita State","William & Mary","Winthrop","Wisconsin","Wofford","Wyoming","Xavier","Yale"
];

// =======================
// BUILD REGION SELECTORS
// =======================
const regions = ["East", "West", "South", "Midwest"];
const container = document.getElementById("regions");

regions.forEach(region => {
  const div = document.createElement("div");
  div.className = "region";
  div.innerHTML = `<h2>${region} Region</h2>`;

  for (let seed = 1; seed <= 16; seed++) {
    const row = document.createElement("div");
    row.className = "seed-row";

    const select = document.createElement("select");
    teams.forEach(t => {
      const option = document.createElement("option");
      option.value = t;
      option.text = t;
      select.appendChild(option);
    });

    row.innerHTML = `<strong>Seed ${seed}</strong>`;
    row.appendChild(select);
    div.appendChild(row);
  }

  container.appendChild(div);
});

// =======================
// BRACKET GENERATION
// =======================
function generateBracket() {
  const selections = document.querySelectorAll("select");
  let chosen = [...selections].map(s => s.value);

  const bracket = document.getElementById("bracket");
  bracket.innerHTML = "";

  let current = chosen;

  while (current.length > 1) {
    const round = document.createElement("div");
    round.className = "round";
    let next = [];

    for (let i = 0; i < current.length; i += 2) {
      const t1 = document.createElement("div");
      const t2 = document.createElement("div");

      t1.className = "team";
      t2.className = "team";

      t1.textContent = current[i];
      t2.textContent = current[i + 1];

      t1.onclick = () => pick(t1, t2, next);
      t2.onclick = () => pick(t2, t1, next);

      round.appendChild(t1);
      round.appendChild(t2);
    }

    bracket.appendChild(round);
    current = next;
  }
}

function pick(winner, loser, next) {
  if (winner.classList.contains("winner")) return;
  winner.classList.add("winner");
  loser.style.pointerEvents = "none";
  next.push(winner.textContent);
}
</script>

</body>
</html>
