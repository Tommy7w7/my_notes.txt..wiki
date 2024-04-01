Welcome to the my_notes.txt. wiki!
# Escritura de Archivo de Texto
with open('my_notes.txt', 'w') as file:
    file.write("Mis notas personales:\n")
    file.write("1. Recordar comprar leche en el supermercado.\n")
    file.write("2. Llamar a mamá para felicitarla por su cumpleaños.\n")
    file.write("3. Preparar la presentación para la reunión de mañana.\n")

# Lectura de Archivo de Texto
with open('my_notes.txt', 'r') as file:
    lines = file.readlines()
    for line in lines:
        print(line.strip())

# Cierre de Archivo
# No es necesario cerrar explícitamente el archivo cuando se utiliza el contexto "with",
# ya que se cerrará automáticamente al salir del bloque "with".
