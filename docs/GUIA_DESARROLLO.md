# Bitácora de Desarrollo — RPS Web (Piedra, Papel o Tijera)

Esta es la bitácora de cómo construimos RPS Web, contada en el orden en que tomamos cada decisión: primero preparamos el terreno, luego levantamos el dominio del juego, después el servidor, las vistas, el cliente, y así hasta cerrar con el despliegue, la seguridad y las lecciones que nos deja el camino — incluida la migración a la última versión de Go que hacemos más adelante, ya con el proyecto en marcha.

No es solo un registro de "qué hacemos": cada vez que se nos cruza un concepto nuevo de Go lo dejamos anotado así:

> 📘 **Concepto de Go:** explicación del concepto, aislada del código concreto, para que la puedas reutilizar en cualquier otro programa.

Y cuando nos topamos con un error real (o con una decisión de diseño discutible), también queda anotado, porque es parte de cómo aprendemos a construir esto:

> ⚠️ **Nota de la bitácora:** un error que cometemos, una trampa en la que caemos, o una decisión que vale la pena repensar.

## Índice

- [Entrada 1. Por qué arrancamos este proyecto](#entrada-1-por-qué-arrancamos-este-proyecto)
- [Entrada 2. El stack que elegimos](#entrada-2-el-stack-que-elegimos)
- [Entrada 3. Cómo diseñamos la arquitectura](#entrada-3-cómo-diseñamos-la-arquitectura)
  - [3.1 El diagrama con el que terminamos](#31-el-diagrama-con-el-que-terminamos)
  - [3.2 Las capas que separamos](#32-las-capas-que-separamos)
  - [3.3 El flujo de una petición, de punta a punta](#33-el-flujo-de-una-petición-de-punta-a-punta)
  - [3.4 La máquina de estados que quedó armada](#34-la-máquina-de-estados-que-quedó-armada)
- [Entrada 4. Así fue creciendo la carpeta del proyecto](#entrada-4-así-fue-creciendo-la-carpeta-del-proyecto)
- [Entrada 5. La construcción, paso a paso](#entrada-5-la-construcción-paso-a-paso)
  - [5.1 Primero, arrancamos el módulo](#51-primero-arrancamos-el-módulo)
  - [5.2 Luego, escribimos el dominio del juego](#52-luego-escribimos-el-dominio-del-juego)
  - [5.3 Después, le pusimos una prueba (a medias)](#53-después-le-pusimos-una-prueba-a-medias)
  - [5.4 A continuación, levantamos el servidor HTTP](#54-a-continuación-levantamos-el-servidor-http)
  - [5.5 Diseñamos las plantillas](#55-diseñamos-las-plantillas)
  - [5.6 Construimos el cliente](#56-construimos-el-cliente)
  - [5.7 Conectamos todo en `main.go`](#57-conectamos-todo-en-maingo)
  - [5.8 Configuramos la recarga en caliente](#58-configuramos-la-recarga-en-caliente)
  - [5.9 Y, mucho después, migramos a Go 1.26.4](#59-y-mucho-después-migramos-a-go-1264)
- [Entrada 6. Cómo levantar el proyecto hoy](#entrada-6-cómo-levantar-el-proyecto-hoy)
- [Entrada 7. Los patrones que aplicamos (y los que dejamos pendientes)](#entrada-7-los-patrones-que-aplicamos-y-los-que-dejamos-pendientes)
- [Entrada 8. Buenas prácticas: balance hasta ahora](#entrada-8-buenas-prácticas-balance-hasta-ahora)
- [Entrada 9. Seguridad: lo que cuidamos y lo que falta](#entrada-9-seguridad-lo-que-cuidamos-y-lo-que-falta)
- [Entrada 10. Testing: dónde quedamos parados](#entrada-10-testing-dónde-quedamos-parados)
- [Entrada 11. Lo que anotamos para más adelante (roadmap)](#entrada-11-lo-que-anotamos-para-más-adelante-roadmap)
- [Entrada 12. Referencias que fuimos consultando](#entrada-12-referencias-que-fuimos-consultando)

---

## Entrada 1. Por qué arrancamos este proyecto

Nos proponemos construir un juego de Piedra, Papel o Tijera que sirva páginas HTML renderizadas en el servidor y exponga un único endpoint JSON (`/play`) para que el JavaScript del cliente pueda jugar cada ronda sin recargar la página. Decidimos desde el primer día que no vamos a usar base de datos ni sesiones: el estado vive en memoria, en variables de paquete, mientras el proceso está corriendo — una simplificación deliberada para no distraernos del objetivo principal, que es practicar Go.

El resultado termina siendo un programa pequeño (menos de 200 líneas de Go en total), pero en el camino nos topamos con casi todos los conceptos que hacen falta para escribir un backend HTTP en Go: paquetes, structs, slices, control de flujo, manejo de errores, el paquete `net/http`, plantillas HTML, JSON, y — muy importante — un par de errores reales de concurrencia y de manejo de respuestas HTTP que primero cometemos, después detectamos, y finalmente corregimos. Esta bitácora los deja anotados a propósito, porque son la parte más instructiva de todo el proceso.

## Entrada 2. El stack que elegimos

Antes de escribir una sola línea, nos sentamos a decidir con qué vamos a construir esto:

| Capa | Tecnología | Notas |
|---|---|---|
| Lenguaje | Go 1.26.4 | `go.mod` declara `go 1.26.4`; arrancamos en Go 1.20 y migramos más adelante (ver [5.9](#59-y-mucho-después-migramos-a-go-1264)) |
| Enrutador HTTP | [gorilla/mux](https://github.com/gorilla/mux) v1.8.0 | única dependencia externa |
| Renderizado de vistas | `html/template` (stdlib) | escapado automático de HTML |
| Frontend | HTML + Bootstrap 5 (CDN) + JavaScript vanilla | sin build step, sin framework SPA |
| Comunicación cliente-servidor | `fetch` a un endpoint JSON (`/play`) | resto de la navegación es SSR clásico |
| Archivos estáticos | `net/http.FileServer` | sirve `static/` bajo el prefijo `/static/` |
| Live reload en desarrollo | [air](https://github.com/cosmtrek/air) | configurado en `.air.toml` |
| Testing | `testing` (stdlib) | ver limitaciones en [Entrada 10](#entrada-10-testing-dónde-quedamos-parados) |

Elegimos `gorilla/mux` como única dependencia externa; todo lo demás (`net/http`, `html/template`, `encoding/json`, `testing`, `math/rand`, `strconv`, `log`) sale de la biblioteca estándar de Go. Vale la pena dejarlo anotado como principiante: Go trae "pilas incluidas" para HTTP, así que muchos proyectos pequeños ni siquiera necesitan un framework web.

## Entrada 3. Cómo diseñamos la arquitectura

Antes de escribir código, dibujamos cómo queremos que se relacionen las piezas.

### 3.1 El diagrama con el que terminamos

```mermaid
flowchart TB
    subgraph Cliente["Navegador"]
        HTML["HTML renderizado<br/>(Bootstrap 5)"]
        JS["static/js/main.js<br/>(fetch)"]
    end

    subgraph Servidor["Proceso Go (main.go)"]
        Router["gorilla/mux Router"]
        FS["http.FileServer<br/>(/static/*)"]
        Handlers["Paquete handlers<br/>(capa de presentación/controlador)"]
        Templates["templates/*.html<br/>(vistas, html/template)"]
        Domain["Paquete rps<br/>(dominio del juego)"]
        State[("Estado en memoria<br/>player.Name, ComputerScore, PlayerScore<br/>(variables globales, sin mutex)")]
    end

    HTML -- click --> JS
    JS -- "fetch('/play?c=X')" --> Router
    HTML -- "navegación / submit form" --> Router
    Router -- "/static/**" --> FS
    Router -- "/, /new, /game, /play, /about" --> Handlers
    Handlers --> Templates
    Handlers --> Domain
    Handlers <--> State
    Domain <--> State
    Templates -- HTML --> Router
    FS -- "css/js/img" --> Router
    Router -- respuesta --> Cliente
```

### 3.2 Las capas que separamos

| Capa | Ubicación | Responsabilidad |
|---|---|---|
| **Entrada / infraestructura** | `main.go` | Crea el router, registra rutas, sirve estáticos, arranca el servidor HTTP. |
| **Presentación / controlador** | `handlers/handlers.go` | Recibe requests HTTP, coordina el dominio, renderiza plantillas, gestiona el flujo entre pantallas. |
| **Vista** | `templates/*.html` | Plantillas HTML con `html/template`, layout compartido (`base.html`) + bloques (`content`, `title`). |
| **Dominio / lógica de negocio** | `rps/rps.go` | Reglas del juego, jugada de la computadora, cálculo de resultado y marcador. |
| **Assets estáticos** | `static/` | CSS, JS del cliente e imágenes; servidos tal cual. |

Desde el principio decidimos que el dominio (`rps`) no va a saber nada de HTTP — esa separación es una de las pocas cosas que planificamos con cuidado antes de escribir código, y en retrospectiva es la mejor decisión de todo el proyecto.

### 3.3 El flujo de una petición, de punta a punta

Así queda, en la práctica, el recorrido de un usuario típico:

```mermaid
sequenceDiagram
    actor U as Usuario
    participant B as Navegador
    participant R as gorilla/mux Router
    participant H as handlers
    participant D as rps (dominio)
    participant T as templates

    U->>B: Abre http://localhost:8080/
    B->>R: GET /
    R->>H: Home(w, r)
    H->>H: restartValue()
    H->>T: renderTemplate("home.html")
    T-->>B: HTML (home)

    U->>B: Clic "Nuevo juego"
    B->>R: GET /new
    R->>H: NewGame(w, r)
    H->>T: renderTemplate("new-game.html")
    T-->>B: HTML (formulario de nombre)

    U->>B: Envía formulario con su nombre
    B->>R: POST /game (name=Hector)
    R->>H: Game(w, r)
    H->>H: player.Name = "Hector"
    H->>T: renderTemplate("game.html", player)
    T-->>B: HTML (tablero de juego)

    U->>B: Clic en "Piedra"
    B->>B: choose(0) invoca fetch
    B->>R: GET /play?c=0
    R->>H: Play(w, r)
    H->>D: PlayRound(0)
    D->>D: elige jugada aleatoria de la CPU,<br/>calcula resultado,<br/>actualiza ComputerScore/PlayerScore
    D-->>H: Round{...}
    H-->>B: JSON (Round)
    B->>B: actualiza el DOM
```

### 3.4 La máquina de estados que quedó armada

```mermaid
stateDiagram-v2
    [*] --> Inicio
    Inicio --> NuevoJuego: GET /new (resetea estado)
    NuevoJuego --> EnJuego: POST /game con nombre válido
    NuevoJuego --> NuevoJuego: POST /game sin nombre
    EnJuego --> EnJuego: GET /play?c=0|1|2 (fetch, sin recargar)
    EnJuego --> NuevoJuego: clic "Nuevo juego"
    EnJuego --> Inicio: navega a "/"
    Inicio --> Acerca: GET /about
    Acerca --> Inicio: navega a "/"
```

## Entrada 4. Así fue creciendo la carpeta del proyecto

A medida que vamos construyendo cada pieza, la carpeta queda organizada así:

```text
rpsweb-go/
├── main.go                  # Entrypoint: router, rutas, arranque del servidor
├── go.mod / go.sum          # Módulo Go y dependencias
├── .air.toml                # Configuración de live-reload (air)
│
├── handlers/
│   └── handlers.go          # Controladores HTTP + renderizado de plantillas
│
├── rps/
│   ├── rps.go                # Lógica de dominio del juego
│   └── rps_test.go          # Pruebas del dominio
│
├── templates/
│   ├── base.html             # Layout base (header, footer, scripts)
│   ├── home.html              # Vista de inicio
│   ├── new-game.html        # Formulario de nombre
│   ├── game.html               # Tablero de juego
│   ├── about.html             # Página "Acerca de"
│   └── errors/
│       ├── 404.html
│       └── 500.html
│
├── static/
│   ├── css/styles.css
│   ├── js/main.js
│   └── img/
│
└── docs/
    └── GUIA_DESARROLLO.md
```

## Entrada 5. La construcción, paso a paso

Acá va el orden real en que vamos construyendo cada pieza — no necesariamente el orden en que Go las ejecuta, sino el orden en que conviene levantarlas: primero el dominio (Go puro, sin nada de web), después el servidor HTTP, luego las vistas, después el cliente, y al final `main.go`, que es literalmente el pegamento entre todo lo anterior.

### 5.1 Primero, arrancamos el módulo

Lo primero que hacemos es crear, en la raíz del proyecto — la misma raíz que ves en el árbol de la [Entrada 4](#entrada-4-así-fue-creciendo-la-carpeta-del-proyecto) —, el archivo `go.mod`, y ahí declaramos el módulo:

```go
module rpsweb

go 1.26.4

require github.com/gorilla/mux v1.8.0
```

> 📘 **Concepto de Go: módulos.** Desde Go 1.11, todo proyecto Go es un *módulo*: una unidad versionada de código con su propio árbol de dependencias. `go.mod` es el manifiesto — declara el **nombre del módulo** (`rpsweb`, que es el prefijo que vas a usar para importar tus propios paquetes, por ejemplo `import "rpsweb/rps"`), la **versión mínima del lenguaje** que necesita (`go 1.26.4`), y sus **dependencias externas** (`require`). El archivo hermano `go.sum` guarda los hashes criptográficos de esas dependencias para verificar que nadie las alteró entre builds — nunca lo edites a mano.

> 📘 **Concepto de Go: el directivo `go` como algo más que un número mínimo.** Desde Go 1.21, la directiva `go` de `go.mod` dejó de ser solo documentación: si declarás una versión más nueva que el toolchain instalado, el propio comando `go` puede descargar automáticamente el toolchain correcto (controlado por la variable `GOTOOLCHAIN` y, opcionalmente, una directiva `toolchain` explícita en `go.mod`). Por eso desde esa versión conviene escribir el número completo (`go 1.26.4`, no solo `go 1.26`) — fija con precisión qué build del compilador esperás.

Con esto ya tenemos el terreno preparado: un módulo con nombre, una versión de lenguaje declarada, y una sola dependencia de terceros por instalar.

### 5.2 Luego, escribimos el dominio del juego

Con el módulo listo, creamos la carpeta `rps/` — la que ves en el árbol de la [Entrada 4](#entrada-4-así-fue-creciendo-la-carpeta-del-proyecto) — y dentro el archivo `rps/rps.go`, con `package rps`: el corazón del juego. Ahí calculamos, dado el número que elige el jugador, quién gana. Decidimos que este archivo no va a importar nada de `net/http` — el dominio no debe saber que existe la web, así podemos probarlo y reutilizarlo sin levantar un servidor.

```go
package rps

import (
	"math/rand"
	"strconv"
)

const (
	ROCK     = 0 // Piedra. Vence a las tijeras. (tijeras + 1) % 3 = 0
	PAPER    = 1 // Papel. Vence a la piedra. (piedra + 1) % 3 = 1
	SCISSORS = 2 // Tijeras. Vencen al papel. (papel + 1) % 3 = 2
)
```

> 📘 **Concepto de Go: paquetes y visibilidad.** `package rps` declara que todo este archivo pertenece al paquete `rps`. Otros archivos en la carpeta `rps/` (como `rps_test.go`) comparten ese mismo paquete y ven directamente sus identificadores internos. Pero desde **fuera** del paquete (por ejemplo desde `handlers`), solo se puede acceder a lo que empieza con **mayúscula**: `ROCK`, `PlayRound`, `ComputerScore`... Go no tiene las palabras `public`/`private`: la visibilidad se decide con la primera letra del identificador. `winMessages` (minúscula) queda privado del paquete; `PlayRound` (mayúscula) es la API pública que exponemos.

> 📘 **Concepto de Go: bloques `const`.** El bloque `const (...)` agrupa constantes relacionadas. Acá no usamos `iota` (que suele verse para generar `0, 1, 2...` automáticamente); escribimos los valores a mano porque el comentario junto a cada uno documenta la regla matemática (`(rival + 1) % 3`) que se explica más abajo.

Después definimos la estructura que va a viajar como resultado de cada ronda:

```go
// Estructura para dar resultado de cada ronda
type Round struct {
	Message           string `json:"message"`
	ComputerChoice    string `json:"computer_choice"`
	RoundResult       string `json:"round_result"`
	ComputerChoiceInt int    `json:"computer_choice_int"`
	ComputerScore     string `json:"computer_score"`
	PlayerScore       string `json:"player_score"`
}
```

> 📘 **Concepto de Go: structs.** Un `struct` es un tipo de dato compuesto: un registro con campos con nombre y tipo, como una fila de una tabla. Acá `Round` agrupa todo lo que necesita el frontend para pintar el resultado de una ronda.

> 📘 **Concepto de Go: struct tags.** El texto entre comillas después de cada campo (`` `json:"message"` ``) es una **struct tag** — metadatos asociados al campo que las bibliotecas pueden leer vía *reflection* (introspección en tiempo de ejecución). El paquete `encoding/json` los usa para decidir el nombre de la clave JSON: sin el tag, `ComputerChoice` se serializaría como `"ComputerChoice"`; con el tag, se serializa como `"computer_choice"`. Esto es lo que le permite a `static/js/main.js` leer `data.computer_choice` en vez de `data.ComputerChoice` — los nombres del JSON los define el tag, no el nombre del campo Go.

> ⚠️ **Nota de la bitácora:** decidimos que `ComputerScore` y `PlayerScore` viajen como `string` en el JSON, no como `int` — más abajo se ve que los convertimos con `strconv.Itoa` justo antes de construir el `Round`. Funciona, pero en retrospectiva es una elección un poco inusual: lo natural en Go sería dejarlos como `int` y dejar que `encoding/json` los serialice como números; el HTML/JS de este proyecto simplemente los inserta como texto (`innerHTML`), así que nunca se nota la diferencia. Si algún día necesitáramos hacer aritmética con esos valores en el cliente, habría que convertirlos de string a número en JavaScript — un motivo típico para preferir tipos numéricos nativos en el JSON.

Después cargamos las frases que van a acompañar cada resultado:

```go
// Mensajes para cuando gana
var winMessages = []string{
	"¡Bien echo!",
	"¡Buen trabajo!",
	"Deberías comprar un boleto de lotería",
}
```

(y de forma análoga `loseMessages`, `drawMessages`.)

> 📘 **Concepto de Go: slices.** `[]string{...}` es un *slice* (segmento) de strings — la estructura de "lista" que se usa el 90% del tiempo en Go, en vez de arrays de tamaño fijo. Un slice es una vista sobre un array subyacente, con longitud y capacidad; acá simplemente lo usamos como una lista fija de frases para variar el mensaje mostrado.

Y necesitamos algún lugar donde guardar el marcador, así que agregamos:

```go
// Variables para el puntaje
var ComputerScore, PlayerScore int
```

> 📘 **Concepto de Go: variables de paquete.** Declaradas fuera de cualquier función, `ComputerScore` y `PlayerScore` viven **mientras el proceso esté corriendo**, compartidas por todo el paquete (y, al ser exportadas, por todo el programa). Esto nos resulta cómodo para un ejercicio, pero termina siendo la raíz del problema de concurrencia más serio de esta app — lo diseccionamos en [5.4](#54-a-continuación-levantamos-el-servidor-http) y en [Entrada 9](#entrada-9-seguridad-lo-que-cuidamos-y-lo-que-falta), porque es un error clásico que **todo** desarrollador Go termina cometiendo alguna vez con el servidor HTTP.

Finalmente, escribimos la función que ata todo lo anterior:

```go
func PlayRound(playerValue int) Round {
	computerValue := rand.Intn(3)

	var computerChoice, roundResult string
	var computerChoiceInt int

	// Mensaje dependiendo de lo que elegio la computadora
	switch computerValue {
	case ROCK:
		computerChoiceInt = ROCK
		computerChoice = "La computadora eligió PIEDRA"
	case PAPER:
		computerChoiceInt = PAPER
		computerChoice = "La computadora eligió PAPEL"
	case SCISSORS:
		computerChoiceInt = SCISSORS
		computerChoice = "La computadora eligió TIJERAS"
	}
	...
```

> 📘 **Concepto de Go: funciones y firma de tipos.** `func PlayRound(playerValue int) Round` dice: recibe un `int`, devuelve un valor de tipo `Round`. Go es de tipado estático: el compilador rechaza cualquier llamada que no encaje con esa firma exactamente — no hay conversión implícita de tipos como en JavaScript.

> 📘 **Concepto de Go: `:=` vs `var`.** `computerValue := rand.Intn(3)` es *short variable declaration*: declara e inicializa infiriendo el tipo (acá, `int`) en un solo paso, y **solo se puede usar dentro de una función**. Un poco más abajo, `var computerChoice, roundResult string` declara dos variables del mismo tipo sin inicializarlas explícitamente — reciben el **valor cero** de su tipo (`""` para strings, `0` para números, `false` para bools, `nil` para punteros/slices/mapas/interfaces). No existe el concepto de "variable sin inicializar" o `undefined` en Go: todo valor declarado siempre tiene un estado válido desde el primer instante.

> 📘 **Concepto de Go: `switch` sin fallthrough.** A diferencia de C/JavaScript/Java, el `switch` de Go **no cae al siguiente `case`** por defecto — no hace falta un `break` al final de cada caso. Si de verdad quisiéramos ese comportamiento, existe la palabra clave explícita `fallthrough`. Esto evita uno de los bugs más comunes de esos otros lenguajes (olvidar el `break`).

> ⚠️ **Nota de la bitácora:** al revisar este switch más tarde, notamos que `computerChoiceInt` termina siendo **siempre igual a `computerValue`** (`ROCK` es literalmente `0`, igual que `computerValue` cuando cae en ese case). El `switch` completo solo aporta el texto (`computerChoice`); una versión más corta podría haber sido simplemente `computerChoiceInt := computerValue` sin switch. No es un bug, pero es un buen ejemplo de código un poco más verboso de lo necesario — típico de cuando se escribe primero pensando "un caso a la vez" y no se revisa si se puede simplificar después. Lo dejamos anotado, pero no lo tocamos.

El resto de la función es directo:

```go
	//generar un número aleatorio de 0-2, que usamos para elegir un mensaje aleatorio
	messageInt := rand.Intn(3)

	//declarar una var para contener el mensaje
	var message string

	if playerValue == computerValue {
		roundResult = "Es un empate"
		message = drawMessages[messageInt]
	} else if playerValue == (computerValue+1)%3 {
		PlayerScore++
		roundResult = "¡El jugador gana!"
		message = winMessages[messageInt]
	} else {
		ComputerScore++
		roundResult = "¡La computadora gana!"
		message = loseMessages[messageInt]
	}

	return Round{
		Message:           message,
		ComputerChoice:    computerChoice,
		RoundResult:       roundResult,
		ComputerChoiceInt: computerChoiceInt,
		ComputerScore:     strconv.Itoa(ComputerScore),
		PlayerScore:       strconv.Itoa(PlayerScore),
	}
}
```

> 📘 **Concepto de Go: `math/rand`.** `rand.Intn(3)` devuelve un `int` pseudoaleatorio en `[0, 3)`, es decir `0`, `1` o `2`. Ojo: es un generador **pseudoaleatorio no seguro criptográficamente** (en versiones antiguas de Go usaba una semilla determinística por defecto; desde Go 1.20 — y por lo tanto también en la 1.26.4 que usamos acá — se auto-siembra con una fuente aleatoria del sistema operativo). Para un juego está perfecto; para generar tokens de sesión o claves, haría falta `crypto/rand` en su lugar — otra distinción clásica que un instructor de Go siempre remarca.

> Anotamos también que `messageInt := rand.Intn(3)` es una tirada **independiente** de `computerValue := rand.Intn(3)`. Es decir, el mensaje mostrado (`"¡Bien echo!"`, `"¡Inténtalo de nuevo!"`, etc.) no tiene ninguna relación con qué jugada hizo la computadora — solo dependen de la misma categoría (ganar/perder/empatar) para elegir de qué slice sacar el texto, pero el índice dentro de ese slice es al azar en cada ronda.

> 📘 **Concepto de Go: el operador módulo `%` con enteros.** `(computerValue+1)%3` es aritmética entera módulo 3: si `computerValue` es `2` (Tijeras), `(2+1)%3 == 0` (Piedra) — es decir, "Piedra vence a Tijeras". La regla `jugador == (computadora+1) % 3` es una forma compacta de codificar las 3 reglas de "quién le gana a quién" sin escribir 6 comparaciones (`if computerValue==ROCK && playerValue==PAPER || ...`). Es una técnica común cuando tus opciones forman un ciclo (piedra→papel→tijera→piedra...).

> 📘 **Concepto de Go: operadores de incremento.** `PlayerScore++` sólo existe como **sentencia**, no como expresión — a diferencia de C/JavaScript, en Go no se puede escribir `x = y++` ni usarlo dentro de una expresión. Es una decisión deliberada del diseño del lenguaje para evitar código ambiguo.

> 📘 **Concepto de Go: construir un struct con nombres de campo.** `Round{Message: message, ComputerChoice: computerChoice, ...}` es un *struct literal* con **nombres de campo explícitos** — el orden no importa y el compilador avisa si falta un campo obligatorio en structs anidados o si la struct cambia en el futuro (no así con el equivalente posicional). Es la forma recomendada de construir structs con más de 2-3 campos.

> 📘 **Concepto de Go: retorno por valor.** `Round` se devuelve **por valor** (no un puntero `*Round`). En Go esto es barato y normal para structs pequeños/medianos: se copia el struct completo al devolverlo, sin indirección ni necesidad de que el garbage collector rastree un puntero. Como regla general: conviene devolver punteros solo cuando el llamador necesita mutar el original, o cuando el struct es grande y copiarlo sale caro.

Con esto, el dominio del juego queda terminado y probado a mano (jugando manualmente) antes de tocar una sola línea de HTTP.

**Así queda `rps/rps.go` completo:**

```go
package rps

import (
	"math/rand"
	"strconv"
)

const (
	ROCK     = 0 // Piedra. Vence a las tijeras. (tijeras + 1) % 3 = 0
	PAPER    = 1 // Papel. Vence a la piedra. (piedra + 1) % 3 = 1
	SCISSORS = 2 // Tijeras. Vencen al papel. (papel + 1) % 3 = 2
)

// Estructura para dar resultado de cada ronda
type Round struct {
	Message           string `json:"message"`
	ComputerChoice    string `json:"computer_choice"`
	RoundResult       string `json:"round_result"`
	ComputerChoiceInt int    `json:"computer_choice_int"`
	ComputerScore     string `json:"computer_score"`
	PlayerScore       string `json:"player_score"`
}

// Mensajes para cuando gana
var winMessages = []string{
	"¡Bien echo!",
	"¡Buen trabajo!",
	"Deberías comprar un boleto de lotería",
}

// Mensajes para cuando pierde
var loseMessages = []string{
	"¡Qué lástima!",
	"¡Inténtalo de nuevo!",
	"Hoy simplemente no es tu día.",
}

// Mensaje de empate
var drawMessages = []string{
	"Las grandes mentes piensan igual.",
	"Oh oh. Inténtalo de nuevo.",
	"Nadie gana, pero puedes intentarlo de nuevo.",
}

// Variables para el puntaje
var ComputerScore, PlayerScore int

func PlayRound(playerValue int) Round {
	computerValue := rand.Intn(3)

	var computerChoice, roundResult string
	var computerChoiceInt int

	// Mensaje dependiendo de lo que elegio la computadora
	switch computerValue {
	case ROCK:
		computerChoiceInt = ROCK
		computerChoice = "La computadora eligió PIEDRA"
	case PAPER:
		computerChoiceInt = PAPER
		computerChoice = "La computadora eligió PAPEL"
	case SCISSORS:
		computerChoiceInt = SCISSORS
		computerChoice = "La computadora eligió TIJERAS"
	}

	//generar un número aleatorio de 0-2, que usamos para elegir un mensaje aleatorio
	messageInt := rand.Intn(3)

	//declarar una var para contener el mensaje
	var message string

	if playerValue == computerValue {
		roundResult = "Es un empate"
		// seleccionar mensaje de drawMessages
		message = drawMessages[messageInt]
	} else if playerValue == (computerValue+1)%3 {
		PlayerScore++
		roundResult = "¡El jugador gana!"
		//seleccionar mensaje de winMessages
		message = winMessages[messageInt]
	} else {
		ComputerScore++
		roundResult = "¡La computadora gana!"
		// seleccionar mensaje de loseMessages
		message = loseMessages[messageInt]
	}

	// Retornar resultao
	return Round{
		Message:           message,
		ComputerChoice:    computerChoice,
		RoundResult:       roundResult,
		ComputerChoiceInt: computerChoiceInt,
		ComputerScore:     strconv.Itoa(ComputerScore),
		PlayerScore:       strconv.Itoa(PlayerScore),
	}

}
```


### 5.3 Después, le pusimos una prueba (a medias)

Con el dominio listo, agregamos `rps/rps_test.go` junto a `rps.go` — mismo directorio, mismo `package rps` — para no tener que probar todo a mano cada vez:

```go
package rps

import (
	"fmt"
	"testing"
)

func TestPlayRound(t *testing.T) {
	for i := 0; i < 3; i++ {
		round := PlayRound(i)
		...
		fmt.Printf("Message: %s\n", round.Message)
		...
	}
}
```

> 📘 **Concepto de Go: el paquete `testing`.** Un archivo termina en `_test.go` y Go lo excluye automáticamente del binario final — solo se compila cuando corrés `go test`. Una función de test debe llamarse `TestXxx` (con mayúscula después de `Test`) y recibir `t *testing.T`. Ese `t` es el handle para reportar fallos: `t.Errorf(...)` marca el test como fallido pero sigue ejecutando; `t.Fatalf(...)` lo aborta ahí mismo.

> ⚠️ **Nota de la bitácora — el problema real de este test:** al revisarlo después, notamos que en ningún lado aparece `t.Errorf` ni `t.Fatalf`. El test llama a `PlayRound` e **imprime** el resultado con `fmt.Printf`, pero nunca **compara** ese resultado contra lo que debería ser. Eso significa que `go test` va a reportar `PASS` incluso si mañana alguien rompe por completo la lógica de victoria/derrota — el test no protege nada, solo deja ver el resultado si corrés `go test -v`. Lo dejamos así a propósito en esta bitácora como recordatorio de un error de principiante muy común: confundir "el programa no crasheó" con "el programa hizo lo correcto". En [Entrada 10](#entrada-10-testing-dónde-quedamos-parados) mostramos cómo se vería este mismo test con aserciones reales.

> 📘 **Concepto de Go: cómo correrlo.** `go test ./rps` compila y ejecuta todos los `TestXxx` del paquete `rps`; agregá `-v` para ver la salida detallada (`fmt.Println`/`fmt.Printf` de cada test) y `-run TestPlayRound` para ejecutar solo ese test por nombre (acepta regex).

**Así queda `rps/rps_test.go` completo:**

```go
package rps

import (
	"fmt"
	"testing"
)

func TestPlayRound(t *testing.T) {
	for i := 0; i < 3; i++ {
		round := PlayRound(i)

		switch i {
		case 0:
			fmt.Println("El el jugador elegio PIEDRA.")
		case 1:
			fmt.Println("El el jugador elegio PAPEL.")
		case 2:
			fmt.Println("El el jugador elegio TIJERA.")
		}

		fmt.Printf("Message: %s\n", round.Message)
		fmt.Printf("ComputerChoice: %s\n", round.ComputerChoice)
		fmt.Printf("RoundResult: %s\n", round.RoundResult)
		fmt.Printf("ComputerChoiceInt: %d\n", round.ComputerChoiceInt)
		fmt.Printf("ComputerScore: %s\n", round.ComputerScore)
		fmt.Printf("PlayerScore: %s\n", round.PlayerScore)

		fmt.Println("\n==========================================")
	}

}
```


### 5.4 A continuación, levantamos el servidor HTTP

Con el dominio ya probado (aunque sea "probado" solo en el sentido flojo de la palabra), creamos la carpeta `handlers/` — otra de las que ves en el árbol de la [Entrada 4](#entrada-4-así-fue-creciendo-la-carpeta-del-proyecto) — con el archivo `handlers/handlers.go`, bajo `package handlers`. Ahí pasamos a la parte donde Go deja de ser "solo un lenguaje" y empieza a ser "un servidor web", gracias a la biblioteca estándar `net/http`.

```go
package handlers

import (
	"encoding/json"
	"html/template"
	"log"
	"net/http"
	"rpsweb/rps"
	"strconv"
)
```

> 📘 **Concepto de Go: `html/template` vs `text/template`.** Go trae *dos* paquetes de plantillas casi idénticos en API. `text/template` no sabe nada de HTML — inserta el texto tal cual. `html/template` sí entiende el contexto (¿estoy dentro de una etiqueta? ¿dentro de un atributo? ¿dentro de `<script>`?) y **escapa automáticamente** cualquier valor insertado con `{{ .Campo }}` para que no pueda inyectar HTML/JS. Elegimos `html/template` — es la opción correcta para renderizar HTML con datos del usuario (como `player.Name`), y es la primera línea de defensa contra XSS. Si algún día ves `text/template` usado para generar HTML en un proyecto real, es una bandera roja.

Después definimos cómo vamos a representar al jugador:

```go
// Structura para jugador
type Player struct {
	Name string
}

// Creando jugador
var player Player
```

> Igual que en `rps.go`, `player` queda como variable de paquete: **un solo `Player` para todo el proceso**, no uno por usuario conectado. Anotamos esto para volver sobre el tema en un momento.

Los primeros handlers que escribimos son los más simples:

```go
// Controlador de inicio
func Home(w http.ResponseWriter, r *http.Request) {
	restartValue()
	renderTemplate(w, "home.html", nil)
}
```

> 📘 **Concepto de Go: la firma `func(w http.ResponseWriter, r *http.Request)`.** Este es el patrón universal de un *handler* HTTP en Go. `r *http.Request` es un **puntero** a un struct que describe la petición entrante (método, URL, headers, body...) — es puntero porque es un struct pesado y porque en teoría se podría necesitar mutarlo (poco común, pero la firma lo permite). `w http.ResponseWriter` es distinto: no es un struct, es una **interfaz**.

> 📘 **Concepto de Go: interfaces.** Una interfaz en Go es un contrato de métodos, no un tipo concreto. `http.ResponseWriter` es una interfaz con métodos como `Write([]byte) (int, error)`, `WriteHeader(statusCode int)` y `Header() http.Header`. Uno no construye un `ResponseWriter` — el servidor HTTP de Go pasa uno ya listo (una implementación concreta interna) cada vez que llega una petición, y solo hace falta llamar a sus métodos para ir escribiendo la respuesta byte a byte. Esta es la razón por la que `Home`, `NewGame`, `Game`, `Play` y `About` **todas tienen exactamente la misma firma**: es el tipo `http.HandlerFunc` que exige el paquete `net/http` para poder registrarlas como manejadoras de una ruta.

Después escribimos el handler que resulta ser el más interesante de todos:

```go
// Controlador de juego
func Game(w http.ResponseWriter, r *http.Request) {

	if r.Method == "POST" {
		// Leer los datos del formulario
		err := r.ParseForm()
		if err != nil {
			http.Error(w, "Error parsing form", http.StatusBadRequest)
			return
		}

		player.Name = r.Form.Get("name")
	}

	// Redirecíon a otra ruta
	if player.Name == "" {
		http.Redirect(w, r, "/new", http.StatusFound)
		return
	}

	renderTemplate(w, "game.html", player)
}
```

> 📘 **Concepto de Go: manejo de errores explícito.** `err := r.ParseForm()` seguido de `if err != nil { ... }` es *el* idioma de Go para manejar errores. Go no tiene excepciones (`try/catch`): las funciones que pueden fallar devuelven un valor extra de tipo `error` (una interfaz con un único método, `Error() string`), y quien la llama decide, explícitamente, qué hacer si no es `nil`. Es más verboso que un `try/catch`, pero hace que **todo punto de falla sea visible** en el código en vez de estar escondido en un `catch` genérico tres niveles más arriba.

> ⚠️ **Nota de la bitácora — el bug que corregimos acá:** el `return` después de `http.Redirect` no está en la primera versión que escribimos, y es la lección más importante de todo este archivo. Cuando llamás a `http.Redirect(w, r, "/new", http.StatusFound)`, por dentro eso ya llama a `w.WriteHeader(302)` y escribe el header `Location: /new`. Si la función **sigue ejecutándose** después de eso (como nos pasa a nosotros sin el `return`), se llega a `renderTemplate(w, "game.html", player)`, que intenta escribir *otra* respuesta completa sobre el mismo `ResponseWriter` — encima de una redirección que ya "cierra" conceptualmente la respuesta. Go no lo impide (se puede seguir llamando `w.Write` después de `WriteHeader`), así que el bug no explota con un panic: simplemente produce una respuesta incoherente que detectamos probando el flujo de "jugar sin poner nombre" a mano. La regla que nos queda grabada: **todo handler que llama a `http.Redirect`, `http.Error` o escribe una respuesta final, debe terminar ahí mismo con `return`.** El compilador de Go no obliga a esto (no hay control de flujo que lo garantice), así que es 100% disciplina del programador — un `go vet` no lo detecta, y por eso es tan fácil que se cuele.

Después escribimos el único endpoint que no devuelve HTML:

```go
// Controlador de jugar
func Play(w http.ResponseWriter, r *http.Request) {
	playerChoice, _ := strconv.Atoi(r.URL.Query().Get("c"))
	result := rps.PlayRound(playerChoice)

	out, err := json.MarshalIndent(result, "", "    ")
	if err != nil {
		log.Println(err)
		return
	}
	w.Header().Set("Content-Type", "application/json")
	w.Write(out)
}
```

> 📘 **Concepto de Go: ignorar un valor de retorno con `_`.** `strconv.Atoi` devuelve `(int, error)`. Acá descartamos el error con `_` — es decir, decidimos "sabemos que esto puede fallar, y elegimos no comprobarlo". Si `r.URL.Query().Get("c")` viene vacío o no es un número (`""`, `"abc"`, `"999"`), `Atoi` devuelve `0` junto con un error que nunca miramos, así que `playerChoice` termina siendo silenciosamente `0` (Piedra). Sintácticamente es válido Go, pero queda como un ejemplo de **validación de entrada ausente**: lo correcto sería comprobar el error y devolver `http.StatusBadRequest` si `c` no es válido (ver [9.3](#93-lo-que-anotamos-para-hacer)).

> 📘 **Concepto de Go: `encoding/json` y reflection.** `json.MarshalIndent(result, "", "    ")` toma el struct `Round` y usa *reflection* (inspección de tipos en tiempo de ejecución, vía el paquete `reflect` por debajo) para recorrer sus campos exportados, leer sus struct tags `json:"..."`, y producir `[]byte` con el JSON resultante, indentado con 4 espacios. El patrón se repite: `(out, err) := ...` y luego `if err != nil`.

> 📘 **Concepto de Go: el orden importa — headers antes que el body.** `w.Header().Set("Content-Type", "application/json")` **tiene que** ejecutarse antes de la primera llamada a `w.Write(...)`. En HTTP, los headers van antes que el body; `net/http` en Go modela esto de forma implícita: la primera vez que se llama `w.Write`, si todavía no se llamó `w.WriteHeader` explícitamente, Go dispara automáticamente `WriteHeader(http.StatusOK)` **con los headers que se hayan seteado hasta ese momento**, y después de eso ya no se pueden agregar ni cambiar headers. Si se invierte el orden (se escribe primero y se setea el header después), el header simplemente se ignora sin ningún error visible — otra trampa silenciosa típica de `net/http` que tenemos presente al escribir esto.

Después necesitamos páginas de error, así que las cargamos todas de una vez al arrancar el paquete:

```go
// Manejo de páginas de error
var errorTemplates = template.Must(template.ParseGlob("templates/**/*.html"))
```

> 📘 **Concepto de Go: `template.Must` y el patrón "panic si falla el arranque".** `ParseGlob` devuelve `(*template.Template, error)`. `Must` es una función helper que recibe ese par y **hace panic si el error no es `nil`** (si no, devuelve el `*template.Template` tal cual). Es un patrón intencional: si las plantillas no existen o tienen un error de sintaxis, preferimos que el programa no arranque en vez de arrancar a medias y fallar más tarde en producción con un error confuso. Se usa típicamente solo para inicialización a nivel de paquete (como acá, en una variable global evaluada al cargar el paquete) — nunca dentro de un handler que atiende requests, porque ahí un panic tumbaría esa petición (o el proceso entero, si nadie hace `recover()`).

> ⚠️ **Nota de la bitácora — el detalle no tan obvio de `"templates/**/*.html"`:** a diferencia de la sintaxis `**` de globbing de Bash (donde significa "cualquier cantidad de subdirectorios, recursivamente"), el `Glob` de Go (`path/filepath.Glob`, que `ParseGlob` usa por debajo) **no soporta recursividad**. Cada `*` solo matchea dentro de un único segmento de ruta, así que `**` termina comportándose igual que un solo `*` (matchea "cualquier nombre de directorio", una sola vez). En este proyecto **funciona por casualidad**: solo hay un nivel de anidamiento (`templates/errors/404.html` y `templates/errors/500.html`), así que `templates/**/*.html` es equivalente a `templates/*/*.html` y encuentra exactamente esos dos archivos. Si el día de mañana agregamos una plantilla de error en `templates/errores/criticos/500.html` (dos niveles), este patrón **no la encontraría**, y `template.Must` fallaría en tiempo de ejecución solo si ese template faltante llega a ejecutarse — o ni siquiera, porque `ParseGlob` no falla por no encontrar algo adicional, solo usa lo que sí matcheó. Lo dejamos anotado para no repetir la confusión si venimos de Bash/Node.

```go
func handlerError(w http.ResponseWriter, name string, status int) {
	w.WriteHeader(status)
	errorTemplates.ExecuteTemplate(w, name, nil)
}

func NotFoundHandler(w http.ResponseWriter, r *http.Request) {
	handlerError(w, "404", http.StatusNotFound)
}
```

> 📘 **Concepto de Go: ejecutar una plantilla con nombre.** `errorTemplates` contiene *todas* las plantillas que matchearon el glob, cada una identificada por el nombre que se le dio con `{{ define "404" }}`. `ExecuteTemplate(w, "404", nil)` dice "de todo lo que se parseó, ejecutá específicamente la definida como `404`, sin pasarle datos (`nil`)". Contrastá esto con `renderTemplate` (que viene ahora), que ejecuta la plantilla `"base"`.

Y finalmente escribimos la función que usan todas las páginas normales:

```go
// Renderizar plantillas HTML
const baseDir = "templates/"

func renderTemplate(w http.ResponseWriter, name string, data any) {
	templates := template.Must(template.ParseFiles(baseDir+"base.html", baseDir+name))
	w.Header().Set("Content-Type", "text/html")

	err := templates.ExecuteTemplate(w, "base", data)
	if err != nil {
		handlerError(w, "500", http.StatusInternalServerError)
	}
}
```

> 📘 **Concepto de Go: `any` (alias de `interface{}`).** El parámetro `data any` acepta **cualquier tipo** — `nil` (para `Home`, `About`), o un `Player` (para `Game`). `any` es el alias introducido en Go 1.18 para `interface{}`, la interfaz vacía (sin métodos), que cualquier tipo satisface automáticamente. Es la forma que tiene Go de decir "no importa el tipo concreto, pasalo tal cual" — el costo es que se pierde chequeo de tipos en tiempo de compilación dentro de la plantilla; si `game.html` espera `.Name` y le llega `nil`, el error aparece recién al ejecutar la plantilla, no al compilar.

> ⚠️ **Nota de la bitácora — costo de rendimiento a tener en cuenta:** `renderTemplate` llama a `template.ParseFiles` **en cada request**, releyendo y re-parseando los archivos `.html` desde disco cada vez que alguien visita cualquier página. Para un proyecto de aprendizaje con 4-5 páginas no se nota, pero lo dejamos anotado como antipatrón para producción: lo idiomático sería parsear todas las plantillas **una sola vez al arrancar** (como de hecho ya hacemos para `errorTemplates`, con `var ... = template.Must(...)` a nivel de paquete) y reutilizar ese `*template.Template` en cada request. La ventaja real de parsear en cada petición es que en desarrollo se puede editar un `.html` y ver el cambio sin reiniciar el proceso — un trade-off consciente entre velocidad de iteración y rendimiento, ver [8.2](#82-lo-que-nos-falta-aplicar).

Para cerrar esta parte, escribimos la función que reinicia el estado entre partidas:

```go
// Reiniciar valores
func restartValue() {
	player.Name = ""
	rps.ComputerScore = 0
	rps.PlayerScore = 0
}
```

> Notamos, al escribir esto, que `handlers` puede escribir directamente `rps.ComputerScore = 0` porque ese campo empieza con mayúscula (exportado) — es una variable global de **otro** paquete, mutada desde acá sin ningún método intermediario. Funciona, pero acopla fuertemente ambos paquetes al mismo estado compartido.

#### El problema de concurrencia que descubrimos después

Una vez que tenemos todo el servidor funcionando, nos sentamos a pensar qué pasaría con dos usuarios jugando al mismo tiempo — y ahí conectamos varios conceptos que venimos anotando por separado.

> 📘 **Concepto de Go: el modelo de concurrencia de `net/http`.** Cuando se llama a `http.Server.ListenAndServe()` (lo vas a ver en [5.7](#57-conectamos-todo-en-maingo)), el servidor lanza **una goroutine nueva por cada conexión entrante**. Una goroutine es un hilo de ejecución extremadamente liviano gestionado por el runtime de Go (no por el sistema operativo directamente) — se pueden tener decenas de miles corriendo "al mismo tiempo". Esto significa que si **dos usuarios distintos** entran a jugar en el mismo instante, sus dos peticiones a `Play` se ejecutan en **dos goroutines distintas, potencialmente en paralelo** (si hay más de un núcleo de CPU disponible).

Volvemos a mirar `PlayRound`:

```go
} else if playerValue == (computerValue+1)%3 {
	PlayerScore++
	...
```

`PlayerScore++` no es una operación atómica a nivel de máquina: por debajo son tres pasos ("leer el valor actual, sumarle 1, guardar el nuevo valor"). Si dos goroutines ejecutan esas tres operaciones entrelazadas sobre la **misma** variable `PlayerScore` (porque es una variable de paquete, compartida por todo el proceso, no una por usuario), se pueden perder incrementos: usuario A lee `5`, usuario B lee `5` casi al mismo tiempo, A escribe `6`, B también escribe `6` — un punto se pierde. Eso es una **race condition** (condición de carrera).

Peor aún: como `player.Name` también es una única variable global, si el usuario A y el usuario B juegan al mismo tiempo, **literalmente comparten el mismo nombre y el mismo marcador** — no hay ningún aislamiento entre sesiones. No es hipotético; lo comprobamos abriendo dos pestañas y jugando en ambas a la vez.

> 📘 **Concepto de Go: la herramienta `-race`.** Go incluye un detector de condiciones de carrera integrado en el toolchain. Corriendo `go test ./... -race` (o `go run -race main.go`), el runtime instrumenta cada acceso a memoria compartida y avisa en tiempo de ejecución si detecta una lectura/escritura concurrente sin sincronización — es la forma más directa de comprobar este bug en vez de solo creerlo en abstracto.

Anotamos que la solución idiomática en Go **no** es "prohibir las variables globales" per se, sino: (a) protegerlas con un `sync.Mutex` si de verdad necesitan ser compartidas, o — mejor en este caso — (b) dejar de compartir estado entre usuarios y darle a cada uno su propia porción de estado (por ejemplo, vía cookies de sesión). Lo dejamos pendiente y lo retomamos en [Entrada 9](#entrada-9-seguridad-lo-que-cuidamos-y-lo-que-falta) y en el [roadmap](#entrada-11-lo-que-anotamos-para-más-adelante-roadmap) — no lo resolvemos todavía, pero queda identificado con claridad.

**Así queda `handlers/handlers.go` completo:**

```go
package handlers

import (
	"encoding/json"
	"html/template"
	"log"
	"net/http"
	"rpsweb/rps"
	"strconv"
)

// Structura para jugador
type Player struct {
	Name string
}

// Creando jugador
var player Player

// Controlador de inicio
func Home(w http.ResponseWriter, r *http.Request) {
	restartValue()
	renderTemplate(w, "home.html", nil)
}

// Controlador de nuevo juego
func NewGame(w http.ResponseWriter, r *http.Request) {
	restartValue()
	renderTemplate(w, "new-game.html", nil)
}

// Controlador de juego
func Game(w http.ResponseWriter, r *http.Request) {

	if r.Method == "POST" {
		// Leer los datos del formulario
		err := r.ParseForm()
		if err != nil {
			http.Error(w, "Error parsing form", http.StatusBadRequest)
			return
		}

		player.Name = r.Form.Get("name")
	}

	// Redirecíon a otra ruta
	if player.Name == "" {
		http.Redirect(w, r, "/new", http.StatusFound)
		return
	}

	renderTemplate(w, "game.html", player)
}

// Controlador de jugar
func Play(w http.ResponseWriter, r *http.Request) {
	playerChoice, _ := strconv.Atoi(r.URL.Query().Get("c"))
	result := rps.PlayRound(playerChoice)

	out, err := json.MarshalIndent(result, "", "    ")
	if err != nil {
		log.Println(err)
		return
	}
	w.Header().Set("Content-Type", "application/json")
	w.Write(out)
}

// Controlador de about
func About(w http.ResponseWriter, r *http.Request) {
	restartValue()
	renderTemplate(w, "about.html", nil)
}

// Manejo de páginas de error
var errorTemplates = template.Must(template.ParseGlob("templates/**/*.html"))

func handlerError(w http.ResponseWriter, name string, status int) {
	w.WriteHeader(status)
	errorTemplates.ExecuteTemplate(w, name, nil)
}

func NotFoundHandler(w http.ResponseWriter, r *http.Request) {
	// Devolver un error personalizado para páginas no encontradas
	handlerError(w, "404", http.StatusNotFound)
}

// Renderizar plantillas HTML
const baseDir = "templates/"

func renderTemplate(w http.ResponseWriter, name string, data any) {
	templates := template.Must(template.ParseFiles(baseDir+"base.html", baseDir+name))
	// Encabezado
	w.Header().Set("Content-Type", "text/html")

	// Renderizar la plantilla en la respuesta
	err := templates.ExecuteTemplate(w, "base", data)
	if err != nil {
		handlerError(w, "500", http.StatusInternalServerError)
	}
}

// Reiniciar valores
func restartValue() {
	player.Name = ""
	rps.ComputerScore = 0
	rps.PlayerScore = 0
}
```


### 5.5 Diseñamos las plantillas

Con el servidor devolviendo algo, pasamos a las vistas. Creamos la carpeta `templates/` (la del árbol de la [Entrada 4](#entrada-4-así-fue-creciendo-la-carpeta-del-proyecto), con `home.html`, `new-game.html`, `game.html`, `about.html` y la subcarpeta `errors/`). `html/template` no es un lenguaje de programación completo: es deliberadamente limitado (sin efectos secundarios arbitrarios) para que sea seguro ejecutarlo sobre HTML con datos de usuario.

Primero armamos el layout compartido, **`templates/base.html`**:

```html
{{ define "base" }}
<!DOCTYPE html>
<html lang="es">
<head>
    ...
    <title>{{ template "title" . }}</title>
    <link rel="stylesheet" href="/static/css/styles.css">
</head>
<body>
    <header>...</header>

    {{block "content" .}}

    {{end}}

    <footer>...</footer>
    <script src="/static/js/main.js"></script>
</body>
</html>
{{ end }}
```

> 📘 **Concepto de Go: `{{ define "nombre" }} ... {{ end }}`.** Cada archivo `.html` de este proyecto no es "una plantilla" suelta, sino que **define una o más plantillas con nombre** dentro de un mismo namespace. `base.html` define una plantilla llamada `"base"` que contiene el esqueleto HTML completo.

> 📘 **Concepto de Go: `{{ template "title" . }}`.** Esto invoca, *en el punto exacto donde aparece*, otra plantilla llamada `"title"` — que **no está definida en `base.html`**, sino en cada página individual (`home.html`, `game.html`, etc.). El `.` que se le pasa es el "dato actual" (el `data any` que llegó a `ExecuteTemplate`); acá se lo reenvía tal cual a la sub-plantilla `"title"`.

> 📘 **Concepto de Go: `{{ block "content" . }} ... {{ end }}`.** `block` es azúcar sintáctica que hace dos cosas a la vez: (1) define una plantilla llamada `"content"` con el contenido entre `block` y `end` como *valor por defecto*, y (2) la ejecuta ahí mismo. Como cada página (`game.html`, `home.html`...) también define su propia `{{ define "content" }}`, esa definición **sobreescribe** el contenido por defecto (que acá está vacío) cuando ambos archivos se parsean juntos — que es exactamente lo que hace `renderTemplate` al llamar `template.ParseFiles(baseDir+"base.html", baseDir+name)` con **dos archivos a la vez**. Este es el mecanismo que da algo parecido a "herencia de plantillas" (como `{% block %}` en Jinja2/Django) sin que Go tenga herencia real de ningún tipo — es composición de plantillas nombradas, no herencia de objetos.

Después escribimos cada página siguiendo el mismo patrón, empezando por **`templates/game.html`**:

```html
{{ define "title" }} RPS web - Jugar {{ end }}

{{ define "content" }}
...
<h2>{{ .Name }}</h2>
...
{{ end }}
```

> `{{ .Name }}` accede al campo `Name` del dato que le llega a esta ejecución de plantilla — en este caso, el `Player` que `Game` le pasa a `renderTemplate(w, "game.html", player)`. Si el campo no existiera o el dato fuera `nil`, `ExecuteTemplate` devolvería un `error` (que `renderTemplate` sí comprueba, mandando a la página 500).

> 📘 **Concepto de Go: auto-escaping en acción.** Si `player.Name` fuera, por ejemplo, `<script>alert(1)</script>` (un usuario malicioso escribiéndolo en el formulario de `/new`), `html/template` **no** insertaría esa etiqueta tal cual — la escaparía a `&lt;script&gt;alert(1)&lt;/script&gt;`, que el navegador muestra como texto plano en vez de ejecutarlo. Esto pasa automáticamente porque el paquete es `html/template`, no `text/template` — es la razón concreta por la que esa elección de import, que anotamos en [5.4](#54-a-continuación-levantamos-el-servidor-http), importa para la seguridad de la app.

Las demás plantillas (`home.html`, `new-game.html`, `about.html`) las escribimos con el mismo patrón: `{{ define "title" }}` + `{{ define "content" }}`, sin nada nuevo conceptualmente. `templates/errors/404.html` y `500.html` son la excepción que decidimos aparte: **no** dependen de `base.html` — cada uno define su propio documento HTML completo (`{{ define "404" }}...</html>{{ end }}`), porque se ejecutan a través de `errorTemplates`/`handlerError`, no a través de `renderTemplate`.

**Así queda `templates/base.html` completo:**

```html
{{ define "base" }}
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{{ template "title" . }}</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-9ndCyUaIbzAi2FUVXJi0CjmCapSmO7SnpJef0486qhLnuZ2cdeRhO02iuK6FUUVM" crossorigin="anonymous">
    <link rel="stylesheet" href="/static/css/styles.css">
</head>
<body>

    <header>
        <div class="container">
            <div class="row">
                <div class="d-flex justify-content-between align-items-center">
                    <div class="logo">
                        <a href="/">RPS</a>
                    </div>
                    <nav>
                        <a href="/new">Nuevo</a>
                        <a href="/about">About</a>
                    </nav>
                </div>
            </div>
        </div>
    </header>

    {{block "content" .}}

    {{end}}

    <footer class="bg-light text-center py-4">
        <p class="mb-0">Creado por ROELCODE &copy; 2023</p>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js" integrity="sha384-geWF76RCwLtnZ8qwWowPQNguL3RmwHVBC9FhGdlKrxdiJJigb/j/68SIy3Te4Bkz" crossorigin="anonymous"></script>
    <script src="/static/js/main.js"></script>
</body>
</html>
{{ end }}
```


**Así queda `templates/game.html` completo:**

```html
{{ define "title" }} RPS web - Jugar {{ end }}

{{ define "content" }}

<section>
    <div class="container">
        <div class="row">
            <div class="col py-5 text-center">
                <h2>{{ .Name }}</h2>
                <p class="fw-bold" id="player_score">0</p>
                <div class="d-grid gap-2 card p-3">
                    <button class="btn btn-outline-success" onclick="choose(0);">
                        <img src="/static/img/hand_rock.png" alt="hand_rock" width="50" class="img-fluid">
                        <span class="fw-bold">Piedra</span>
                    </button>
                    <button class="btn btn-outline-success" onclick="choose(1);">
                        <img src="/static/img/hand_paper.png" alt="hand_rock" width="50" class="img-fluid">
                        <span class="fw-bold">Papel</span>
                    </button>
                    <button class="btn btn-outline-success" onclick="choose(2);">
                        <img src="/static/img/hand_scissors.png" alt="hand_rock" width="50" class="img-fluid">
                        <span class="fw-bold">Tijera</span>
                    </button>
                </div>
            </div>
            <div class="col py-5 text-center">
                <h2>Computadora</h2>
                <p class="fw-bold" id="computer_score">0</p>
                <div class="card p-3">
                    <div class="d-flex justify-content-center">
                        <img src="/static/img/reload_icon.png" id="img_computer" alt="reload_icon" width="200" class="img-fluid">
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>

<section>
    <div class="container">
        <div class="row">
            <h2>Resultados</h2>
            <ul class="list-group list-group-flush"> 
                <li class="list-group-item" id="player_choice">&nbsp;</li>
                <li class="list-group-item" id="computer_choice">&nbsp;</li>
                <li class="list-group-item text-danger" id="round_result">&nbsp;</li>
                <li class="list-group-item text-success" id="round_message">&nbsp;</li>
            </ul>
        </div>
        <div class="row text-center">
            <div class="col py-3">
                <a href="/new" class="btn btn-success btn-lg">Nuevo juego</a>
            </div>
        </div>
    </div>
</section>

{{ end }}
```


**Así queda `templates/home.html` completo:**

```html
{{ define "title" }} RPS web - Inicio {{ end }}

{{ define "content" }}

<section class="container py-5">
    <h1 class="display-4 fw-bold py-3 text-center">Bienvenido a Piedra, Papel o Tijera</h1>
    <div class="row">
        <div class="col-md-4">
            <img src="/static/img/rock_icon.png" alt="rock_icon" class="img-fluid">
        </div>
        <div class="col-md-4">
            <img src="/static/img/paper_icon.png" alt="rock_icon" class="img-fluid">
        </div>
        <div class="col-md-4">
            <img src="/static/img/scissors_icon.png" alt="rock_icon" class="img-fluid">
        </div>
    </div>
    <p class="lead text-center fs-2 py-4">Juega contra la computadora</p>
    <p class="text-center">
        <a href="/new" class="btn btn-success btn-lg">Nuevo juego</a>
    </p>
</section>

<section class="container py-5">
    <h2 class="mb-4">¿Cómo se juega?</h2>
    <ol >
    <ol class="list-group list-group-numbered">
        <li class="list-group-item">Crear un juego nuevo.</li>
        <li class="list-group-item">Ingrese su nombre.</li>
        <li class="list-group-item">Empiece a jugar.</li>
    </ol>
</section>

{{ end }}
```


**Así queda `templates/new-game.html` completo:**

```html
{{ define "title" }} RPS web - Nuevo juego {{ end }}

{{ define "content" }}

<section>
    <div class="container">
        <div class="row">
            <h2 class="text-center py-4">Ingrese su nombre</h2>

            <form action="/game" method="post">
                <div class="mb-3">
                    <input type="text" required placeholder="Ingrese su nombre" name="name" id="name" class="form-control">
                </div>
                <div class="d-grid gap-2 py-4">
                    <button type="submit" class="btn btn-success btn-lg">Empezar a juagar</button>
                </div>
            </form>
        </div>
    </div>
</section>

{{ end }}
```


**Así queda `templates/about.html` completo:**

```html
{{ define "title" }} RPS web - About {{ end }}

{{ define "content" }}

<section>
    <div class="container">
        <div class="row">
            <div class="col py-5">
                <h2 class="py-2">Acerca de Alex Roel</h2>
                <p>Soy un apasionado desarrollador web con experiencia en la creación de sitios web interactivos y
                    emocionantes juegos en línea.</p>
                <p>¡Bienvenido a mi página web del juego de Piedra, Papel o Tijera! He creado este juego para brindarte
                    una experiencia divertida y desafiante.</p>
                <p>Como desarrollador web, me enfoco en combinar diseño atractivo con funcionalidad sólida, y me encanta
                    explorar nuevas tecnologías para mejorar la experiencia de usuario.</p>
                <p>Si tienes alguna pregunta o sugerencia sobre el juego o cualquier otro proyecto web, no dudes en
                    contactarme a través de los siguientes enlaces:</p>

                <ul class="py-3">
                    <li><a href="https://www.facebook.com/alexroelcode" target="_blank">Facebook</a></li>
                    <li><a href="https://www.youtube.com/channel/UCEFS_rvehmW2k14Ci_XzTcQ" target="_blank">YouTube</a></li>
                    <li><a href="https://github.com/alexroel" target="_blank">GitHub</a></li>
                </ul>
            </div>
        </div>
    </div>
</section>

{{ end }}
```


**Así queda `templates/errors/404.html` completo:**

```html
{{ define "404" }}
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Error 404 - Página no encontrada</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css">
</head>

<body>
    <div class="container">
        <div class="row justify-content-center">
            <div class="col-md-6 text-center mt-5">
                <h1 class="display-4">Error 404</h1>
                <p class="lead">Lo sentimos, la página que estás buscando no pudo ser encontrada.</p>
                <a href="/" class="btn btn-primary">Ir a la página de inicio</a>
            </div>
        </div>
    </div>
</body>

</html>
{{ end }}
```


**Así queda `templates/errors/500.html` completo:**

```html
{{ define "500" }}
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Error 500 - Error del servidor</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css">
</head>

<body>
    <div class="container">
        <div class="row justify-content-center">
            <div class="col-md-6 text-center mt-5">
                <h1 class="display-4">Error 500</h1>
                <p class="lead">Lo sentimos, ha ocurrido un error en el servidor.</p>
                <a href="/" class="btn btn-primary">Ir a la página de inicio</a>
            </div>
        </div>
    </div>
</body>

</html>

{{ end }}
```


### 5.6 Construimos el cliente

Con las vistas listas, falta la otra mitad del flujo de "jugar una ronda". La agregamos en `static/js/main.js` (junto a `static/css/styles.css` y `static/img/`, las tres carpetas que ves bajo `static/` en la [Entrada 4](#entrada-4-así-fue-creciendo-la-carpeta-del-proyecto)): el JavaScript que llama a `/play` sin recargar la página.

```js
let imgArray = [
    "/static/img/hand_rock.png",
    "/static/img/hand_paper.png",
    "/static/img/hand_scissors.png"
];
function choose(x) {
    fetch("/play?c=" + x)
    .then(response => response.json())
    .then(data => {

        if (x == 0) {
            document.getElementById("player_choice").innerHTML = "El jugador eligió PIEDRA.";
        }else if (x == 1) {
            document.getElementById("player_choice").innerHTML = "El jugador eligió PAPEL.";
        } else {
            document.getElementById("player_choice").innerHTML = "El jugador eligió TIJERA.";
        }

        document.getElementById("player_score").innerHTML = data.player_score;
        document.getElementById("computer_score").innerHTML = data.computer_score;

        document.getElementById("computer_choice").innerHTML = data.computer_choice;
        document.getElementById("round_result").innerHTML = data.round_result;
        document.getElementById("round_message").innerHTML = data.message;

        var imgElement = document.getElementById("img_computer");
        imgElement.src = imgArray[data.computer_choice_int];
    })
}
```

Le ponemos a cada botón de `game.html` un `onclick="choose(0)"` / `choose(1)` / `choose(2)`. `choose(x)` hace un `fetch` **GET** a `/play?c=x` (el handler `Play` de [5.4](#54-a-continuación-levantamos-el-servidor-http)), interpreta la respuesta como JSON, y actualiza el DOM a mano por `id` — sin ningún framework de frontend. Dejamos anotada la correspondencia exacta entre las claves que se leen acá (`data.player_score`, `data.computer_choice`, `data.computer_choice_int`...) y los struct tags `json:"..."` que definimos en `rps.Round`: si se cambia un tag en Go sin actualizar este archivo, el juego se rompe silenciosamente (`data.algo` sería `undefined` en JS, sin ningún error visible).

`static/css/styles.css` lo dejamos como un puñado de reglas para el header/nav; el resto del estilo viene de Bootstrap 5 vía CDN, cargado en `base.html`.

**Así queda `static/js/main.js` completo:**

```js
let imgArray = [
    "/static/img/hand_rock.png",
    "/static/img/hand_paper.png",
    "/static/img/hand_scissors.png"
];
function choose(x) {
    fetch("/play?c=" + x)
    .then(response => response.json())
    .then(data => {

        if (x == 0) {
            document.getElementById("player_choice").innerHTML = "El jugador eligió PIEDRA.";
        }else if (x == 1) {
            document.getElementById("player_choice").innerHTML = "El jugador eligió PAPEL.";
        } else {
            document.getElementById("player_choice").innerHTML = "El jugador eligió TIJERA.";
        }

        document.getElementById("player_score").innerHTML = data.player_score;
        document.getElementById("computer_score").innerHTML = data.computer_score;

        document.getElementById("computer_choice").innerHTML = data.computer_choice;
        document.getElementById("round_result").innerHTML = data.round_result;
        document.getElementById("round_message").innerHTML = data.message;

        var imgElement = document.getElementById("img_computer");
        imgElement.src = imgArray[data.computer_choice_int];
    })
}
```


**Así queda `static/css/styles.css` completo:**

```css
header {
    padding:  20px 0;
    background-color: #ABEBC6;
}

header .logo a {
    text-decoration: none;
    color: #186A3B;
    font-size: 20px;
    font-weight: bold;
}

header nav a {
    text-decoration: none;
    font-weight: bold;
    color: #186A3B;
    margin-left: 10px;
}

header nav a:hover{
    color: #1D8348;
}
```


### 5.7 Conectamos todo en `main.go`

Con el dominio (`rps/`), el servidor (`handlers/`), las vistas (`templates/`) y el cliente (`static/`) ya escritos por separado, falta una sola pieza: `main.go`, en la raíz del proyecto, con `package main`, que es el punto de entrada que los conecta a todos.

```go
package main

import (
	"log"
	"net/http"
	"rpsweb/handlers"

	"github.com/gorilla/mux"
)

func main() {
	router := mux.NewRouter()

	fs := http.FileServer(http.Dir("static"))
	router.PathPrefix("/static/").Handler(http.StripPrefix("/static/", fs))

	router.HandleFunc("/", handlers.Home)
	router.HandleFunc("/new", handlers.NewGame)
	router.HandleFunc("/game", handlers.Game)
	router.HandleFunc("/play", handlers.Play)
	router.HandleFunc("/about", handlers.About)

	router.NotFoundHandler = http.HandlerFunc(handlers.NotFoundHandler)

	port := ":8080"
	server := &http.Server{
		Addr:    port,
		Handler: router,
	}

	log.Printf("Servidor escuchando en http://localhost%s\n", port)
	log.Fatal(server.ListenAndServe())
}
```

> 📘 **Concepto de Go: `func main()` y `package main`.** Todo programa Go ejecutable (a diferencia de una biblioteca) necesita exactamente un `package main` con una función `func main()` sin parámetros ni retorno — es el punto de entrada, análogo al `main` de C o al `if __name__ == "__main__"` de Python, pero obligatorio y único por binario.

> 📘 **Concepto de Go: pasar una función como valor.** `router.HandleFunc("/", handlers.Home)` — fijate que **no** se llama a `handlers.Home()` (con paréntesis), se pasa `handlers.Home` **como valor**, sin invocarla. En Go, las funciones son *first-class values*: se pueden guardar en variables, pasar como argumento, devolver de otra función. `HandleFunc` guarda esa referencia y la invoca él mismo, más tarde, cada vez que llega una petición que matchea esa ruta.

> 📘 **Concepto de Go: `gorilla/mux` vs el router de la stdlib.** Go trae su propio `http.ServeMux` en la biblioteca estándar (perfectamente usable para este proyecto). `gorilla/mux` es una librería externa que agrega funcionalidades que la stdlib no tenía hasta hace poco: variables en la ruta (`/user/{id}`), restricción de rutas por método HTTP (`.Methods("GET")`), subrouters, matching por host, etc. Este proyecto en particular usa muy poco de eso (podría reescribirse con `http.ServeMux` sin gran diferencia), pero es una de las librerías de enrutamiento más comunes en el ecosistema Go y la elegimos también para practicarla.

> 📘 **Concepto de Go: `http.StripPrefix`.** `router.PathPrefix("/static/").Handler(http.StripPrefix("/static/", fs))` — `fs` es un `http.FileServer` apuntando a la carpeta `static/` en disco. Sin `StripPrefix`, una petición a `/static/css/styles.css` haría que el FileServer busque el archivo en `static/static/css/styles.css` (porque le pasa la ruta completa de la URL). `StripPrefix` **remueve** el prefijo `/static/` de la URL antes de pasársela al FileServer, para que busque correctamente en `static/css/styles.css`. Es un patrón que se repite cada vez que se sirven estáticos bajo un prefijo.

> 📘 **Concepto de Go: `http.Server` como struct configurable.** En vez de usar el atajo `http.ListenAndServe(":8080", router)`, construimos explícitamente un `&http.Server{Addr: port, Handler: router}`. El resultado es el mismo acá, pero esta forma es la que permite (más adelante, como mejora) configurar `ReadTimeout`, `WriteTimeout`, `IdleTimeout`, o llamar `server.Shutdown(ctx)` para un apagado ordenado — cosas que el atajo `http.ListenAndServe` no deja controlar.

> 📘 **Concepto de Go: `log.Fatal`.** `log.Fatal(server.ListenAndServe())` — `ListenAndServe` **bloquea** mientras el servidor corre y solo devuelve un `error` cuando el servidor se detiene (por ejemplo, si el puerto ya está en uso). `log.Fatal` imprime ese error y llama internamente a `os.Exit(1)`, terminando el proceso inmediatamente — a diferencia de `panic`, no ejecuta `defer`s pendientes. Para un `main` tan simple está bien; en un servidor más grande con recursos que cerrar (conexiones a DB, etc.) convendría capturar el error y hacer una salida más controlada.

### 5.8 Configuramos la recarga en caliente

Con la aplicación ya funcionando de punta a punta, lo último que agregamos para hacer más cómodo el día a día es `.air.toml`, otro archivo en la raíz del proyecto (junto a `main.go` y `go.mod`), con la configuración de recarga automática:

```toml
[build]
  bin = "./tmp/main"
  cmd = "go build -o ./tmp/main ."
  include_ext = ["go", "tpl", "tmpl", "html"]
  exclude_regex = ["_test.go"]
```

Esto no es Go, es configuración de [air](https://github.com/cosmtrek/air), una herramienta externa que vigila cambios en archivos `.go`/`.html` y recompila + reinicia el binario automáticamente. Notamos que **no** hace falta vigilar `static/js/main.js` para que los cambios ahí se reflejen: como esos archivos se sirven directamente desde disco vía `http.FileServer` (nunca se compilan al binario), un simple refresco del navegador ya los recoge — a diferencia de los `.go`, que sí necesitan recompilar el binario.

El recorte de arriba muestra solo las claves que más nos importan; `air init` genera bastantes más, casi todas con su valor por defecto.

**Así queda `.air.toml` completo:**

```toml
root = "."
testdata_dir = "testdata"
tmp_dir = "tmp"

[build]
  args_bin = []
  bin = "./tmp/main"
  cmd = "go build -o ./tmp/main ."
  delay = 0
  exclude_dir = ["assets", "tmp", "vendor", "testdata"]
  exclude_file = []
  exclude_regex = ["_test.go"]
  exclude_unchanged = false
  follow_symlink = false
  full_bin = ""
  include_dir = []
  include_ext = ["go", "tpl", "tmpl", "html"]
  include_file = []
  kill_delay = "0s"
  log = "build-errors.log"
  poll = false
  poll_interval = 0
  rerun = false
  rerun_delay = 500
  send_interrupt = false
  stop_on_error = false

[color]
  app = ""
  build = "yellow"
  main = "magenta"
  runner = "green"
  watcher = "cyan"

[log]
  main_only = false
  time = false

[misc]
  clean_on_exit = false

[screen]
  clear_on_rebuild = false
  keep_scroll = true
```


### 5.9 Y, mucho después, migramos a Go 1.26.4

El proyecto queda terminado y funcionando sobre Go 1.20 durante un buen tiempo. Cuando volvemos a retomarlo, decidimos ponerlo al día con la última versión de Go disponible en el entorno, así que documentamos acá el procedimiento tal cual lo seguimos:

1. **Confirmamos qué versión de Go tenemos instalada** con `go version`, que reporta `go1.26.4 linux/amd64` — ya está disponible en el entorno, así que no hace falta instalar ni descargar ningún toolchain nuevo.
2. **Revisamos el código en busca de APIs deprecadas o eliminadas** entre Go 1.20 y 1.26 que puedan afectarnos. Al ser un proyecto chico que solo usa `net/http`, `html/template`, `encoding/json`, `math/rand`, `strconv` y `log` (todos paquetes estables de la stdlib) más `gorilla/mux`, no encontramos nada que romper.
3. **Actualizamos la directiva `go` de `go.mod`**, de `go 1.20` a `go 1.26.4`:

   ```diff
   -go 1.20
   +go 1.26.4
   ```

   Elegimos declarar la versión completa (`1.26.4`, no solo `1.26`) porque desde Go 1.21 esa directiva también participa en la selección automática de toolchain (ver el concepto en [5.1](#51-primero-arrancamos-el-módulo)) — declararla con precisión evita ambigüedad sobre qué build exacta esperamos.
4. **Verificamos que todo siga compilando y pasando las pruebas** con la secuencia habitual:

   ```bash
   go build -o ./tmp/main .
   go vet ./...
   go test ./...
   ```

   Los tres comandos terminan sin errores — incluido el mismo `go test ./rps -v` que ya conocemos de [5.3](#53-después-le-pusimos-una-prueba-a-medias), con el mismo resultado de siempre (recordá que ese test nunca falla, así que un `PASS` acá no es una garantía fuerte, solo confirma que nada explota).
5. **No tocamos ningún otro archivo**: `go.sum` no cambia porque la única dependencia (`gorilla/mux v1.8.0`) no se toca, y ningún import de la stdlib usado en este proyecto cambia de forma incompatible entre 1.20 y 1.26.

> 📘 **Concepto de Go: qué es (y qué no es) una migración de versión de lenguaje.** Subir el número de la directiva `go` en `go.mod` no "actualiza" el código — solo declara qué nivel de compatibilidad del lenguaje y la stdlib asume el módulo, y qué toolchain mínimo hace falta para compilarlo. El trabajo real de una migración es verificar que ningún comportamiento en el que confiaba el código haya cambiado entre versiones (deprecaciones, cambios de default, nuevas reglas del compilador) — acá ese trabajo es simple porque el proyecto es pequeño y solo usa APIs muy estables, pero en proyectos más grandes conviene revisar las [release notes](https://go.dev/doc/devel/release) de cada versión intermedia, no solo la de destino.

Con esto, la bitácora de construcción queda cerrada por ahora — lo que sigue son secciones de balance: qué patrones aplicamos, qué buenas prácticas nos faltan, qué riesgos de seguridad quedan abiertos, y qué anotamos para retomar más adelante.

## Entrada 6. Cómo levantar el proyecto hoy

```bash
# Ejecutar directamente
go run main.go

# o con recarga en caliente durante desarrollo
air

# Compilar un binario
go build -o ./tmp/main .

# Correr los tests
go test ./...
```

Abrí `http://localhost:8080`.

## Entrada 7. Los patrones que aplicamos (y los que dejamos pendientes)

### 7.1 Los que ya quedan aplicados

| Patrón | Dónde | Descripción |
|---|---|---|
| **Front Controller** | `main.go` + `mux.Router` | Un único punto de entrada despacha todas las peticiones a los handlers correspondientes. |
| **MVC (simplificado)** | `rps` (Model) / `templates` (View) / `handlers` (Controller) | Separación entre lógica de negocio, presentación y orquestación HTTP — ver [5.2](#52-luego-escribimos-el-dominio-del-juego) y [5.4](#54-a-continuación-levantamos-el-servidor-http). |
| **Composición de plantillas** | `base.html` + `{{ block "content" }}` | El layout define la estructura común y cada vista "rellena" el bloque variable — ver [5.5](#55-diseñamos-las-plantillas). |

### 7.2 Los que anotamos para aplicar más adelante

| Patrón | Por qué aplicarlo | Dónde encajaría |
|---|---|---|
| **Inyección de dependencias vía struct** | Reemplazar las variables globales (`player`, plantillas re-parseadas por request) por un `struct Server { templates *template.Template; store SessionStore }` cuyos métodos sean los handlers. Elimina el estado global compartido explicado en [5.4](#54-a-continuación-levantamos-el-servidor-http). | `handlers/` |
| **Repository** | Si se agrega persistencia (historial, leaderboard), aislar el acceso a datos detrás de una interfaz. | nueva capa `repository/` |
| **Strategy** | Si se agregan niveles de dificultad o distintos "bots", extraer la elección de jugada de la CPU a una interfaz intercambiable. | `rps/` |
| **Middleware chain** | Logging, recuperación de pánico, cabeceras de seguridad como middlewares sobre el router (`router.Use(...)`). | `main.go` |

## Entrada 8. Buenas prácticas: balance hasta ahora

### 8.1 Lo que ya aplicamos

- Escapado automático de HTML vía `html/template` ([5.4](#54-a-continuación-levantamos-el-servidor-http), [5.5](#55-diseñamos-las-plantillas)).
- Separación de responsabilidades por paquete: `rps` no depende de `net/http`.
- [SRI](https://developer.mozilla.org/docs/Web/Security/Subresource_Integrity) en los scripts/CSS cargados desde el CDN de Bootstrap.

### 8.2 Lo que nos falta aplicar

- **Parsear las plantillas una sola vez al arrancar** en vez de en cada request ([5.4](#54-a-continuación-levantamos-el-servidor-http)).
- **Restringir métodos HTTP por ruta** (`router.HandleFunc("/game", handlers.Game).Methods("GET", "POST")`).
- **Timeouts explícitos y apagado ordenado** en `http.Server` ([5.7](#57-conectamos-todo-en-maingo)).
- **Configuración por variables de entorno** (puerto, modo debug).
- **`go:embed`** para empaquetar `templates/` y `static/` dentro del binario.
- **Cache-busting de assets estáticos** — evita servir JS/CSS obsoleto tras un deploy.
- **Linting** (`go vet`, `staticcheck`/`golangci-lint`) e integración continua.

## Entrada 9. Seguridad: lo que cuidamos y lo que falta

### 9.1 Medidas que ya quedan presentes

- Auto-escapado de HTML (`html/template`), ver [5.4](#54-a-continuación-levantamos-el-servidor-http)/[5.5](#55-diseñamos-las-plantillas).
- SRI en dependencias de CDN.
- Páginas de error genéricas (no exponen trazas internas).

### 9.2 Riesgos que quedan abiertos

| Riesgo | Detalle | Impacto |
|---|---|---|
| **Estado global mutable y sin sincronización** | `player.Name`, `rps.ComputerScore`, `rps.PlayerScore` compartidos entre goroutines sin `mutex` — ver el análisis completo en [5.4](#54-a-continuación-levantamos-el-servidor-http). | Con varios usuarios simultáneos, nombre y marcador se mezclan entre sesiones. El problema más serio de la app hasta ahora. |
| **Sin gestión de sesión** | No hay cookies ni tokens. | Cualquier usuario puede ver/afectar el estado de otro. |
| **Validación de entrada débil en `/play`** | `strconv.Atoi` ignora el error ([5.4](#54-a-continuación-levantamos-el-servidor-http)); un valor inválido se convierte silenciosamente en `0`. | Comportamiento incorrecto silencioso ante entradas inválidas. |
| **Sin cabeceras de seguridad** | No hay `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, etc. | Superficie de ataque mayor a la necesaria. |
| **Sin protección CSRF** | El formulario `POST /game` no usa token CSRF. | Bajo impacto hoy (sin acción sensible), relevante si se agrega autenticación. |
| **Sin HTTPS/TLS** | Servidor HTTP plano en `:8080`, pensado para desarrollo local. | No apto para exponerse directamente a internet. |
| **Rutas de assets relativas (ya corregido)** | Las plantillas referenciaban `static/js/main.js` en vez de `/static/js/main.js`; dependiendo de la URL activa, el script podía no cargar y dejar los botones sin funcionalidad. | Corregido: todas las referencias son absolutas ahora. |
| **`http.Redirect` sin `return` (ya corregido)** | Ver el análisis completo en [5.4](#54-a-continuación-levantamos-el-servidor-http). | Corregido con un `return` explícito. |

### 9.3 Lo que anotamos para hacer

1. Reemplazar el estado global por **sesiones por cliente** (cookie firmada + `gorilla/sessions`, o un store protegido por `mutex`/`sync.Map` indexado por session ID).
2. Validar explícitamente `c` en `/play` (rango `0-2`) y responder `400` ante valores inválidos.
3. Middleware de cabeceras de seguridad.
4. Protección CSRF si se agregan acciones sensibles.
5. Proxy inverso con TLS en producción (Caddy/nginx/Traefik).
6. Ejecutar `go test ./... -race` regularmente (ver [5.4](#54-a-continuación-levantamos-el-servidor-http)).

## Entrada 10. Testing: dónde quedamos parados

### 10.1 Los tests que ya existen y cómo correrlos

```bash
go test ./...
go test ./rps -v
go test ./rps -run TestPlayRound -v
go test ./... -race
go test ./... -cover
```

### 10.2 Las limitaciones que dejamos anotadas

Como queda registrado en [5.3](#53-después-le-pusimos-una-prueba-a-medias), `rps_test.go` nunca falla, porque no compara nada — solo imprime. Tampoco existen todavía tests para `handlers/` ni tests end-to-end.

### 10.3 Cómo se vería un test real (para comparar)

```go
func TestPlayRound_JugadorGana(t *testing.T) {
	// Si pudiéramos inyectar la jugada de la CPU (hoy PlayRound la genera
	// internamente con rand.Intn, lo que la hace no determinística),
	// el test se vería así:
	got := PlayRound(PAPER) // asumiendo que la CPU jugó ROCK
	if got.RoundResult != "¡El jugador gana!" {
		t.Errorf("esperaba que ganara el jugador, obtuve %q", got.RoundResult)
	}
}
```

La diferencia clave con el test actual: **hay una comparación (`if got.X != esperado`) que llama a `t.Errorf` si no se cumple.** Para que este test fuera realmente determinístico, `PlayRound` necesitaría recibir la jugada de la computadora como parámetro (o una función generadora inyectable) en vez de llamar a `rand.Intn` internamente — un cambio de diseño típico para hacer código "testeable": separar la generación de aleatoriedad de la lógica que la consume.

También anotamos que conviene agregar tests de `handlers/` con `net/http/httptest`:

```go
req := httptest.NewRequest("GET", "/play?c=0", nil)
w := httptest.NewRecorder()
handlers.Play(w, req)
// afirmar w.Code == 200, w.Header().Get("Content-Type"), y deserializar w.Body
```

## Entrada 11. Lo que anotamos para más adelante (roadmap)

| Prioridad | Mejora | Motivo |
|---|---|---|
| Alta | Reemplazar estado global por sesión por cliente | Corrige el bug de concurrencia de [5.4](#54-a-continuación-levantamos-el-servidor-http) |
| Alta | Tests de dominio con aserciones reales + tests de handlers | El test actual no falla nunca ([5.3](#53-después-le-pusimos-una-prueba-a-medias)) |
| Media | Middleware de logging, recuperación de pánico, cabeceras de seguridad | Robustez y seguridad en producción |
| Media | `go:embed` + parseo de plantillas una sola vez al inicio | Un solo binario desplegable, menos I/O por request |
| Media | Configuración por variables de entorno + graceful shutdown | Preparar la app para contenedores/orquestadores |
| Media | Dockerfile + CI (lint + test + build) | Onboarding y detección temprana de regresiones |
| Baja | Persistencia de historial/leaderboard detrás de un `Repository` | Nuevas funcionalidades sin acoplar handlers a SQL |
| Baja | Multijugador en tiempo real (WebSockets) | Extensión funcional |
| Baja | Internacionalización | Hoy todo el texto está hardcodeado en español |
| Baja | Accesibilidad (ARIA, navegación por teclado) | Inclusión |
| Baja | Cache-busting de assets estáticos | Evita servir JS/CSS obsoleto tras deploys |

## Entrada 12. Referencias que fuimos consultando

- [README.md](../README.md) del proyecto.
- [gorilla/mux](https://github.com/gorilla/mux)
- [Paquete `html/template` (Go stdlib)](https://pkg.go.dev/html/template)
- [Paquete `net/http` (Go stdlib)](https://pkg.go.dev/net/http)
- [Notas de versión de Go](https://go.dev/doc/devel/release) — consultadas al migrar a 1.26.4 en [5.9](#59-y-mucho-después-migramos-a-go-1264)
- [A Tour of Go](https://go.dev/tour/) — para reforzar los conceptos marcados con 📘
- [Effective Go](https://go.dev/doc/effective_go) — guía oficial de idiomas de Go
- [air — live reload para Go](https://github.com/cosmtrek/air)
- [Subresource Integrity (MDN)](https://developer.mozilla.org/docs/Web/Security/Subresource_Integrity)
- [CLAUDE.md](../CLAUDE.md) — guía de arquitectura orientada a agentes de IA que trabajen en este repo.
