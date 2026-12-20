# Guia Busqueda OSINT: qué hace cada comando, cómo y por qué

20 de diciembre de 2026

## Índice

1. [Parametros_iniciales](#1-parametros_iniciales)
2. [Como_escribir_hallazgo](#2-como-escribir-hallazgo)

Cómo pegar lo que hallas (paso a paso)

## 1. Parametros_iniciales

Los siguientes son los datos publicos para busar en una organizacion. 

### 1.1 Identificadores de perfil

Son los datos que permiten identificar y corroborar el perfil de una persona.
```bash
Datos de quien es como :
Nombre, alias, urls, idioma, zona horaria

```
### 1.2 Huella y Presencia

Es la informacion sobre cuentas que tengan en las diferentes plataformas, redes sociales, etc. Y como las usa.

```bash
Dónde tiene cuentas y cómo las usa (FB/IG/X/LinkedIn, activo/inactivo, fechas, horarios) 
```
### 1.3 Atributos técnicos

Son datos tecnicos que aparecen visibles, correo de soporte, ayuda, contaduria, etc..

```bash
Cosas “técnicas” (correo visible, dominios, EXIF, Linktree/Telegram) → 5) 
```
### 1.4 Red y Relaciones

Con quien se relaciona el objetivo, seguidores, relevantes, grupos. Y su posible red de contacto.

```bash
Con quién se relaciona (seguidores/seguidos relevantes, grupos, menciones, hashtags) → 6)
```
### 1.5 Contenido y Narrativa

Aqui no es algo unico, vemos la combinacion de, que temas se publican, el tono de como lo hace, unido a la forma si es de forma autentica o natural o si utilizo
IA para elaborarlo y tecnigas de ingeneria social para atraer, captar y mantener seguidores.

```bash
Qué publica (temas, tono) + señales de autenticidad/IA + posibles ganchos de ingeniería social → 7) 
```
### 1.6 Rastros geográficos y temporales (y allí armas la línea de tiempo).

Aqui podemos armar una linea de tiempo, cuando, donde, la hora, el tipo de evento y que relacion tiene con el objetivo.

```bash
Dónde/cuándo (pistas de lugar, eventos, fechas clave, cambios de foto/alias) → 8
```

### 1.7 Verificación y confiabilidad (marca Alto/Medio/Bajo y cita las evidencias por ID).

Aqui se realizan pruebas pasivas que no lleguen a ser un ataque al objetivo y esto se pueda volver en algo perjudical para este.


```bash
Pruebas que confirman algo (fuente A + fuente B) y qué tan seguro estás → 9)
```

### 1.8  Evaluación de riesgos.

Aqui vemos el perfil como afecta a quien o los riesgos que tenga asociado, que puede ser desde divulgacion de datos comprometedores
o que pueden significar un riesgo al objetivo. 

```bash
Impacto del perfil (a quién podría afectar / riesgos) → 10) Evaluación de riesgos.
```

### 1.9 Hallazgos clave.

Se revisa y aisla los detalles importante de la exploracion, lo que se cree reelevante y sirve para la organizacion.

```bash
Lo más importante en bullets → 11) 
```

### 1.10  Recomendaciones.

A partit de la informacion, datos u hallasgos recolectados se determina como mitigar riesgos.

```bash
Qué hacer a partir de esto → 12)
```
 
### 1.9 Anexos.

Se aneza los hallasgos importantes, y justifiquen estar, como capturas, estados o informacion relevante. 

```bash
Capturas, enlaces, consultas, hashes → 13) 
```

---

## 2. Como_escribir_hallazgo

### 2.1 Paso 1
Cada evidencia que encuentres = crea un ID en anexos: E01, E02… con URL + fecha/hora + nota breve.
 
## 2.2 Paso 2
En la sección correspondiente, resume y cita el ID.
```bash
Ej.: en 4) Huella: “Tiene LinkedIn activo desde 2021 (E03) y menciones en prensa local en 2022 (E07, E09).”
``` 

### En 9) Verificación, juntás las piezas:

```bash
“Cargo: confirmado por comunicado oficial (E12) + perfil institucional (E15). Confianza: Alta.”
Mini-ejemplo (relleno realista)
``` 

## 2.3 Paso 3 : Identificacion
```bash
“Nombre: Wilson Arturo Prieto. Perfil institucional (E01). LinkedIn: /in/waprieto (E03).”
``` 

## 2.4 Paso 4 : Identificadores 

```bash
3) Identificadores: “Nombre: Wilson Arturo Prieto. Perfil institucional (E01). LinkedIn: /in/waprieto (E03).”
``` 

## 2.5 Paso 5 : Huella 

```bash
“LinkedIn activo (E03), Facebook casi sin actividad pública (E04), notas de prensa 2022–2024 (E07, E09).”
``` 

## 2.5 Paso 5 :  Línea de tiempo:

```bash
2022-05-18 — Mención en comunicado de Armada (E07).
2023-11-02 — Participa en ceremonia X (E09).
``` 
## 2.5 Paso 5 : Verificacion
```bash
“Identidad real: evidencia cruzada E01+E07 (Alta). Cargo: E07+E15 (Alta). Foto coherente 2022–2024: E03+E09 (Media).”
``` 

### nota
Puedes generar una tabla de Anexos en blanco :
(con columnas: ID | Fecha/Hora | URL | Qué muestra | Sección destino | Hash/Notas) para que solo pegues ahí cada hallazgo y luego lo referencies en el informe.

