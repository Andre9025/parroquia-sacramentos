Fase 0: Preparar el entorno

Resultado: todo instalado y funcionando.

Confirmar que Oracle y SQL Developer conectan.
Instalar Git y crear tu cuenta de GitHub.
Crear el repositorio parroquia-sacramentos con su README.
Instalar LM Studio y descargar un modelo pequeño (tu respaldo para cuando viajes).
Fase 1: Entender el problema

Resultado: docs/requisitos.md

Hablar con la secretaria y ver un libro de bautizos o una fe de bautizo real.
Anotar qué datos se registran y qué documentos se emiten.
Escribir de 10 a 15 requisitos ("El sistema debe permitir...").
Fase 2: Modelado de datos

Resultado: docs/diagrama-er.png y docs/modelo-relacional.md

Identificar entidades: persona, sacramento, libro, ministro, etc.
Dibujar el diagrama entidad-relación.
Pasarlo a modelo relacional y revisar la normalización (hasta 3FN).
Definir claves primarias, foráneas y restricciones.
Fase 3: Construir la base en Oracle

Resultado: carpeta sql/ con 01_esquema.sql, 02_datos_prueba.sql

Crear tu usuario y esquema PARROQUIA.
Escribir los CREATE TABLE con sus restricciones (PRIMARY KEY, FOREIGN KEY, NOT NULL, UNIQUE, CHECK).
Crear secuencias para los identificadores.
Cargar datos de prueba (ficticios, nunca datos reales de feligreses).
Fase 4: Consultas y lógica

Resultado: 03_consultas.sql, 04_vistas.sql

Consultas con JOIN, GROUP BY y filtros.
Una vista que genere la fe de bautizo.
Procedimientos o disparadores para reglas como "no repetir un sacramento".
Índices donde tengan sentido.
Fase 5: Gestión y seguridad

Resultado: 05_usuarios_roles.sql, docs/respaldo.md

Roles y permisos (secretaria, párroco, solo lectura).
Respaldo y restauración de la base.
Fase 6: Interfaz (opcional)

Resultado: carpeta app/
Una aplicación sencilla que use tu base de datos. Esta fase queda para el final, porque lo que más pesa en tu portafolio es lo de las fases 2 a 5.

Fase 7: Presentación

Resultado: README final con capturas, diagrama y cómo ejecutar todo.
