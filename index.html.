# Axo-Finder-c

<!DOCTYPE html>

<html lang="fr">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<meta name="theme-color" content="#090711">

<title>AXO FINDER</title>

<style>

* {

  box-sizing: border-box;

  margin: 0;

  padding: 0;

}

body {

  background: #090711;

  color: white;

  font-family: Arial, sans-serif;

  min-height: 100vh;

  display: flex;

  justify-content: center;

  align-items: center;

  padding: 20px;

}

.container {

  width: 100%;

  max-width: 650px;

  text-align: center;

}

.logo {

  font-size: 45px;

  font-weight: 900;

  color: #a855f7;

  text-shadow: 0 0 25px #9333ea;

  margin-bottom: 12px;

}

.subtitle {

  color: #aaa;

  margin-bottom: 35px;

}

.search-box {

  background: #151020;

  border: 1px solid #7e22ce;

  border-radius: 18px;

  padding: 25px;

  box-shadow: 0 0 25px #581c8740;

}

label {

  display: block;

  text-align: left;

  margin: 15px 0 8px;

  color: #d8b4fe;

}

input, select {

  width: 100%;

  padding: 15px;

  border-radius: 10px;

  border: 1px solid #5b21b6;

  background: #090711;

  color: white;

  font-size: 16px;

  outline: none;

}

input:focus, select:focus {

  border-color: #c084fc;

  box-shadow: 0 0 10px #9333ea;

}

button {

  width: 100%;

  margin-top: 22px;

  padding: 16px;

  border: none;

  border-radius: 10px;

  background: linear-gradient(90deg, #7e22ce, #a855f7);

  color: white;

  font-size: 17px;

  font-weight: bold;

  cursor: pointer;

}

button:hover {

  opacity: .85;

}

#message {

  color: #c4b5fd;

  margin-top: 20px;

  line-height: 1.5;

}

.footer {

  color: #777;

  font-size: 12px;

  margin-top: 35px;

}

</style>

</head>

<body>

<div class="container">

  <div class="logo">AXO FINDER</div>

  <p class="subtitle">

    Public Profile Search Engine

  </p>

  <div class="search-box">

    <h2>🔎 Recherche publique</h2>

    <label for="type">Type de recherche</label>

    <select id="type">

      <option value="name">Prénom et nom</option>

      <option value="username">Pseudonyme</option>

    </select>

    <label for="query">Nom ou pseudonyme</label>

    <input

      id="query"

      type="text"

      placeholder="Ex : Jean Dupont ou @pseudo"

      maxlength="100"

    >

    <label for="platform">Plateforme</label>

    <select id="platform">

      <option value="all">Toutes les sources publiques</option>

      <option value="linkedin">LinkedIn</option>

      <option value="github">GitHub</option>

      <option value="website">Sites professionnels</option>

    </select>

    <button onclick="searchProfiles()">

      🔍 LANCER LA RECHERCHE

    </button>

    <p id="message"></p>

  </div>

  <div class="footer">

    AXO FINDER © 2026

    <br>

    Recherche de profils publics.

    Respect de la vie privée.

  </div>

</div>

<script>

function searchProfiles() {

  const type = document.getElementById("type").value;

  const query = document.getElementById("query").value.trim();

  const platform = document.getElementById("platform").value;

  const message = document.getElementById("message");

  if (!query) {

    message.textContent = "⚠️ Entre un nom ou un pseudonyme.";

    return;

  }

  if (query.length < 2) {

    message.textContent = "Entre au moins 2 caractères.";

    return;

  }

  const cleanQuery = query.replace(/^@/, "");

  let search = '"' + cleanQuery + '"';

  let finalQuery = "";

  const sites = {

    linkedin: "site:linkedin.com/in/",

    github: "site:github.com/",

    website: ""

  };

  if (platform === "all") {

    finalQuery = search +

      " (profil professionnel OR portfolio OR profil public)";

  } else if (platform === "website") {

    finalQuery = search +

      " (portfolio OR site professionnel OR biographie)";

  } else {

    finalQuery = sites[platform] + " " + search;

  }

  const url =

    "https://www.google.com/search?q=" +

    encodeURIComponent(finalQuery);

  message.textContent =

    "Recherche lancée ! Consulte les résultats publics.";

  window.open(url, "_blank", "noopener,noreferrer");

}

document.getElementById("query")

.addEventListener("keydown", function(event) {

  if (event.key === "Enter") {

    searchProfiles();

  }

});

</script>

</body>

</html>
