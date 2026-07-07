# Guía de Desarrollo — RPS Web (Piedra, Papel o Tijera)

Esta guía está pensada como si fuera un instructor de Go explicándote **esta aplicación real, línea por línea**, asumiendo que estás aprendiendo el lenguaje. No solo vas a ver *qué* hace cada archivo, sino *por qué* Go te obliga (o te invita) a escribirlo así, qué concepto del lenguaje está en juego, y qué trampas típicas de principiante aparecen en el camino.

Cada vez que aparezca un concepto nuevo de Go lo vas a ver marcado así:

> 📘 **Concepto de Go:** explicación del concepto, aislada del código concreto, para que la puedas reutilizar en cualquier otro programa.

## Índice

- [1. Introducción](#1-introducción)
- [2. Stack tecnológico](#2-stack-tecnológico)
- [3. Arquitectura](#3-arquitectura)
  - [3.1 Diagrama de arquitectura actual](#31-diagrama-de-arquitectura-actual)
  - [3.2 Capas de la aplicación](#32-capas-de-la-aplicación)
  - [3.3 Flujo de una petición (secuencia)](#33-flujo-de-una-petición-secuencia)
  - [3.4 Máquina de estados de la partida](#34-máquina-de-estados-de-la-partida)
- [4. Estructura de carpetas](#4-estructura-de-carpetas)
- [5. Recorrido del código, archivo por archivo](#5-recorrido-del-código-archivo-por-archivo)
  - [5.1 `go.mod` — el módulo](#51-gomod--el-módulo)
  - [5.2 `rps/rps.go` — el dominio del juego](#52-rpsrpsgo--el-dominio-del-juego)
  - [5.3 `rps/rps_test.go` — testing en Go](#53-rpsrps_testgo--testing-en-go)
  - [5.4 `handlers/handlers.go` — el servidor HTTP](#54-handlershandlersgo--el-servidor-http)
  - [5.5 `templates/*.html` — el motor de plantillas](#55-templateshtml--el-motor-de-plantillas)
  - [5.6 `static/js/main.js` y `static/css/styles.css` — el cliente](#56-staticjsmainjs-y-staticcssstylescss--el-cliente)
  - [5.7 `main.go` — armando todo](#57-maingo--armando-todo)
  - [5.8 `.air.toml` — recarga en caliente](#58-airtoml--recarga-en-caliente)
- [6. Cómo levantar el proyecto](#6-cómo-levantar-el-proyecto)
- [7. Patrones de diseño](#7-patrones-de-diseño)
- [8. Buenas prácticas](#8-buenas-prácticas)
- [9. Seguridad](#9-seguridad)
- [10. Testing](#10-testing)
- [11. Mejoras futuras (roadmap)](#11-mejoras-futuras-roadmap)
- [12. Referencias](#12-referencias)

---

## 1. Introducción

RPS Web es una aplicación Go que sirve páginas HTML renderizadas en el servidor y expone un único endpoint JSON (`/play`) que el JavaScript del cliente consume para jugar cada ronda sin recargar la página. No usa base de datos ni sesiones: el estado vive en memoria, en variables de paquete, mientras el proceso está corriendo.

Es un programa pequeño (menos de 200 líneas de Go en total), pero toca casi todos los conceptos que necesitas dominar para escribir un backend HTTP en Go: paquetes, structs, slices, control de flujo, manejo de errores, el paquete `net/http`, plantillas HTML, JSON, y — muy importante — un par de errores reales de concurrencia y de manejo de respuestas HTTP que ya corregimos y que te van a servir de lección.

## 2. Stack tecnológico

| Capa | Tecnología | Notas |
|---|---|---|
| Lenguaje | Go 1.20+ | `go.mod` declara `go 1.20` |
| Enrutador HTTP | [gorilla/mux](https://github.com/gorilla/mux) v1.8.0 | única dependencia externa |
| Renderizado de vistas | `html/template` (stdlib) | escapado automático de HTML |
| Frontend | HTML + Bootstrap 5 (CDN) + JavaScript vanilla | sin build step, sin framework SPA |
| Comunicación cliente-servidor | `fetch` a un endpoint JSON (`/play`) | resto de la navegación es SSR clásico |
| Archivos estáticos | `net/http.FileServer` | sirve `static/` bajo el prefijo `/static/` |
| Live reload en desarrollo | [air](https://github.com/cosmtrek/air) | configurado en `.air.toml` |
| Testing | `testing` (stdlib) | ver limitaciones en [sección 10](#10-testing) |

## 3. Arquitectura

### 3.1 Diagrama de arquitectura actual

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

### 3.2 Capas de la aplicación

| Capa | Ubicación | Responsabilidad |
|---|---|---|
| **Entrada / infraestructura** | `main.go` | Crea el router, registra rutas, sirve estáticos, arranca el servidor HTTP. |
| **Presentación / controlador** | `handlers/handlers.go` | Recibe requests HTTP, coordina el dominio, renderiza plantillas, gestiona el flujo entre pantallas. |
| **Vista** | `templates/*.html` | Plantillas HTML con `html/template`, layout compartido (`base.html`) + bloques (`content`, `title`). |
| **Dominio / lógica de negocio** | `rps/rps.go` | Reglas del juego, jugada de la computadora, cálculo de resultado y marcador. |
| **Assets estáticos** | `static/` | CSS, JS del cliente e imágenes; servidos tal cual. |

### 3.3 Flujo de una petición (secuencia)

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

### 3.4 Máquina de estados de la partida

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

## 4. Estructura de carpetas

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

## 5. Recorrido del código, archivo por archivo

Vamos a recorrer el código **en el orden en que conviene aprenderlo**, no necesariamente en el orden en que Go lo ejecuta: primero el dominio (Go puro, sin nada de web), después el servidor HTTP, después las vistas, y al final `main.go`, que es literalmente pegamento entre todo lo anterior.

### 5.1 `go.mod` — el módulo

```go
module rpsweb

go 1.20

require github.com/gorilla/mux v1.8.0
```

> 📘 **Concepto de Go: módulos.** Desde Go 1.11, todo proyecto Go es un *módulo*: una unidad versionada de código con su propio árbol de dependencias. `go.mod` es el manifiesto — declara el **nombre del módulo** (`rpsweb`, que es el prefijo que vas a usar para importar tus propios paquetes, por ejemplo `import "rpsweb/rps"`), la **versión mínima del lenguaje** que necesita (`go 1.20` — no es la versión del compilador instalado, sino el nivel de compatibilidad del código), y sus **dependencias externas** (`require`). El archivo hermano `go.sum` guarda los hashes criptográficos de esas dependencias para verificar que nadie las alteró entre builds — nunca lo edites a mano.

Este proyecto tiene una sola dependencia de terceros: `gorilla/mux`. Todo lo demás (`net/http`, `html/template`, `encoding/json`, `testing`, `math/rand`, `strconv`, `log`) es de la **biblioteca estándar** de Go — otra cosa que vale la pena notar como principiante: Go trae "pilas incluidas" para HTTP, así que muchos proyectos pequeños ni siquiera necesitan un framework web.

### 5.2 `rps/rps.go` — el dominio del juego

Este archivo no importa nada de `net/http`. Es lógica de negocio pura: dado el número que eligió el jugador, calcula quién ganó. Eso es intencional y es una buena práctica que vale la pena imitar: **el dominio no debería saber que existe la web**, así se puede probar y reutilizar sin levantar un servidor.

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

> 📘 **Concepto de Go: paquetes y visibilidad.** `package rps` declara que todo este archivo pertenece al paquete `rps`. Otros archivos en la carpeta `rps/` (como `rps_test.go`) comparten ese mismo paquete y ven directamente sus identificadores internos. Pero desde **fuera** del paquete (por ejemplo desde `handlers`), solo vas a poder acceder a lo que empieza con **mayúscula**: `ROCK`, `PlayRound`, `ComputerScore`... Go no tiene las palabras `public`/`private`: la visibilidad se decide con la primera letra del identificador. `winMessages` (minúscula) es privado del paquete; `PlayRound` (mayúscula) es la API pública.

> 📘 **Concepto de Go: bloques `const`.** El bloque `const (...)` agrupa constantes relacionadas. Aquí no se usa, pero es común ver `iota` dentro de un bloque así para generar `0, 1, 2...` automáticamente; en este caso los valores están escritos a mano porque el comentario junto a cada uno documenta la regla matemática (`(rival + 1) % 3`) que vas a ver más abajo.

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

> 📘 **Concepto de Go: structs.** Un `struct` es un tipo de dato compuesto: un registro con campos con nombre y tipo, como una fila de una tabla. Aquí `Round` agrupa todo lo que necesita el frontend para pintar el resultado de una ronda.

> 📘 **Concepto de Go: struct tags.** El texto entre comillas después de cada campo (`` `json:"message"` ``) es una **struct tag** — metadatos asociados al campo que las bibliotecas pueden leer vía *reflection* (introspección en tiempo de ejecución). El paquete `encoding/json` los usa para decidir el nombre de la clave JSON: sin el tag, `ComputerChoice` se serializaría como `"ComputerChoice"`; con el tag, se serializa como `"computer_choice"`. Esto es lo que le permite a `static/js/main.js` leer `data.computer_choice` en vez de `data.ComputerChoice` — los nombres del JSON los define el tag, no el nombre del campo Go.

> Nota de diseño: `ComputerScore` y `PlayerScore` viajan como `string` en el JSON, no como `int` — más abajo vas a ver que se convierten con `strconv.Itoa` justo antes de construir el `Round`. Funciona, pero es una elección un poco inusual: lo natural en Go sería dejarlos como `int` y dejar que `encoding/json` los serialice como números; el HTML/JS de este proyecto simplemente los inserta como texto (`innerHTML`), así que nunca se nota la diferencia. Si algún día necesitaras hacer aritmética con esos valores en el cliente, tendrías que convertirlos de string a número en JavaScript — un motivo típico para preferir tipos numéricos nativos en el JSON.

```go
// Mensajes para cuando gana
var winMessages = []string{
	"¡Bien echo!",
	"¡Buen trabajo!",
	"Deberías comprar un boleto de lotería",
}
```

(y de forma análoga `loseMessages`, `drawMessages`.)

> 📘 **Concepto de Go: slices.** `[]string{...}` es un *slice* (segmento) de strings — la estructura de "lista" que vas a usar el 90% del tiempo en Go, en vez de arrays de tamaño fijo. Un slice es una vista sobre un array subyacente, con longitud y capacidad; acá simplemente se usa como una lista fija de frases para variar el mensaje mostrado.

```go
// Variables para el puntaje
var ComputerScore, PlayerScore int
```

> 📘 **Concepto de Go: variables de paquete.** Declaradas fuera de cualquier función, `ComputerScore` y `PlayerScore` viven **mientras el proceso esté corriendo**, compartidas por todo el paquete (y, al ser exportadas, por todo el programa). Esto es cómodo para un ejercicio, pero es la raíz del problema de concurrencia más serio de esta app — lo vamos a diseccionar en la [sección 5.4](#54-handlershandlersgo--el-servidor-http) y en [seguridad](#9-seguridad), porque es un error clásico que **todo** desarrollador Go termina cometiendo alguna vez con el servidor HTTP.

Ahora la función central del archivo:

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

> 📘 **Concepto de Go: `:=` vs `var`.** `computerValue := rand.Intn(3)` es *short variable declaration*: declara e inicializa infiriendo el tipo (aquí, `int`) en un solo paso, y **solo se puede usar dentro de una función**. Un poco más abajo, `var computerChoice, roundResult string` declara dos variables del mismo tipo sin inicializarlas explícitamente — reciben el **valor cero** de su tipo (`""` para strings, `0` para números, `false` para bools, `nil` para punteros/slices/mapas/interfaces). No existe el concepto de "variable sin inicializar" o `undefined` en Go: todo valor declarado siempre tiene un estado válido desde el primer instante.

> 📘 **Concepto de Go: `switch` sin fallthrough.** A diferencia de C/JavaScript/Java, el `switch` de Go **no cae al siguiente `case`** por defecto — no necesitas un `break` al final de cada caso. Si de verdad quisieras ese comportamiento, existe la palabra clave explícita `fallthrough`. Esto evita uno de los bugs más comunes de esos otros lenguajes (olvidar el `break`).

> Observación de diseño: fijate que dentro del `switch`, `computerChoiceInt` termina siendo **siempre igual a `computerValue`** (`ROCK` es literalmente `0`, igual que `computerValue` cuando cae en ese case). El `switch` completo solo aporta el texto (`computerChoice`); una versión más corta podría haber sido simplemente `computerChoiceInt := computerValue` sin switch. No es un bug, pero es un buen ejemplo de código un poco más verboso de lo necesario — típico de cuando se escribe primero pensando "un caso a la vez" y no se revisa si se puede simplificar después.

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

> 📘 **Concepto de Go: `math/rand`.** `rand.Intn(3)` devuelve un `int` pseudoaleatorio en `[0, 3)`, es decir `0`, `1` o `2`. Ojo: es un generador **pseudoaleatorio no seguro criptográficamente** (usa una semilla determinística por defecto en versiones antiguas de Go, y desde Go 1.20 se auto-siembra con una fuente aleatoria del sistema operativo). Para un juego está perfecto; para generar tokens de sesión o claves, necesitarías `crypto/rand` en su lugar — otra distinción clásica que un instructor de Go siempre remarca.

> Fijate que `messageInt := rand.Intn(3)` es una tirada **independiente** de `computerValue := rand.Intn(3)`. Es decir, el mensaje mostrado (`"¡Bien echo!"`, `"¡Inténtalo de nuevo!"`, etc.) no tiene ninguna relación con qué jugada hizo la computadora — solo dependen de la misma categoría (ganar/perder/empatar) para elegir de qué slice sacar el texto, pero el índice dentro de ese slice es al azar en cada ronda.

> 📘 **Concepto de Go: el operador módulo `%` con enteros.** `(computerValue+1)%3` es aritmética entera módulo 3: si `computerValue` es `2` (Tijeras), `(2+1)%3 == 0` (Piedra) — es decir, "Piedra vence a Tijeras". La regla `jugador == (computadora+1) % 3` es una forma compacta de codificar las 3 reglas de "quién le gana a quién" sin escribir 6 comparaciones (`if computerValue==ROCK && playerValue==PAPER || ...`). Es una técnica común cuando tus opciones forman un ciclo (piedra→papel→tijera→piedra...).

> 📘 **Concepto de Go: operadores de incremento.** `PlayerScore++` sólo existe como **sentencia**, no como expresión — a diferencia de C/JavaScript, en Go no podés escribir `x = y++` ni usarlo dentro de una expresión. Es una decisión deliberada del diseño del lenguaje para evitar código ambiguo.

> 📘 **Concepto de Go: construir un struct con nombres de campo.** `Round{Message: message, ComputerChoice: computerChoice, ...}` es un *struct literal* con **nombres de campo explícitos** — el orden no importa y el compilador te avisa si te falta un campo obligatorio en structs anidados o cambia la struct en el futuro (no así con el equivalente posicional). Es la forma recomendada de construir structs con más de 2-3 campos.

> 📘 **Concepto de Go: retorno por valor.** `Round` se devuelve **por valor** (no un puntero `*Round`). En Go esto es barato y normal para structs pequeños/medianos: se copia el struct completo al devolverlo, sin indirección ni necesidad de que el garbage collector rastree un puntero. Como regla general: devolvé punteros solo cuando necesitás que el llamador pueda mutar el original, o cuando el struct es grande y copiarlo sale caro.

### 5.3 `rps/rps_test.go` — testing en Go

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

> 📘 **Concepto de Go: el paquete `testing`.** Un archivo termina en `_test.go` y Go lo excluye automáticamente de tu binario final — solo se compila cuando corrés `go test`. Una función de test debe llamarse `TestXxx` (con mayúscula después de `Test`) y recibir `t *testing.T`. Ese `t` es tu handle para reportar fallos: `t.Errorf(...)` marca el test como fallido pero sigue ejecutando; `t.Fatalf(...)` lo aborta ahí mismo.

> ⚠️ **El problema real de este test:** fijate que en ningún lado aparece `t.Errorf` ni `t.Fatalf`. El test llama a `PlayRound` e **imprime** el resultado con `fmt.Printf`, pero nunca **compara** ese resultado contra lo que debería ser. Eso significa que `go test` va a reportar `PASS` incluso si mañana alguien rompe por completo la lógica de victoria/derrota — el test no protege nada, solo te deja ver el resultado si corrés `go test -v`. Es un error de principiante muy común: confundir "el programa no crasheó" con "el programa hizo lo correcto". En la [sección 10](#10-testing) te muestro cómo se vería este mismo test escribiendo aserciones reales.

> 📘 **Concepto de Go: cómo correrlo.** `go test ./rps` compila y ejecuta todos los `TestXxx` del paquete `rps`; agregá `-v` para ver la salida detallada (`fmt.Println`/`fmt.Printf` de cada test) y `-run TestPlayRound` para ejecutar solo ese test por nombre (acepta regex).

### 5.4 `handlers/handlers.go` — el servidor HTTP

Este archivo es donde Go deja de ser "solo un lenguaje" y empieza a ser "un servidor web", gracias a la biblioteca estándar `net/http`.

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

> 📘 **Concepto de Go: `html/template` vs `text/template`.** Go trae *dos* paquetes de plantillas casi idénticos en API. `text/template` no sabe nada de HTML — inserta el texto tal cual. `html/template` sí entiende el contexto (¿estoy dentro de una etiqueta? ¿dentro de un atributo? ¿dentro de `<script>`?) y **escapa automáticamente** cualquier valor insertado con `{{ .Campo }}` para que no pueda inyectar HTML/JS. Este proyecto importa `html/template` — es la elección correcta para renderizar HTML con datos del usuario (como `player.Name`), y es tu primera línea de defensa contra XSS. Si alguna vez ves `text/template` usado para generar HTML en un proyecto real, es una bandera roja.

```go
// Structura para jugador
type Player struct {
	Name string
}

// Creando jugador
var player Player
```

> Igual que en `rps.go`, `player` es una variable de paquete: **un solo `Player` para todo el proceso**, no uno por usuario conectado. Guardá esto en mente, porque lo vamos a explicar en detalle en un momento.

```go
// Controlador de inicio
func Home(w http.ResponseWriter, r *http.Request) {
	restartValue()
	renderTemplate(w, "home.html", nil)
}
```

> 📘 **Concepto de Go: la firma `func(w http.ResponseWriter, r *http.Request)`.** Este es el patrón universal de un *handler* HTTP en Go. `r *http.Request` es un **puntero** a un struct que describe la petición entrante (método, URL, headers, body...) — es puntero porque es un struct pesado y porque en teoría podrías necesitar mutarlo (poco común, pero la firma lo permite). `w http.ResponseWriter` es distinto: no es un struct, es una **interfaz**.

> 📘 **Concepto de Go: interfaces.** Una interfaz en Go es un contrato de métodos, no un tipo concreto. `http.ResponseWriter` es una interfaz con métodos como `Write([]byte) (int, error)`, `WriteHeader(statusCode int)` y `Header() http.Header`. Vos no construís un `ResponseWriter` — el servidor HTTP de Go te pasa uno ya listo (una implementación concreta interna) cada vez que llega una petición, y vos solo llamás a sus métodos para ir escribiendo la respuesta byte a byte. Esta es la razón por la que `Home`, `NewGame`, `Game`, `Play` y `About` **todas tienen exactamente la misma firma**: es el tipo `http.HandlerFunc` que exige el paquete `net/http` para poder registrarlas como manejadoras de una ruta.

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

> 📘 **Concepto de Go: manejo de errores explícito.** `err := r.ParseForm()` seguido de `if err != nil { ... }` es *el* idioma de Go para manejar errores. Go no tiene excepciones (`try/catch`): las funciones que pueden fallar devuelven un valor extra de tipo `error` (una interfaz con un único método, `Error() string`), y sos vos quien decide, explícitamente, qué hacer si no es `nil`. Es más verboso que un `try/catch`, pero hace que **todo punto de falla sea visible** en el código en vez de estar escondido en un `catch` genérico tres niveles más arriba.

> ⚠️ **Este `return` no estaba en el código original — y es la lección más importante de todo el archivo.** Cuando llamás a `http.Redirect(w, r, "/new", http.StatusFound)`, por dentro eso ya llamó a `w.WriteHeader(302)` y escribió el header `Location: /new`. Si tu función **sigue ejecutándose** después de eso (como pasaba acá sin el `return`), vas a llegar a `renderTemplate(w, "game.html", player)`, que intenta escribir *otra* respuesta completa sobre el mismo `ResponseWriter` — encima de una redirección que ya "cerró" conceptualmente la respuesta. Go no te lo impide (podés seguir llamando `w.Write` después de `WriteHeader`), así que el bug no explota con un panic, simplemente produce una respuesta incoherente. La regla general que te tenés que grabar: **todo handler que llama a `http.Redirect`, `http.Error` o escribe una respuesta final, debe terminar ahí mismo con `return`.** El compilador de Go no te obliga a esto (no hay control de flujo que lo garantice), así que es 100% disciplina del programador — un `go vet` no lo detecta, y por eso es tan fácil que se cuele.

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

> 📘 **Concepto de Go: ignorar un valor de retorno con `_`.** `strconv.Atoi` devuelve `(int, error)`. Acá el error se descarta con `_` — significa "sé que esto puede fallar, y decido no comprobarlo". Si `r.URL.Query().Get("c")` viene vacío o no es un número (`""`, `"abc"`, `"999"`), `Atoi` devuelve `0` junto con un error que nunca miramos, así que `playerChoice` termina siendo silenciosamente `0` (Piedra). Sintácticamente es válido Go, pero es un ejemplo de **validación de entrada ausente**: lo correcto sería comprobar el error y devolver `http.StatusBadRequest` si `c` no es válido (ver [sección 9.3](#93-recomendaciones)).

> 📘 **Concepto de Go: `encoding/json` y reflection.** `json.MarshalIndent(result, "", "    ")` toma el struct `Round` y usa *reflection* (inspección de tipos en tiempo de ejecución, vía el paquete `reflect` por debajo) para recorrer sus campos exportados, leer sus struct tags `json:"..."`, y producir `[]byte` con el JSON resultante, indentado con 4 espacios. Fijate el patrón de nuevo: `(out, err) := ...` y luego `if err != nil`.

> 📘 **Concepto de Go: el orden importa — headers antes que el body.** `w.Header().Set("Content-Type", "application/json")` **tiene que** ejecutarse antes de la primera llamada a `w.Write(...)`. En HTTP, los headers van antes que el body; `net/http` en Go modela esto de forma implícita: la primera vez que llamás `w.Write`, si todavía no llamaste `w.WriteHeader` explícitamente, Go dispara automáticamente `WriteHeader(http.StatusOK)` **con los headers que hayas seteado hasta ese momento**, y after eso ya no podés agregar ni cambiar headers. Si invertís el orden (escribís primero y seteás el header después), el header simplemente se ignora sin ningún error visible — otra trampa silenciosa típica de `net/http`.

```go
// Manejo de páginas de error
var errorTemplates = template.Must(template.ParseGlob("templates/**/*.html"))
```

> 📘 **Concepto de Go: `template.Must` y el patrón "panic si falla el arranque".** `ParseGlob` devuelve `(*template.Template, error)`. `Must` es una función helper que recibe ese par y **hace panic si el error no es `nil`** (si no, devuelve el `*template.Template` tal cual). Es un patrón intencional: si tus plantillas no existen o tienen un error de sintaxis, **preferís que el programa no arranque** en vez de arrancar a medias y fallar más tarde en producción con un error confuso. Se usa típicamente solo para inicialización a nivel de paquete (como acá, en una variable global evaluada al cargar el paquete) — nunca dentro de un handler que atiende requests, porque ahí un panic tumbaría esa petición (o el proceso entero, si nadie hace `recover()`).

> ⚠️ **El detalle no tan obvio de `"templates/**/*.html"`:** a diferencia de la sintaxis `**` de globbing de Bash (donde significa "cualquier cantidad de subdirectorios, recursivamente"), el `Glob` de Go (`path/filepath.Glob`, que `ParseGlob` usa por debajo) **no soporta recursividad**. Cada `*` solo matchea dentro de un único segmento de ruta, así que `**` termina comportándose igual que un solo `*` (matchea "cualquier nombre de directorio", una sola vez). En este proyecto **funciona por casualidad**: solo hay un nivel de anidamiento (`templates/errors/404.html` y `templates/errors/500.html`), así que `templates/**/*.html` es equivalente a `templates/*/*.html` y encuentra exactamente esos dos archivos. Si mañana agregás una plantilla de error en `templates/errores/criticos/500.html` (dos niveles), este patrón **no la encontraría**, y `template.Must` fallaría en tiempo de ejecución solo si ese template faltante se ejecuta — o ni siquiera, porque `ParseGlob` no falla por no encontrar algo adicional, solo usa lo que sí matcheó. Vale la pena recordar esta diferencia si venís de Bash/Node.

```go
func handlerError(w http.ResponseWriter, name string, status int) {
	w.WriteHeader(status)
	errorTemplates.ExecuteTemplate(w, name, nil)
}

func NotFoundHandler(w http.ResponseWriter, r *http.Request) {
	handlerError(w, "404", http.StatusNotFound)
}
```

> 📘 **Concepto de Go: ejecutar una plantilla con nombre.** `errorTemplates` contiene *todas* las plantillas que matchearon el glob, cada una identificada por el nombre que le diste con `{{ define "404" }}`. `ExecuteTemplate(w, "404", nil)` le dice "de todo lo que parseaste, ejecutá específicamente la definida como `404`, sin pasarle datos (`nil`)". Contrastá esto con `renderTemplate` (que viene ahora), que ejecuta la plantilla `"base"`.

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

> 📘 **Concepto de Go: `any` (alias de `interface{}`).** El parámetro `data any` acepta **cualquier tipo** — `nil` (para `Home`, `About`), o un `Player` (para `Game`). `any` es el alias introducido en Go 1.18 para `interface{}`, la interfaz vacía (sin métodos), que cualquier tipo satisface automáticamente. Es la forma que tiene Go de decir "no sé ni me importa el tipo concreto, solo pasalo tal cual" — el costo es que perdés chequeo de tipos en tiempo de compilación dentro de la plantilla; si `game.html` espera `.Name` y le pasás `nil`, el error aparece recién al ejecutar la plantilla, no al compilar.

> ⚠️ **Costo de rendimiento a tener en cuenta:** `renderTemplate` llama a `template.ParseFiles` **en cada request**, releyendo y re-parseando los archivos `.html` desde disco cada vez que alguien visita cualquier página. Para un proyecto de aprendizaje con 4-5 páginas no se nota, pero es un antipatrón en producción: lo idiomático es parsear todas las plantillas **una sola vez al arrancar** (como de hecho ya se hace para `errorTemplates`, con `var ... = template.Must(...)` a nivel de paquete) y reutilizar ese `*template.Template` en cada request. La ventaja real de parsear en cada petición es que en desarrollo podés editar un `.html` y ver el cambio sin reiniciar el proceso — un trade-off consciente entre velocidad de iteración y rendimiento, ver [sección 8.2](#82-recomendadas).

```go
// Reiniciar valores
func restartValue() {
	player.Name = ""
	rps.ComputerScore = 0
	rps.PlayerScore = 0
}
```

> Notá que `handlers` puede escribir directamente `rps.ComputerScore = 0` porque ese campo empieza con mayúscula (exportado) — es una variable global de **otro** paquete, mutada desde acá sin ningún método intermediario. Funciona, pero acopla fuertemente ambos paquetes al mismo estado compartido.

#### 🔴 El problema de concurrencia, explicado a fondo

Este es el momento de conectar varios conceptos que viste arriba y entender **por qué** las variables globales (`player`, `rps.ComputerScore`, `rps.PlayerScore`) son un problema real y no solo un detalle académico.

> 📘 **Concepto de Go: el modelo de concurrencia de `net/http`.** Cuando llamás a `http.Server.ListenAndServe()` (lo vas a ver en `main.go`), el servidor lanza **una goroutine nueva por cada conexión entrante**. Una goroutine es un hilo de ejecución extremadamente liviano gestionado por el runtime de Go (no por el sistema operativo directamente) — podés tener decenas de miles corriendo "al mismo tiempo". Esto significa que si **dos usuarios distintos** entran a jugar en el mismo instante, sus dos peticiones a `Play` se ejecutan en **dos goroutines distintas, potencialmente en paralelo** (si hay más de un núcleo de CPU disponible).

Ahora mirá de nuevo `PlayRound`:

```go
} else if playerValue == (computerValue+1)%3 {
	PlayerScore++
	...
```

`PlayerScore++` no es una operación atómica a nivel de máquina: por debajo es "leer el valor actual, sumarle 1, guardar el nuevo valor" — tres pasos. Si dos goroutines ejecutan esas tres operaciones entrelazadas sobre la **misma** variable `PlayerScore` (porque es una variable de paquete, compartida por todo el proceso, no una por usuario), podés perder incrementos: usuario A lee `5`, usuario B lee `5` casi al mismo tiempo, A escribe `6`, B también escribe `6` — un punto se perdió. Eso es una **race condition** (condición de carrera).

Peor aún: como `player.Name` también es una única variable global, si el usuario A y el usuario B están jugando al mismo tiempo, **literalmente comparten el mismo nombre y el mismo marcador** — no hay ningún aislamiento entre sesiones. Esto no es hipotético; es el comportamiento actual y verificable del código.

> 📘 **Concepto de Go: la herramienta `-race`.** Go incluye un detector de condiciones de carrera integrado en el toolchain. Corriendo `go test ./... -race` (o `go run -race main.go`), el runtime instrumenta cada acceso a memoria compartida y te avisa en tiempo de ejecución si detecta una lectura/escritura concurrente sin sincronización — es la forma más directa de *demostrarte a vos mismo* este bug en vez de solo creerlo en abstracto.

La solución idiomática en Go **no** es "prohibir las variables globales" per se, sino: (a) protegerlas con un `sync.Mutex` si de verdad necesitan ser compartidas, o — mejor en este caso — (b) dejar de compartir estado entre usuarios y darle a cada uno su propia porción de estado (por ejemplo, vía cookies de sesión). Lo desarrollamos con más detalle en [seguridad](#9-seguridad) y en el [roadmap](#11-mejoras-futuras-roadmap).

### 5.5 `templates/*.html` — el motor de plantillas

`html/template` no es un lenguaje de programación completo: es deliberadamente limitado (sin efectos secundarios arbitrarios) para que sea seguro ejecutarlo sobre HTML con datos de usuario.

**`templates/base.html`** — el layout compartido:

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

> 📘 **Concepto de Go: `{{ template "title" . }}`.** Esto invoca, *en el punto exacto donde aparece*, otra plantilla llamada `"title"` — que **no está definida en `base.html`**, sino en cada página individual (`home.html`, `game.html`, etc.). El `.` que le pasás es el "dato actual" (el `data any` que llegó a `ExecuteTemplate`); acá se lo estás reenviando tal cual a la sub-plantilla `"title"`.

> 📘 **Concepto de Go: `{{ block "content" . }} ... {{ end }}`.** `block` es azúcar sintáctica que hace dos cosas a la vez: (1) define una plantilla llamada `"content"` con el contenido entre `block` y `end` como *valor por defecto*, y (2) la ejecuta ahí mismo. Como cada página (`game.html`, `home.html`...) también define su propia `{{ define "content" }}`, esa definición **sobreescribe** el contenido por defecto (que acá está vacío) cuando ambos archivos se parsean juntos — que es exactamente lo que hace `renderTemplate` al llamar `template.ParseFiles(baseDir+"base.html", baseDir+name)` con **dos archivos a la vez**. Este es el mecanismo que te da algo parecido a "herencia de plantillas" (como `{% block %}` en Jinja2/Django) sin que Go tenga herencia real de ningún tipo — es composición de plantillas nombradas, no herencia de objetos.

**`templates/game.html`** — un consumidor típico:

```html
{{ define "title" }} RPS web - Jugar {{ end }}

{{ define "content" }}
...
<h2>{{ .Name }}</h2>
...
{{ end }}
```

> `{{ .Name }}` accede al campo `Name` del dato que le llegó a esta ejecución de plantilla — en este caso, el `Player` que `Game` le pasó a `renderTemplate(w, "game.html", player)`. Si el campo no existiera o el dato fuera `nil`, `ExecuteTemplate` devolvería un `error` (que `renderTemplate` sí comprueba, mandando a la página 500).

> 📘 **Concepto de Go: auto-escaping en acción.** Si `player.Name` fuera, por ejemplo, `<script>alert(1)</script>` (un usuario malicioso escribiéndolo en el formulario de `/new`), `html/template` **no** insertaría esa etiqueta tal cual — la escaparía a `&lt;script&gt;alert(1)&lt;/script&gt;`, que el navegador muestra como texto plano en vez de ejecutarlo. Esto pasa automáticamente porque el paquete es `html/template`, no `text/template` — es la razón concreta por la que esa elección de import, que viste en la [sección 5.4](#54-handlershandlersgo--el-servidor-http), importa para la seguridad de la app.

Las demás plantillas (`home.html`, `new-game.html`, `about.html`) siguen el mismo patrón: `{{ define "title" }}` + `{{ define "content" }}`, sin nada nuevo conceptualmente. `templates/errors/404.html` y `500.html` son la excepción: **no** dependen de `base.html` — cada uno define su propio documento HTML completo (`{{ define "404" }}...</html>{{ end }}`), porque se ejecutan a través de `errorTemplates`/`handlerError`, no a través de `renderTemplate`.

### 5.6 `static/js/main.js` y `static/css/styles.css` — el cliente

Esto ya no es Go, pero hay que entenderlo porque es la otra mitad del flujo de "jugar una ronda":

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
        ...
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

Cada botón de `game.html` tiene `onclick="choose(0)"` / `choose(1)` / `choose(2)`. `choose(x)` hace un `fetch` **GET** a `/play?c=x` (el handler `Play` que ya viste), interpreta la respuesta como JSON, y actualiza el DOM a mano por `id` — sin ningún framework de frontend. Notá la correspondencia exacta entre las claves que lee acá (`data.player_score`, `data.computer_choice`, `data.computer_choice_int`...) y los struct tags `json:"..."` que definiste en `rps.Round` — si cambiás un tag en Go sin actualizar este archivo, el juego se rompe silenciosamente (`data.algo` sería `undefined` en JS, sin ningún error visible).

`static/css/styles.css` es solo un puñado de reglas para el header/nav; el resto del estilo viene de Bootstrap 5 vía CDN, cargado en `base.html`.

### 5.7 `main.go` — armando todo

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

> 📘 **Concepto de Go: pasar una función como valor.** `router.HandleFunc("/", handlers.Home)` — fijate que **no** se llama a `handlers.Home()` (con paréntesis), se pasa `handlers.Home` **como valor**, sin invocarla. En Go, las funciones son *first-class values*: podés guardarlas en variables, pasarlas como argumento, devolverlas de otra función. `HandleFunc` guarda esa referencia y la va a invocar él mismo, más tarde, cada vez que llegue una petición que matchee esa ruta.

> 📘 **Concepto de Go: `gorilla/mux` vs el router de la stdlib.** Go trae su propio `http.ServeMux` en la biblioteca estándar (perfectamente usable para este proyecto). `gorilla/mux` es una librería externa que agrega funcionalidades que la stdlib no tenía hasta hace poco: variables en la ruta (`/user/{id}`), restricción de rutas por método HTTP (`.Methods("GET")`), subrouters, matching por host, etc. Este proyecto en particular usa muy poco de eso (podría reescribirse con `http.ServeMux` sin gran diferencia), pero es una de las librerías de enrutamiento más comunes en el ecosistema Go y vale la pena conocerla.

> 📘 **Concepto de Go: `http.StripPrefix`.** `router.PathPrefix("/static/").Handler(http.StripPrefix("/static/", fs))` — `fs` es un `http.FileServer` apuntando a la carpeta `static/` en disco. Sin `StripPrefix`, una petición a `/static/css/styles.css` haría que el FileServer busque el archivo en `static/static/css/styles.css` (porque le pasa la ruta completa de la URL). `StripPrefix` **remueve** el prefijo `/static/` de la URL antes de pasársela al FileServer, para que busque correctamente en `static/css/styles.css`. Es un patrón que vas a repetir cada vez que sirvas estáticos bajo un prefijo.

> 📘 **Concepto de Go: `http.Server` como struct configurable.** En vez de usar el atajo `http.ListenAndServe(":8080", router)`, este código construye explícitamente un `&http.Server{Addr: port, Handler: router}`. Es el mismo resultado acá, pero esta forma es la que te permite (más adelante, como mejora) configurar `ReadTimeout`, `WriteTimeout`, `IdleTimeout`, o llamar `server.Shutdown(ctx)` para un apagado ordenado — cosas que el atajo `http.ListenAndServe` no te deja controlar.

> 📘 **Concepto de Go: `log.Fatal`.** `log.Fatal(server.ListenAndServe())` — `ListenAndServe` **bloquea** mientras el servidor corre y solo devuelve un `error` cuando el servidor se detiene (por ejemplo, si el puerto ya está en uso). `log.Fatal` imprime ese error y llama internamente a `os.Exit(1)`, terminando el proceso inmediatamente — a diferencia de `panic`, no ejecuta `defer`s pendientes. Para un `main` tan simple está bien; en un servidor más grande con recursos que cerrar (conexiones a DB, etc.) preferirías capturar el error y hacer una salida más controlada.

### 5.8 `.air.toml` — recarga en caliente

```toml
[build]
  bin = "./tmp/main"
  cmd = "go build -o ./tmp/main ."
  include_ext = ["go", "tpl", "tmpl", "html"]
  exclude_regex = ["_test.go"]
```

Esto no es Go, es configuración de [air](https://github.com/cosmtrek/air), una herramienta externa que vigila cambios en archivos `.go`/`.html` y recompila + reinicia el binario automáticamente. Notá que **no** necesita vigilar `static/js/main.js` para que los cambios ahí se reflejen: como esos archivos se sirven directamente desde disco vía `http.FileServer` (nunca se compilan al binario), un simple refresco del navegador ya los recoge — a diferencia de los `.go`, que sí necesitan recompilar el binario.

## 6. Cómo levantar el proyecto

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

## 7. Patrones de diseño

### 7.1 Aplicados actualmente

| Patrón | Dónde | Descripción |
|---|---|---|
| **Front Controller** | `main.go` + `mux.Router` | Un único punto de entrada despacha todas las peticiones a los handlers correspondientes. |
| **MVC (simplificado)** | `rps` (Model) / `templates` (View) / `handlers` (Controller) | Separación entre lógica de negocio, presentación y orquestación HTTP — ver [5.2](#52-rpsrpsgo--el-dominio-del-juego) y [5.4](#54-handlershandlersgo--el-servidor-http). |
| **Composición de plantillas** | `base.html` + `{{ block "content" }}` | El layout define la estructura común y cada vista "rellena" el bloque variable — ver [5.5](#55-templateshtml--el-motor-de-plantillas). |

### 7.2 Recomendados / no aplicados aún

| Patrón | Por qué aplicarlo | Dónde encajaría |
|---|---|---|
| **Inyección de dependencias vía struct** | Reemplazar las variables globales (`player`, plantillas re-parseadas por request) por un `struct Server { templates *template.Template; store SessionStore }` cuyos métodos sean los handlers. Elimina el estado global compartido explicado en [5.4](#54-handlershandlersgo--el-servidor-http). | `handlers/` |
| **Repository** | Si se agrega persistencia (historial, leaderboard), aislar el acceso a datos detrás de una interfaz. | nueva capa `repository/` |
| **Strategy** | Si se agregan niveles de dificultad o distintos "bots", extraer la elección de jugada de la CPU a una interfaz intercambiable. | `rps/` |
| **Middleware chain** | Logging, recuperación de pánico, cabeceras de seguridad como middlewares sobre el router (`router.Use(...)`). | `main.go` |

## 8. Buenas prácticas

### 8.1 Aplicadas

- Escapado automático de HTML vía `html/template` ([5.4](#54-handlershandlersgo--el-servidor-http), [5.5](#55-templateshtml--el-motor-de-plantillas)).
- Separación de responsabilidades por paquete: `rps` no depende de `net/http`.
- [SRI](https://developer.mozilla.org/docs/Web/Security/Subresource_Integrity) en los scripts/CSS cargados desde el CDN de Bootstrap.

### 8.2 Recomendadas

- **Parsear las plantillas una sola vez al arrancar** en vez de en cada request ([5.4](#54-handlershandlersgo--el-servidor-http)).
- **Restringir métodos HTTP por ruta** (`router.HandleFunc("/game", handlers.Game).Methods("GET", "POST")`).
- **Timeouts explícitos y apagado ordenado** en `http.Server` ([5.7](#57-maingo--armando-todo)).
- **Configuración por variables de entorno** (puerto, modo debug).
- **`go:embed`** para empaquetar `templates/` y `static/` dentro del binario.
- **Cache-busting de assets estáticos** — evita servir JS/CSS obsoleto tras un deploy.
- **Linting** (`go vet`, `staticcheck`/`golangci-lint`) e integración continua.

## 9. Seguridad

### 9.1 Medidas ya presentes

- Auto-escapado de HTML (`html/template`), ver [5.4](#54-handlershandlersgo--el-servidor-http)/[5.5](#55-templateshtml--el-motor-de-plantillas).
- SRI en dependencias de CDN.
- Páginas de error genéricas (no exponen trazas internas).

### 9.2 Riesgos actuales

| Riesgo | Detalle | Impacto |
|---|---|---|
| **Estado global mutable y sin sincronización** | `player.Name`, `rps.ComputerScore`, `rps.PlayerScore` compartidos entre goroutines sin `mutex` — ver el análisis completo en [5.4](#54-handlershandlersgo--el-servidor-http). | Con varios usuarios simultáneos, nombre y marcador se mezclan entre sesiones. El problema más serio de la app actual. |
| **Sin gestión de sesión** | No hay cookies ni tokens. | Cualquier usuario puede ver/afectar el estado de otro. |
| **Validación de entrada débil en `/play`** | `strconv.Atoi` ignora el error ([5.4](#54-handlershandlersgo--el-servidor-http)); un valor inválido se convierte silenciosamente en `0`. | Comportamiento incorrecto silencioso ante entradas inválidas. |
| **Sin cabeceras de seguridad** | No hay `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, etc. | Superficie de ataque mayor a la necesaria. |
| **Sin protección CSRF** | El formulario `POST /game` no usa token CSRF. | Bajo impacto hoy (sin acción sensible), relevante si se agrega autenticación. |
| **Sin HTTPS/TLS** | Servidor HTTP plano en `:8080`, pensado para desarrollo local. | No apto para exponerse directamente a internet. |
| **Rutas de assets relativas (bug ya corregido)** | Las plantillas referenciaban `static/js/main.js` en vez de `/static/js/main.js`; dependiendo de la URL activa, el script podía no cargar y dejar los botones sin funcionalidad. | Corregido: todas las referencias ahora son absolutas. |
| **`http.Redirect` sin `return` (bug ya corregido)** | Ver el análisis completo en [5.4](#54-handlershandlersgo--el-servidor-http). | Corregido con un `return` explícito. |

### 9.3 Recomendaciones

1. Reemplazar el estado global por **sesiones por cliente** (cookie firmada + `gorilla/sessions`, o un store protegido por `mutex`/`sync.Map` indexado por session ID).
2. Validar explícitamente `c` en `/play` (rango `0-2`) y responder `400` ante valores inválidos.
3. Middleware de cabeceras de seguridad.
4. Protección CSRF si se agregan acciones sensibles.
5. Proxy inverso con TLS en producción (Caddy/nginx/Traefik).
6. Ejecutar `go test ./... -race` regularmente (ver [5.4](#54-handlershandlersgo--el-servidor-http)).

## 10. Testing

### 10.1 Tests existentes y cómo ejecutarlos

```bash
go test ./...
go test ./rps -v
go test ./rps -run TestPlayRound -v
go test ./... -race
go test ./... -cover
```

### 10.2 Limitaciones actuales

Como se explicó en [5.3](#53-rpsrps_testgo--testing-en-go), `rps_test.go` nunca falla, porque no compara nada — solo imprime. Tampoco existen tests para `handlers/` ni tests end-to-end.

### 10.3 Cómo se vería un test real (para comparar)

```go
func TestPlayRound_JugadorGana(t *testing.T) {
	// Si pudieras inyectar la jugada de la CPU (hoy PlayRound la genera
	// internamente con rand.Intn, lo que lo hace no determinístico),
	// el test se vería así:
	got := PlayRound(PAPER) // asumiendo que la CPU jugó ROCK
	if got.RoundResult != "¡El jugador gana!" {
		t.Errorf("esperaba que ganara el jugador, obtuve %q", got.RoundResult)
	}
}
```

La diferencia clave con el test actual: **hay una comparación (`if got.X != esperado`) que llama a `t.Errorf` si no se cumple.** Para que este test sea realmente determinístico, `PlayRound` necesitaría recibir la jugada de la computadora como parámetro (o una función generadora inyectable) en vez de llamar a `rand.Intn` internamente — un cambio de diseño típico para hacer código "testeable": separar la generación de aleatoriedad de la lógica que la consume.

También conviene agregar tests de `handlers/` con `net/http/httptest`:

```go
req := httptest.NewRequest("GET", "/play?c=0", nil)
w := httptest.NewRecorder()
handlers.Play(w, req)
// afirmar w.Code == 200, w.Header().Get("Content-Type"), y deserializar w.Body
```

## 11. Mejoras futuras (roadmap)

| Prioridad | Mejora | Motivo |
|---|---|---|
| Alta | Reemplazar estado global por sesión por cliente | Corrige el bug de concurrencia de [5.4](#54-handlershandlersgo--el-servidor-http) |
| Alta | Tests de dominio con aserciones reales + tests de handlers | El test actual no falla nunca ([5.3](#53-rpsrps_testgo--testing-en-go)) |
| Media | Middleware de logging, recuperación de pánico, cabeceras de seguridad | Robustez y seguridad en producción |
| Media | `go:embed` + parseo de plantillas una sola vez al inicio | Un solo binario desplegable, menos I/O por request |
| Media | Configuración por variables de entorno + graceful shutdown | Preparar la app para contenedores/orquestadores |
| Media | Dockerfile + CI (lint + test + build) | Onboarding y detección temprana de regresiones |
| Baja | Persistencia de historial/leaderboard detrás de un `Repository` | Nuevas funcionalidades sin acoplar handlers a SQL |
| Baja | Multijugador en tiempo real (WebSockets) | Extensión funcional |
| Baja | Internacionalización | Hoy todo el texto está hardcodeado en español |
| Baja | Accesibilidad (ARIA, navegación por teclado) | Inclusión |
| Baja | Cache-busting de assets estáticos | Evita servir JS/CSS obsoleto tras deploys |

## 12. Referencias

- [README.md](../README.md) del proyecto.
- [gorilla/mux](https://github.com/gorilla/mux)
- [Paquete `html/template` (Go stdlib)](https://pkg.go.dev/html/template)
- [Paquete `net/http` (Go stdlib)](https://pkg.go.dev/net/http)
- [A Tour of Go](https://go.dev/tour/) — para reforzar los conceptos marcados con 📘
- [Effective Go](https://go.dev/doc/effective_go) — guía oficial de idiomas de Go
- [air — live reload para Go](https://github.com/cosmtrek/air)
- [Subresource Integrity (MDN)](https://developer.mozilla.org/docs/Web/Security/Subresource_Integrity)
- [CLAUDE.md](../CLAUDE.md) — guía de arquitectura orientada a agentes de IA que trabajen en este repo.
