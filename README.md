# conexion_api
#Configuracion del entorno virtual en VS Code
#Primero se crea en el disco C: una carpeta llamada "gemini_api"
## Al entrar creamos una carpeta llamada "prueba_entorno.py", donde verificaremos si el entorno virtual esta activo. Para ello debemos hacer lo siguiente: 
  - Se debe ingresar al Visual Studio Code
  - Se selecciona la carpeta creada "gemini-api"
  - Se abre una ventana de comandos con ctrl+ñ
  - En la terminal ponemos el siguiente comando: "python -m venv env" ---> Este comando nos permite crear una carpeta dentro del proyecto, donde se guardaran los paquetes que instalemos.
  - Se activa el entorno por medio del comando ".\env\Scripts\Activate"
  - Para que se reconozaca el entorno debemos seguir los siguientes pasos:
    1. Presionar Ctrl + Shift + P para abrir la paleta de comandos
    2. Escribe "Python: Select Interpreter".
    3. Selecciona la opción que apunta a tu carpeta del entorno virtual (debería decir algo como ./venv/Scripts/python.exe ).

  # Instalación de librería: "pip install requests"
# Crear un archivo llamado prueba_entorno.py en la carpeta gemini-api y pega el siguiente código

import requests
import sys
import os
def verificar_configuracion():
print("--- Verificación de Entorno Virtual ---")

if hasattr(sys, 'real_prefix') or (sys.base_prefix != sys.prefix):
 print("✅ Estado: Entorno Virtual ACTIVO.")
else:
 print("❌ Estado: Entorno Virtual NO detectado. Por favor, actívalo.")

print(f"📍 Ruta de Python: {sys.executable}")

try:
 response = requests.get("<https://www.google.com>")
 if response.status_code == 200:
 print("🌐 Conexión a internet: OK (Google es alcanzable).")
except Exception as e:
 print(f"⚠️ Error de conexión: {e}")
if name == "main":
verificar_configuracion()

Para saber si esta corriendo correctamente debemos ver el siguiente mensaje:
<img width="729" height="121" alt="image" src="https://github.com/user-attachments/assets/f02a8ec3-a9eb-455b-8d19-9c40ca344325" />

# Aqui observamos una aplicacion de como responde gemini
<img width="1588" height="983" alt="image" src="https://github.com/user-attachments/assets/57232e9c-14b0-4de6-8f65-07278d97be4b" />
