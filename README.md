# Luis-David-Forero-aportes
import random
import string

codigo = ''.join(random.choices(string.ascii_uppercase + string.digits, k=10))
print("Código generado:", codigo)
