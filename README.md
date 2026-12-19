# 🌱 Mi Finca al Día

Un cuaderno de finca que se llena hablando. El agricultor le cuenta a un **bot de Telegram** lo que hizo, por texto
o con un audio. La IA ordena lo que dijo, él confirma, y un **panel web** le muestra qué le deja plata, qué le hace
perder y cuántos químicos usa.

> Prototipo de hackathon, 19 de diciembre de 2026. La finca de ejemplo, San José, es ficticia.

## Cómo funciona

```
Agricultor ──(texto o audio)──▶ Bot ──▶ IA ──▶ "¿Está bien así?" ──▶ Base de datos
                                                                          │
Teléfono ◀──────────────(panel web, cada 3 segundos)──────────────────────┘
```

1. La persona escribe o graba: *"Vendí cacao en 50 dólares"*.
2. La IA convierte la frase en datos: qué pasó, en qué cultivo o animal, cuánto y cuándo.
3. El bot muestra lo que entendió. **Nada se guarda como definitivo sin confirmación.**
4. El programa hace las cuentas. **La IA nunca calcula los balances.**

## Qué puede hacer

| Parte | Detalle |
| --- | --- |
| **Anotar** | Ventas, gastos, cosechas, vacunas, partos, tratamientos y trabajos de cacao, plátano y ganado. |
| **Entender audios** | Los pasa a texto y muestra lo que escuchó. |
| **Preguntar lo que falta** | Si falta un dato necesario, lo pide antes de guardar. |
| **No perder mensajes** | Si falla la IA o el internet del programa, quedan en una cola y se reintentan. |
| **Varias fincas** | Una persona puede registrar varias y cambiar entre ellas. |
| **Panel web** | Balance, cosechas, trabajos, plagas, próximas fechas y cuidado de la tierra. |

### Comandos del bot

| Comando | Para qué sirve |
| --- | --- |
| `/balance` | Cómo va la plata |
| `/cosecha` | Cuánto ha producido la finca |
| `/trabajos` | Qué trabajos se han hecho |
| `/anotaciones` | Corregir o borrar una anotación |
| `/panel` | Enlace para ver el cuaderno en la web |
| `/finca` | Datos de la finca |
| `/fincas` | Cambiar de finca o agregar otra |
| `/registro` | Corregir los datos de la finca |

También se puede escribir normal: *"quiero ver mis datos"*.

## Cómo encenderlo

Necesitas un **JDK de Java 21** o más nuevo e internet. Maven ya viene incluido.

**1. Descarga el proyecto**

```powershell
git clone https://github.com/jenner2004/mi_finca_web_bot
```

```powershell
cd mi_finca_web_bot
```

**2. Pon tus claves**

```powershell
Copy-Item secretos.properties.ejemplo secretos.properties
```

Abre `secretos.properties` y completa:

| Clave | De dónde sale |
| --- | --- |
| `app.telegram.token` | [@BotFather](https://t.me/BotFather) en Telegram |
| `app.groq.clave` | [console.groq.com/keys](https://console.groq.com/keys) |
| `app.panel-url` | Opcional: dirección `https` pública del panel, sin barra al final |

Sin claves, el bot queda apagado, pero el panel de ejemplo funciona.

**3. Enciéndelo**

```powershell
.\mvnw.cmd spring-boot:run
```

En Mac o Linux: `./mvnw spring-boot:run`.

**4. Pruébalo**

- Panel de ejemplo: <http://localhost:8090/?finca=sanjose-7k2m>. Debe decir **Gana $148**.
- Bot: búscalo en Telegram y escribe `/start`.

Usa cada token en una sola computadora a la vez. Si `app.panel-url` está vacío, el enlace que da el bot solo abre en
teléfonos conectados al mismo wifi que la computadora.

### Pruebas automáticas

```powershell
.\mvnw.cmd test
```

## Seguridad y privacidad

- Se pide permiso antes de guardar la cédula. Se revisa que sea un número ecuatoriano válido y que no esté repetido.
- La cédula no se envía a la IA ni llega al panel. El bot intenta borrar del chat el mensaje que la trae.
- El enlace del panel sirve **una sola vez** y vence en **20 minutos**. Después queda una sesión de 7 días o hasta
  tocar Salir.
- Cada persona ve solo sus fincas. La de ejemplo es pública.
- Los textos y audios de las anotaciones se envían a Groq para entenderlos.
- `secretos.properties` y la carpeta `data/` no se suben a GitHub.

**Antes de usarlo con datos reales falta:** cifrar la cédula en la base, agregar un PIN, publicar el panel con `https`
y comprobar que la cédula sea de quien la escribe. Hoy solo se valida el número.

## Tecnología

- Java 21, Spring Boot 4.2.1 y Maven
- Base de datos H2, guardada en `data/`
- API de bots de Telegram
- Groq: `openai/gpt-oss-120b` para entender el texto y `whisper-large-v3-turbo` para los audios
- Panel en HTML, CSS y JavaScript, sin frameworks

### Dónde está cada cosa

```
src/main/java/com/hackaton/finca/
├── BotPoller, BotServicio       Reciben los mensajes y manejan la conversación
├── TelegramCliente, GroqCliente Conexión con Telegram y con la IA
├── FincaServicio, Cedula        Registro, cédula y varias fincas
├── AccesoServicio               Enlaces de un solo uso y sesiones
├── BalanceServicio, Labores     Cuentas y lista de trabajos del campo
└── PanelController              Datos para el panel web
src/main/resources/static/       Panel web
src/test/java/                   Pruebas automáticas
```

### Tablas

| Tabla | Qué guarda |
| --- | --- |
| `usuario` | Persona, cédula, finca que está usando y paso del registro |
| `finca` | Nombre, dueño, hectáreas y qué produce |
| `registro` | Cada anotación |
| `entrada` | Mensajes que esperan ser procesados |
| `acceso` | Enlaces y sesiones del panel |

## Equipo

- **Bot, IA, voz, registro y base de datos:** [jenner2004](https://github.com/jenner2004)
- **Panel web:** [jesusvalenciaalcivar-ml](https://github.com/jesusvalenciaalcivar-ml), a partir de
  [su repositorio](https://github.com/jesusvalenciaalcivar-ml/Hackathon---MiFinca)
