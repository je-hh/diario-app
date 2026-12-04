# Diario de rendimiento

Aplicación web instalable (PWA) para el registro diario de entrenamiento. No contiene datos personales:
los datos se guardan en un repositorio privado aparte mediante la API de GitHub, con una clave que
vive solo en el navegador de cada dispositivo.

Estructura del repositorio de datos:
- `data/AAAA-MM.json`: registros de mañana, noche y sesiones (los escribe la aplicación).
- `coros/AAAA-MM.json`: sueño, variabilidad del pulso, pulso en reposo y sesiones de COROS (los escribe Claude).
