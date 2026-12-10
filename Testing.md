## Plan de Pruebas

Documento que define el alcance, estrategia, criterios, recursos y planificación de las pruebas realizadas sobre la aplicación.

🔗 [Plan de Pruebas](https://docs.google.com/document/d/1Sx1JxTYxLNl0UWikUSU5I-gFjv-J5nbhMLdgn0IEaAA/edit)

## Casos de Prueba

Planilla que contiene los Test Cases definidos para los diferentes módulos de la aplicación, incluyendo resultados esperados, resultados obtenidos, estado y trazabilidad.

🔗 [Planilla de Casos de Prueba](https://docs.google.com/spreadsheets/d/1ThL-Q1wM4ifV8Wr1z39HGkoKhjw2C22TW_Ae3O3EucA/edit)

## Matriz de Trazabilidad

Planilla que relaciona las Historias de Usuario, las reglas de negocio, los casos de prueba y los códigos de automatización.

🔗 [Matriz de Trazabilidad](https://docs.google.com/spreadsheets/d/1x2zRlfbKQ0KQDzOXFp8TEz80rf1JRGd9d2wiTHXdgPo/edit)

## Evidencias de Pruebas

Carpeta que contiene las capturas y evidencias obtenidas durante la ejecución de los casos de prueba.

🔗 [Evidencias de Pruebas](https://drive.google.com/drive/folders/1sMcLqQ8lKAUZYIwi-iby0IHY6PofcSj7)
🔗 [Video de Pruebas](https://drive.google.com/drive/folders/1xAkfmIGRs6Xl_3tqClRKAqu1O1P09O1I?usp=sharing)

## Reporte de Bugs

Documento que contiene los defectos detectados durante la ejecución de las pruebas.

🔗 [Reporte de Bugs](https://docs.google.com/document/d/1EbIbH_TPUq5A2aZfJU_xWAEyOE21QM7bERcOlk8YvnA/edit)

## Tablero Kanban

Tablero utilizado para realizar el seguimiento de las Historias de Usuario, tareas y bugs durante el desarrollo y proceso de testing.

🔗 [Issues y Milestones - SmartBooking](https://github.com/ISPC-2026-proyecto-de-mesa-examinadoras/ISPC-2026-SmartBooking/milestones)

## Estrategia de automatización

Pirámide de pruebas de SmartBooking: pruebas unitarias en la base, pruebas de API en el medio y pruebas de interfaz en la parte superior.

| Capa | Herramientas | Cantidad de tests | Justificación |
|------|--------------|-------------------|---------------|
| Unitarias | JUnit 4 | 1 (ExampleUnitTest, el de ejemplo de Android Studio) | Validar la lógica y las validaciones de forma rápida y aislada. Falta agregar tests propios. |
| API | Postman + Newman | 89 solicitudes (107 validaciones) | Verificar los endpoints de la API REST (autenticación, reservas, usuarios y perfil), incluyendo casos negativos y de seguridad. |
| UI instrumentadas | Espresso | 8 tests | Verificar los flujos críticos de la app sobre el emulador o dispositivo. |

## Cómo ejecutar las pruebas

Pruebas unitarias (desde la raíz del repositorio):

```bash
./gradlew testDebugUnitTest
```

En Windows: `gradlew.bat testDebugUnitTest`

Pruebas instrumentadas (con emulador o dispositivo conectado):

```bash
./gradlew connectedDebugAndroidTest
```

En Windows: `gradlew.bat connectedDebugAndroidTest`

Colección de API con Newman (con el backend levantado en `http://127.0.0.1:8000`):

```bash
newman run SmartBooking_API_v2.postman_collection.json --env-var baseUrl=http://127.0.0.1:8000
```

Las pruebas instrumentadas necesitan el backend levantado y los usuarios de prueba creados (admin@smartbooking.test, phone.qa, ana.qa y bob.qa @smartbooking.test).

## Resultados y reportes

Resultados de la ejecución del 09/12/2026 sobre la versión que funciona (rama develop 6a78a1c más los cambios locales), en el emulador Pixel 5 con Android 13 (API 33) y el backend Django con MySQL:

| Área | Casos | PASS | FAIL | Otros |
|------|-------|------|------|-------|
| Pruebas manuales de la app (todas las pantallas) | 71 | 65 | 4 | 1 NOT RUN, 1 N/A |
| API con Newman | 89 | 87 | 2 | — |
| Unitarias (JUnit) + instrumentadas (Espresso) | 10 | 9 | 0 | 1 N/A (el backend no tiene tests) |
| Accesibilidad | 10 | 6 | 3 | 1 NOT RUN (recorrido TalkBack) |
| Ciberseguridad | 17 | 12 | 5 | — |
| **Total** | **197** | **179** | **14** | **4** |

* **Bugs abiertos:** 6 (BUG-02 a BUG-05, BUG-ACC-01 y BUG-ACC-02), en el Reporte de Bugs y en la hoja "Bugs encontrados" de la planilla.
* **AUT-API-43 y AUT-API-45:** quedan fuera de alcance por decisión de diseño. Las reuniones son visibles para todos los usuarios para que puedan inscribirse; editar y cancelar sigue siendo solo del dueño o del administrador.
* **Comparación con la prueba anterior (05/12/2026, develop/main):** la app no compilaba y la API daba 56 PASS / 15 FAIL / 4 BLOCKED. Esos 6 bugs están resueltos en la versión local, menos el cierre de sesión (sigue sin llamar a la API, BUG-02). Para que el repositorio quede igual, hay que subir los cambios locales.

## Pruebas Unitarias – JUnit

Se utiliza JUnit para las pruebas unitarias locales de la aplicación Android.

* **Herramientas utilizadas:** JUnit 4.
* **Pruebas implementadas:** 1 (ExampleUnitTest, 1/1 PASS el 09/12/2026).
* **Módulos evaluados:** ninguno propio todavía. Las validaciones se prueban con Espresso y con la colección de API.
* **Evidencias:** https://drive.google.com/drive/folders/1sMcLqQ8lKAUZYIwi-iby0IHY6PofcSj7

## Pruebas de API – Postman y Newman

Se utilizaron Postman y Newman para realizar pruebas de caja negra sobre la API REST de Django, verificando el funcionamiento de los endpoints, las respuestas HTTP, las validaciones de datos y el manejo de errores.

- **Herramientas utilizadas:** Postman y Newman.
- **Pruebas implementadas:** 89 solicitudes con 107 validaciones automatizadas (87 PASS / 2 FAIL el 09/12/2026).
- **Métodos HTTP evaluados:** GET, POST, PUT, PATCH y DELETE.
- **Módulos evaluados:** Autenticación (registro, login, refresh y logout), Perfil, Reservas, Inscripciones, Mensajes de la sala y Usuarios.
- **Escenarios evaluados:** consultas, altas, modificaciones, eliminaciones, validaciones de datos, recursos inexistentes, autenticación y autorización.
- **Evidencias:** https://drive.google.com/drive/folders/14OIh5sEYCi7nYyQ8ouiTIA-LtKVYszoq

## Pruebas instrumentadas – Espresso

Se utiliza Espresso para realizar pruebas automatizadas de interfaz de usuario sobre la aplicación móvil, verificando los flujos críticos, la navegación entre pantallas y la comunicación con el backend Django.

- **Herramientas utilizadas:** Espresso y AndroidJUnit4.
- **Pruebas implementadas:** 8 pruebas instrumentadas (una es la de ejemplo de Android Studio). Resultado del 09/12/2026: 8/8 PASS.
- **Módulos evaluados:** Login, Home según rol, Reservas, Gestión de usuarios y Sala.
- **Evidencias:** https://drive.google.com/drive/folders/1lwThuF9Mu9_di9wzqD8OFC7hGz_0X70R