# Anotaciones
## Esfuerzos a Realizar
### Esfuerzos

- Fuerza en Z: Si todas las fuerzas son iguales, los momentos se cancelan y solo hay fuerza en Z.

<img width="200" height="200" alt="ChatGPT Image 30 sept 2025, 15_41_22" src="https://github.com/user-attachments/assets/104ff029-114d-4e7a-95bb-9f60885af6c5" />

- Momento en Z (yaw): Si 2 hélices de un mismo

- Momento en X (roll):

- Momento en Y (pitch):

### Motores
Hablaremos de la proporcionalidad entre cada motor y el esfuerzo que realiza. Para aplicar F_z deberemos aumentar cada motor. Para aplicar M_z, debemos aumentar los 2 motores que giran en sentido antihorario y disminuir los 2 motores que giran en sentido horario. Para aplicar M_x, debemos aumentar los 2 motores de la izquierda y disminuir los dos de la derecha. Para aplicar M_y, debemos aumentar los 2 motores traseros y disminuir los 2 motores delanteros.

- Motor Frontal Derecho: F_z + M_z - M_x - M_y
- Motor Frontal Izquierdo: F_z - M_z + M_x - M_y
- Motor Trasero Derecho: F_z - M_z - M_x + M_y
- Motor Trasero Izquierdo: F_z + M_z + M_x + M_y

