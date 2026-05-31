<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Calculadora de Derivadas Algebraicas</title>

<style>
body{
    font-family: Arial, sans-serif;
    background: #f4f6f9;
    margin: 0;
    padding: 20px;
}

.container{
    max-width: 800px;
    margin: auto;
    background: white;
    padding: 25px;
    border-radius: 15px;
    box-shadow: 0 0 15px rgba(0,0,0,0.15);
}

h1{
    text-align: center;
    color: #1e3a8a;
}

textarea{
    width: 100%;
    height: 100px;
    padding: 10px;
    font-size: 18px;
    border-radius: 10px;
    border: 1px solid #ccc;
}

button{
    width: 100%;
    padding: 12px;
    margin-top: 15px;
    font-size: 18px;
    border: none;
    border-radius: 10px;
    background: #2563eb;
    color: white;
    cursor: pointer;
}

button:hover{
    background: #1d4ed8;
}

.resultado{
    margin-top: 20px;
    padding: 15px;
    background: #eef2ff;
    border-radius: 10px;
}

.ejemplo{
    background: #f8fafc;
    padding: 10px;
    border-radius: 8px;
    margin-top: 15px;
}
</style>
</head>
<body>

<div class="container">

<h1>Calculadora de Derivadas Algebraicas</h1>

<p>Escribe una función algebraica.</p>

<div class="ejemplo">
Ejemplo: 3x^4 + 2x^2 - 5x + 7
</div>

<textarea id="funcion"></textarea>

<button onclick="derivar()">Calcular Derivada</button>

<div class="resultado">
<h3>Resultado:</h3>
<p id="salida">Aquí aparecerá la derivada.</p>
</div>

</div>

<script>

function derivar() {

let expresion = document.getElementById("funcion").value;

expresion = expresion.replace(/\s+/g,'');

let terminos = expresion.match(/[+-]?[^+-]+/g);

if(!terminos){
document.getElementById("salida").innerHTML =
"Ingresa una función válida.";
return;
}

let derivada = [];

terminos.forEach(termino => {

if(termino.includes("x^")){

let partes = termino.split("x^");

let coef = partes[0];

if(coef === "" || coef === "+") coef = 1;
if(coef === "-") coef = -1;

coef = Number(coef);

let exp = Number(partes[1]);

let nuevoCoef = coef * exp;
let nuevoExp = exp - 1;

if(nuevoExp === 1){
derivada.push(`${nuevoCoef}x`);
}
else if(nuevoExp === 0){
derivada.push(`${nuevoCoef}`);
}
else{
derivada.push(`${nuevoCoef}x^${nuevoExp}`);
}

}
else if(termino.includes("x")){

let coef = termino.replace("x","");

if(coef === "" || coef === "+") coef = 1;
if(coef === "-") coef = -1;

derivada.push(`${coef}`);
}

});

let resultado = derivada.join(" + ");
resultado = resultado.replace(/\+\s-\s/g," - ");

if(resultado === ""){
resultado = "0";
}

document.getElementById("salida").innerHTML = resultado;
}

</script>

</body>
</html>
