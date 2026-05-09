[contraseña.py](https://github.com/user-attachments/files/27556297/contrasena.py)
import random
import string

def generar_contraseña(longitud=16):
    mayusculas = string.ascii_uppercase
    minusculas = string.ascii_lowercase
    numeros = string.digits
    simbolos = "!@#$%^&*()-_=+[]{}"

    contraseña = [
        random.choice(mayusculas),
        random.choice(minusculas),
        random.choice(numeros),
        random.choice(simbolos)
    ]

    todos = mayusculas + minusculas + numeros + simbolos

    for _ in range(longitud - 4):
        contraseña.append(random.choice(todos))

    random.shuffle(contraseña)

    return "".join(contraseña)

print("Contraseña segura:")
print(generar_contraseña())
