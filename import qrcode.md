import qrcode   
  
enlace = input("Ingrese el enlace del código QR: ")  
  
link = qrcode.make(enlace)   
  
nombre_archivo = input("¿Qué nombre desea colocarle al QR CODE? ")  
  
link.save(nombre_archivo + ".png")  
  
print("El código QR fue guardado ya lo puede utilizar")  
