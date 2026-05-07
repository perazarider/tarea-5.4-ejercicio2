# tarea-5.4-ejercicio2


import numpy as np
import matplotlib.pyplot as plt

# Datos experimentales (Posición vs Temperatura)
x = np.array([0, 2, 4, 6, 8])   # Posición (cm)
y = np.array([100, 92, 85, 78, 71])  # Temperatura (°C)

# Ajuste lineal
coef = np.polyfit(x, y, 1)  # pendiente y intercepto
b, a = coef[0], coef[1]     # b = pendiente, a = intercepto

print(f"Modelo: y = {a:.2f} + {b:.2f}x")

# Estimación en x = 5 cm
x_eval = 5
y_eval = a + b*x_eval
print(f"Temperatura estimada en x = {x_eval} cm: {y_eval:.2f} °C")

# Gráfica
plt.figure(figsize=(8,5))
plt.scatter(x, y, color="red", label="Datos originales")
plt.plot(x, a + b*x, color="blue", label=f"Recta de ajuste: y={a:.2f}+{b:.2f}x")
plt.scatter(x_eval, y_eval, color="green", marker="x", s=100, label=f"Estimación en {x_eval} cm")
plt.xlabel("Posición (cm)")
plt.ylabel("Temperatura (°C)")
plt.title("Regresión lineal - Transferencia de calor")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.savefig("transferencia_calor_regresion.png")
plt.show()
