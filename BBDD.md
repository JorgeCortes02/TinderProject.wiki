# Esquema BBDD

<img width="804" alt="Captura de pantalla 2025-01-16 a las 15 35 59" src="https://github.com/user-attachments/assets/4fae5927-d50a-4254-8943-276ca4f2d9d9" />

---

## Nuevo Usuario

Cada vez que un usuario se registra en nuestra aplicación, el rango de distancia y de edad se encuentran por defecto:

- Distancia Máxima: 200km.
- Rango de edad: 18 - 99 años.

Esta decisión no solo ha sido tomada para mejorar la experiencia del usuario en cuanto a más variedad de resultados, sino que nos ayuda a la hora de realizar estudios para afinar las funcionalidades existentes y poder establecer valores predeterminados en base a la información recogida.

---

## Eventos

En nuestra base de datos hemos implementado dos eventos, encargados de mantener la información de nuestros usuarios lo más actualizada posible. 

Uno de estos actualiza la edad del usuario cada 24 horas, para contemplar el cumpleaños de este:

```
CREATE EVENT daily_age_update
ON SCHEDULE EVERY 1 DAY
STARTS CURRENT_TIMESTAMP  -- This will set the event start time to the current time
DO
  UPDATE User
  SET UserAge = TIMESTAMPDIFF(YEAR, BirthDate, CURDATE());
```

Por otra parte, el segundo evento mostrado más abajo elimina a todos aquellos usuarios que no hayan verificado su cuenta en un plazo de 48 horas:

```
CREATE EVENT delete_unverified_users
ON SCHEDULE EVERY 48 HOUR
STARTS CURRENT_TIMESTAMP
DO
  DELETE FROM User
  WHERE LoginAllowed = 0;
```