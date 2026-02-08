<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Juego de Adivinanza - Joaquín</title>
  <script defer src="https://pyscript.net/releases/2024.7.1/core.js"></script>
  <link rel="stylesheet" href="https://pyscript.net/releases/2024.7.1/core.css" />
  <style>
    body { font-family: Arial, sans-serif; max-width: 600px; margin: 20px auto; padding: 20px; }
    #output { border: 1px solid #ccc; padding: 15px; min-height: 200px; background: #f9f9f9; margin-top: 10px; }
    py-inputbox { width: 100%; margin: 10px 0; }
    button { margin-top: 10px; padding: 10px 20px; }
  </style>
</head>
<body>

  <h1>¡Juego de Adivinanza!</h1>

  <py-script>
import random
import js

output = js.document.getElementById("output")
output.innerHTML = ""

def print_to_page(*args, sep=" ", end="\n"):
    text = sep.join(map(str, args)) + end
    output.innerHTML += text.replace("\n", "<br>")

def input_to_page(prompt=""):
    # Esto es una aproximación simple (PyScript no tiene input nativo fácil)
    output.innerHTML += prompt + "<br>"
    # Nota: para input real, necesitarías más código o usar py-inputbox
    # Por simplicidad usamos alert temporal
    respuesta = js.prompt(prompt)
    return respuesta

print_to_page("¡Hola! Ingresa tu nombre")
nombre = input_to_page("Tu nombre: ")

print_to_page(f"Mucho gusto {nombre}")

print_to_page("¿Cuántos años tienes?")
edad_txt = input_to_page("Tu edad: ")

try:
    edad = int(edad_txt)
except:
    print_to_page("Por favor escribe solo números en la edad")
    edad = 0

if edad < 18:
    print_to_page(f"¡Bienvenido {nombre}! Te tengo un reto 🔥")
    print_to_page("Intenta adivinar el número del 1 al 30")

    secreto = random.randint(1, 30)
    intentos = 0

    while True:
        intento_txt = input_to_page("Adivina un número del 1 al 30: ")
        try:
            intento_num = int(intento_txt)
        except:
            print_to_page("Eso no es un número válido, intenta otra vez 😅")
            continue
        
        intentos += 1
        
        if intento_num == secreto:
            print_to_page(f"¡GANASTE {nombre}! 🎉 En {intentos} intentos")
            if intentos < 5:
                print_to_page("¡Bien hecho! Pasaste al siguiente nivel 🔥")
            elif intentos > 25:
                print_to_page("Bruh... ¿estás seguro que viste los números? 😅")
            else:
                print_to_page("Intenta de nuevo en la próxima ronda 😉")
            break
        
        elif intento_num < secreto:
            print_to_page(f"{intento_num} es muy bajo... ¡sube un poco! ⬆️")
        
        else:
            print_to_page(f"{intento_num} es muy alto... ¡baja un poco! ⬇️")
else:
    print_to_page("Este reto es solo para menores de 18 😉")
  </py-script>

  <div id="output"></div>

</body>
</html>
