# SenseLink

> **Conectamos palabras, rompemos barreras.**

SenseLink es un proyecto tecnológico orientado a mejorar la comunicación y la accesibilidad para personas con discapacidad auditiva, visual y del habla.

El sistema integra una aplicación web, un guante inteligente denominado **LESSA**, una base de datos en **PostgreSQL** y diferentes tecnologías de desarrollo web y hardware.

La finalidad de SenseLink es utilizar la tecnología como una herramienta de apoyo para reducir las barreras de comunicación y ofrecer una experiencia accesible, sencilla y funcional.

---

## Sobre SenseLink

SenseLink nace como una propuesta de accesibilidad que combina software, hardware y bases de datos dentro de una misma plataforma.

El proyecto permite gestionar usuarios, utilizar herramientas de comunicación y conectar dispositivos externos diseñados para facilitar la interacción entre personas con diferentes necesidades de comunicación.

Actualmente, uno de los componentes principales del proyecto es **LESSA**, un guante capaz de detectar posiciones realizadas con la mano mediante sensores flex y transmitir esta información de forma inalámbrica para que posteriormente pueda ser interpretada por la aplicación web.

---

# LESSA

## ¿Qué es LESSA?

**LESSA** es el guante inteligente desarrollado como parte del ecosistema SenseLink.

El guante utiliza sensores flex instalados en los dedos para detectar diferentes niveles de flexión de la mano.

Cada sensor genera valores que pueden ser procesados por el sistema para identificar determinadas posiciones realizadas por el usuario.

El objetivo es que estas posiciones puedan convertirse en letras y posteriormente formar palabras que sean mostradas dentro de la aplicación SenseLink.

---

## Funcionamiento general

El funcionamiento del sistema sigue aproximadamente este proceso:

**Usuario realiza una seña**

↓

**Sensores flex detectan la posición de los dedos**

↓

**Microcontrolador procesa las lecturas**

↓

**Los datos son enviados mediante Bluetooth**

↓

**SenseLink recibe la información**

↓

**El sistema identifica la letra**

↓

**Las letras forman palabras**

↓

**La palabra se muestra al usuario**

↓

**La información puede almacenarse en PostgreSQL**

---

# Sensores del guante

LESSA utiliza actualmente **cinco sensores flex**, uno para cada dedo.

| Dedo | Entrada |
|---|---|
| Pulgar | A0 |
| Índice | A1 |
| Medio | A2 |
| Anular | A3 |
| Meñique | A4 |

Las diferentes combinaciones de valores obtenidas por estos sensores permiten establecer patrones para reconocer posiciones de la mano.

---

# Comunicación Bluetooth

El guante LESSA utiliza comunicación inalámbrica mediante **Bluetooth Low Energy (BLE)**.

La aplicación web utiliza la **Web Bluetooth API** para establecer comunicación con el dispositivo.

Esto permite que la información generada por el guante pueda llegar directamente a la aplicación sin necesidad de utilizar cables durante su funcionamiento.

---

# Aplicación web

SenseLink cuenta con una aplicación web desarrollada principalmente utilizando:

- HTML
- CSS
- TypeScript
- Vite
- Node.js
- Express

La interfaz está diseñada para proporcionar una experiencia sencilla y accesible.

Entre sus diferentes módulos se encuentran:

- Página de inicio
- Selección de tipo de cuenta
- Registro de usuarios
- Inicio de sesión
- Acceso como invitado
- Chat
- Funciones de accesibilidad
- Integración con LESSA
- Sistema Braille

---

# Registro de usuarios

SenseLink permite crear cuentas mediante un formulario dividido en diferentes etapas.

Durante el registro pueden almacenarse datos como:

- Nombres
- Apellidos
- Correo electrónico
- Número de contacto
- Contraseña
- Fecha de nacimiento
- Edad
- Tipo de cuenta
- Información relacionada con discapacidad, cuando corresponda

Antes de completar el registro, el sistema muestra un resumen para que el usuario pueda revisar la información ingresada.

Las contraseñas no se almacenan directamente como texto, sino mediante un sistema de protección basado en hash.

---

# Base de datos

SenseLink utiliza **PostgreSQL** como sistema gestor de base de datos.

La conexión entre la aplicación y PostgreSQL se realiza mediante un backend desarrollado con **Node.js, Express y TypeScript**.

La base de datos permite almacenar información necesaria para el funcionamiento y seguimiento del sistema.

Entre la información administrada se encuentra:

### Usuarios

Almacena los datos correspondientes a las cuentas registradas dentro de SenseLink.

### Braille

Contiene información utilizada por el sistema para trabajar con caracteres y representaciones Braille.

### LESSA / Guante

El sistema también contempla el almacenamiento de información relacionada con las pruebas y detecciones realizadas utilizando el guante LESSA.

Esto permite conservar un registro de las letras o palabras detectadas durante su utilización.

---

# API de SenseLink

El backend proporciona diferentes rutas para comunicar la aplicación web con PostgreSQL.

Algunas de las rutas utilizadas son:

```text
GET  /api/salud
GET  /api/braille
POST /api/usuarios
POST /api/login
POST /api/lessa
