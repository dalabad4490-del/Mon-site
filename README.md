<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Inscription</title>
<style>
body{
  font-family: Arial, sans-serif;
  background: linear-gradient(120deg,#4facfe,#00f2fe);
  height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  margin:0;
}
.container{
  background:white;
  padding:30px;
  border-radius:15px;
  width:300px;
  box-shadow:0 10px 25px rgba(0,0,0,0.2);
  text-align:center;
}
input{
  width:100%;
  padding:10px;
  margin:10px 0;
  border-radius:8px;
  border:1px solid #ccc;
}
button{
  width:100%;
  padding:10px;
  border:none;
  border-radius:8px;
  background:#4facfe;
  color:white;
  font-size:16px;
  cursor:pointer;
}
button:hover{
  background:#2f80ed;
}
#message{
  margin-top:10px;
  font-size:14px;
  color:green;
}
</style>
</head>
<body>

<div class="container">
  <h2>Inscription</h2>
  <form id="form">
    <input type="text" id="nom" placeholder="Nom" required>
    <input type="email" id="email" placeholder="Email" required>
    <input type="password" id="password" placeholder="Mot de passe" required>
    <button type="submit">S'inscrire</button>
  </form>
  <div id="message"></div>
</div>

<script>
document.getElementById("form").addEventListener("submit", function(e){
  e.preventDefault();

  let nom = document.getElementById("nom").value;
  let email = document.getElementById("email").value;
  let password = document.getElementById("password").value;

  let user = {nom,email,password};

  let users = JSON.parse(localStorage.getItem("users")) || [];
  users.push(user);
  localStorage.setItem("users", JSON.stringify(users));

  document.getElementById("message").textContent = "Inscription réussie ✅";
  document.getElementById("form").reset();
});
</script>

</body>
</html> Mon-site
