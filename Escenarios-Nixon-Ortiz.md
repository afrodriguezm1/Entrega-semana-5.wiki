|Id prueba | Funcionalidad | Descripción | Generación |
|----|---|---|---|
| 001 | Iniciar Sesion | No debe inciar sesión, campos vacios | a-priori |
| 002 | Iniciar Sesion | No debe inciar sesión, correo no valido (correo generado con faker) y password no valido (string generado con faker) | Pseudo-aleatorio |
| 003 | Iniciar Sesion | No debe inciar sesión, correo valido y password no valido (string de 2 caracteres generado con faker) | Pseudo-aleatorio |
| 004 | Iniciar Sesion | No debe inciar sesión, correo valido y password vacio | Pseudo-aleatorio |
| 005 | Iniciar Sesion | Debe inciar sesión, campos validos | A-priori |
| 006 | Crear administrador | Debe crear admin, campos validos | A-priori |
| 007 | Crear administrador | No debe crear admin, correo no valido (string generado con faker), password no valido (string generado con faker) y nombre del sitio (string generado con faker) | Aleatorio |
| 008 | Crear administrador | No debe crear admin, correo vacio, password no valido (string generado con faker) y nombre del sitio (string generado con faker) | Aleatorio |
| 009 | Crear administrador | No debe crear admin, correo no valido (string generado con faker), password vacio y nombre del sitio (string generado con faker) | Aleatorio |
| 010 | Crear administrador | No debe crear admin, correo no valido (string generado con faker) y password no valido (string generado con faker) y nombre del sitio vacio | Aleatorio |
| 011 | Crear staff | No debe crear staff, campos vacios | A-priori |
| 012 | Crear staff | No debe crear staff, correo no valido (string generado con faker) y rol valido | A-priori |
| 013 | Crear staff | No debe crear staff, correo no valido (string generado con faker) y rol valido no (string generado con faker) | aleatorio |
| 014 | Crear staff | No debe crear staff, correo valido (correo generado con faker) y rol valido no (string generado con faker) | pseudo - aleatorio |
| 015 | Crear staff | No debe crear staff, correo valido (correo generado con faker) y rol valido |  pseudo - aleatorio |
| 016 | Crear staff | No debe crear staff, correo valido (correo ya registrado) y rol valido | A-priori |
| 017 | Crear staff | Debe crear staff, correo valido (correo generado con faker) y rol valido | pseudo - aleatorio |
| 018 | Crear post | Debe crear post, titulo corto(string aleatorio generado con faker) y contenido corto (generado con faker) |  aleatorio |
| 019 | Crear post | No Debe crear post, titulo largo (string aleatorio generado con faker) que supera los 255 caracteres de longitud y contenido largo (generado con faker) |  aleatorio |
| 020 | Crear post | Debe crear post, titulo vacio y contenido largo (generado con faker)| pseudo - aleatorio |
| 021 | Crear post |  Debe crear post, titulo con link(generado por faker) y contenido con link de una imagen (generado con faker) y contenido largo | aleatorio |
| 022 | Crear page| Debe crear page, titulo corto(string aleatorio generado con faker) y contenido corto (generado con faker) |  aleatorio |
| 023 | Crear page| No Debe crear page, titulo largo (string aleatorio generado con faker) que supera los 255 caracteres de longitud y contenido largo (generado con faker) |  aleatorio |
| 024 | Crear page| No Debe crear page, titulo (string aleatorio generado con faker) que no supera los 255 caracteres de longitud y contenido vacio |  aleatorio |
| 025 | Crear page| Debe crear page, titulo vacio y contenido largo (generado con faker)| pseudo - aleatorio |
| 026 | Crear page|  Debe crear page, titulo con link(generado por faker) y contenido con link de una imagen (generado con faker) y contenido largo | aleatorio |
