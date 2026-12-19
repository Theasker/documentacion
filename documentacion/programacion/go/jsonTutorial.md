# Módulo 1: Fundamentos de JSON y tipos de Go

## 1. Objetivos del módulo

Al finalizar este módulo, eres capaz de:

* Comprender la estructura, los tipos de datos y las reglas sintácticas estrictas del formato JSON.
* Mapear objetos JSON a tipos de Go (`string`, `int`, `float64`, `bool`, `struct`, `slice` y `map`).
* Aplicar la regla de visibilidad de Go (identificadores exportados vs. no exportados) y comprender el concepto de *valor cero* (*zero value*).
* Diferenciar cuándo conviene modelar un objeto JSON con un `struct` frente a un `map`, y cuándo usar un `slice` de `struct`.
* Inicializar de forma segura `slices` y `maps` para evitar errores de ejecución (`panic`).
* Utilizar punteros básicos (`&` y `*`) para modificar datos dentro de funciones y prevenir fallos por punteros `nil`.
* Implementar la gestión idiomática de errores en Go mediante el tipo `error`, `errors.New`, `fmt.Errorf` y el patrón `if err != nil`.

---

## 2. Conceptos teóricos detallados

### 2.1. Anatomía del formato JSON

**JSON** (*JavaScript Object Notation*) es un formato textual de intercambio de datos independiente del lenguaje. A diferencia de los diccionarios o listas de Python, JSON impone reglas sintácticas estrictas que el paquete estándar de Go exige cumplir al pie de la letra:

1. **Los 6 tipos de valores admitidos en JSON:**
   * `string`: texto siempre delimitado por **comillas dobles** (`"Madrid"`). Las comillas simples provocan un error de sintaxis.
   * `number`: números enteros o decimales (`42`, `19.95`, `-3.14`). JSON no distingue sintácticamente entre enteros y flotantes.
   * `boolean`: `true` o `false` (siempre en minúsculas).
   * `null`: representa ausencia de valor.
   * `object`: colección de pares clave-valor entre llaves `{ ... }`. Las claves **siempre** son cadenas entre comillas dobles.
   * `array`: lista ordenada de valores entre corchetes `[ ... ]`.
2. **Sin comas finales (*trailing commas*):** no está permitido dejar una coma después del último elemento de un objeto o de un array.

---

### 2.2. Correspondencia entre tipos JSON y Go

Go es un lenguaje compilado y de tipado estático. En lugar de trabajar por defecto con diccionarios dinámicos como en Python, Go favorece modelar los datos conocidos mediante tipos explícitos:

| Tipo en JSON | Tipo habitual en Go | Observaciones |
| :--- | :--- | :--- |
| `"texto"` (`string`) | `string` | Cadenas inmutables codificadas en UTF-8. |
| `42` (`number` entero) | `int` / `int64` | `int` depende de la arquitectura (64 bits en sistemas modernos). |
| `19.95` (`number` decimal) | `float64` | Estándar en Go para números en coma flotante. |
| `true` / `false` (`boolean`) | `bool` | Valores `true` o `false`. |
| `{ ... }` (objeto fijo) | `struct` | Recomendado cuando las claves son conocidas de antemano. |
| `{ ... }` (claves variables) | `map[string]T` | Recomendado cuando las claves son dinámicas y los valores comparten tipo `T`. |
| `[ ... ]` (`array`) | `[]T` (`slice`) | Lista dinámica de elementos de tipo `T`. Para arrays de objetos se usa `[]MiStruct`. |

---

### 2.3. Structs, visibilidad y valor cero

Un **`struct`** es un tipo de dato compuesto que agrupa campos heterogéneos bajo un mismo nombre (equivalente conceptual a una `dataclass` en Python, aunque en Go no existe herencia).

#### Regla de visibilidad (Exported vs. Unexported)
En Go no existen palabras clave como `public` o `private`. La visibilidad se controla únicamente con la **primera letra del identificador**:

* **Mayúscula inicial (`Nombre`, `Precio`):** identificador **exportado** (público). Otros paquetes pueden leerlo y modificarlo.
* **Minúscula inicial (`nombre`, `precio`):** identificador **no exportado** (privado al paquete donde se declara).

**Implicación directa para JSON:** el paquete estándar `encoding/json` es un paquete externo a `package main`. Cualquier campo de un `struct` que empiece por minúscula es invisible para `encoding/json` y será ignorado durante la serialización o deserialización.

#### Valor cero (*Zero Value*)
En Go toda variable declarada sin un valor explícito recibe automáticamente su **valor cero**:
* Numéricos (`int`, `float64`): `0`
* Texto (`string`): `""`
* Booleano (`bool`): `false`
* `slice`, `map` y punteros (`*T`): `nil`

---

### 2.4. Slices y Maps

#### Slices (`[]T`) vs. Arrays (`[N]T`)
* Un **array** (`[3]int`) tiene tamaño fijo y ese tamaño forma parte de su tipo. Apenas se utiliza con JSON.
* Un **slice** (`[]int`) es una estructura dinámica equivalente a `list` en Python. Es la representación estándar de los arrays JSON `[ ... ]`.
* Un slice `nil` (`var s []string`) permite consultar `len(s)` y añadir elementos con `append`. Sin embargo, conviene recordar que `encoding/json` serializa un slice `nil` como `null` y un slice vacío (`[]string{}` o `make([]string, 0)`) como `[]`.

#### Maps (`map[K]V`)
Un **`map`** es una tabla hash de pares clave-valor (equivalente a `dict` en Python). Como en JSON las claves de todo objeto son cadenas de texto, en este contexto se utilizan mapas con clave `string`: `map[string]TipoValor`.

* **¿Cuándo usar `struct` vs. `map` vs. `[]Struct`?**
  * **`struct`:** cuando las claves del objeto JSON son fijas y conocidas, especialmente si tienen tipos distintos (ej. un usuario con nombre, edad y saldo).
  * **`map[string]T`:** cuando las claves son dinámicas o desconocidas de antemano (ej. `{"nvme0": 500, "hdd1": 2000}`) y todos los valores son del mismo tipo `T`.
  * **`[]Struct`:** cuando se diseña una lista de entidades con múltiples atributos o donde importa el orden (ej. `[{"nombre": "nvme0", "capacidad_gb": 500}]`), evitando meter varios datos mezclados dentro de un único `string`.

* **Peligro crítico del `map` en `nil`:**
  Leer de un `map` cuyo valor es `nil` no falla (devuelve el valor cero del tipo valor), pero **escribir en un `map` `nil` provoca un `panic` en tiempo de ejecución**. Siempre debe inicializarse con un literal (`map[string]int{}`) o con `make(map[string]int)` antes de asignar claves.

* **Patrón *comma ok*:**
  Al consultar una clave inexistente en un `map`, Go devuelve el valor cero del tipo valor sin lanzar error. Para distinguir si la clave existía realmente o no, se usa la doble asignación:
  ```go
  valor, existe := mapa[clave]
  ```

---

### 2.5. Punteros básicos y gestión de errores

#### Paso por valor vs. punteros (`&` y `*`)
En Go **todos los argumentos se pasan por valor (por copia)** a las funciones. Si pasas un `struct` a una función, esta trabaja sobre una copia local y los cambios no afectan al original.

Para que una función modifique una variable externa (como ocurre al decodificar JSON en una variable con `json.Unmarshal`), se pasa su dirección en memoria mediante un **puntero**:
* **`&variable`:** obtiene la dirección en memoria de `variable` (genera un puntero de tipo `*T`).
* **`*T`:** tipo puntero a `T`.
* **`*puntero`:** desreferencia el puntero para acceder o modificar el valor almacenado en esa dirección. Con punteros a `struct`, Go permite acceder directamente a los campos con `p.Campo` (equivalente a `(*p).Campo`).
* **Puntero `nil`:** intentar desreferenciar o acceder a un campo de un puntero que vale `nil` provoca un `panic` (*nil pointer dereference*). Siempre debe validarse `if p == nil` **antes** de acceder a cualquier campo.

#### Gestión de errores (`error`)
Go no utiliza excepciones (`try / except`). Los errores son valores devueltos explícitamente por las funciones, normalmente como último valor de retorno (`(resultado, error)` o simplemente `error`).
* Si la operación tuvo éxito, el error devuelto vale **`nil`**.
* Si hubo un fallo, el error es distinto de `nil` y se comprueba inmediatamente con `if err != nil`.

---

## 3. Explicaciones técnicas de funciones, tipos y operadores

### `make(tipo, ...tamaño)`
* **Qué es:** función integrada (*built-in*) de Go para asignar e inicializar tipos de referencia (`slice`, `map`, `chan`).
* **Para qué sirve:** crear un `map` listo para escribir en él o un `slice` con longitud/capacidad inicial concreta (no `nil`).
* **Parámetros:**
  * Para un `map`: `make(map[K]V)` (o `make(map[K]V, capacidadInicial)`).
  * Para un `slice`: `make([]T, longitud)` o `make([]T, longitud, capacidad)`.
* **Valor devuelto:** el `map` o `slice` inicializado.
* **Alternativas:** literales vacíos o con datos, como `map[string]int{}` o `[]string{}`.

### `append(slice, elementos...)`
* **Qué es:** función integrada para añadir elementos al final de un `slice`.
* **Para qué sirve:** hacer crecer dinámicamente un `slice`.
* **Parámetros:** el `slice` original y uno o varios elementos del mismo tipo `T`.
* **Valor devuelto:** un nuevo `slice` que contiene todos los elementos anteriores más los nuevos. Siempre debe reasignarse (`s = append(s, x)`).

### `errors.New(texto)` (paquete `errors`)
* **Qué es:** función de la biblioteca estándar para crear errores simples.
* **Para qué sirve:** construir un valor de tipo `error` con un mensaje estático.
* **Parámetros:** `texto string` (por convención en Go, empieza en minúscula y sin punto final).
* **Valor devuelto:** `error`.

### `fmt.Errorf(formato, args...)` (paquete `fmt`)
* **Qué es:** función de la biblioteca estándar para crear errores con formato.
* **Para qué sirve:** construir un valor de tipo `error` incorporando datos dinámicos (valores, claves, porcentajes, etc.).
* **Parámetros:** cadena de formato y argumentos variables.
* **Valor devuelto:** `error`.
* **Alternativas:** `errors.New` cuando el mensaje no requiere interpolación de variables.

---

## 4. Ejemplos completos y comentados

### Ejemplo 1: Modelado de un objeto JSON con `struct` y valor cero

JSON de referencia:
```json
{
  "id": 101,
  "nombre": "Teclado Mecánico",
  "precio": 89.99,
  "en_stock": true
}
```

```go
package main

import "fmt"

// Todos los campos empiezan por mayúscula (exportados) para que encoding/json pueda verlos.
type Producto struct {
	ID      int
	Nombre  string
	Precio  float64
	EnStock bool
}

func main() {
	// Inicialización indicando explícitamente los nombres de los campos (buena práctica).
	teclado := Producto{
		ID:      101,
		Nombre:  "Teclado Mecánico",
		Precio:  89.99,
		EnStock: true,
	}

	// Los campos omitidos toman automáticamente su valor cero (Precio: 0, EnStock: false).
	raton := Producto{
		ID:     102,
		Nombre: "Ratón Óptico",
	}

	fmt.Println("Producto 1:", teclado.Nombre, "- Precio:", teclado.Precio)
	fmt.Printf("Producto 2 completo: %+v\n", raton)
}
```

---

### Ejemplo 2: Combinación de `struct`, `slice` y `map`

JSON de referencia:
```json
[
  {
    "hostname": "srv-web-01",
    "etiquetas": ["produccion", "nginx"],
    "discos_gb": {
      "nvme0": 500,
      "hdd1": 2000
    }
  }
]
```

```go
package main

import "fmt"

type Servidor struct {
	Hostname  string
	Etiquetas []string       // Array JSON de cadenas
	DiscosGB  map[string]int // Objeto JSON con claves dinámicas y valores enteros
}

func main() {
	srv1 := Servidor{
		Hostname:  "srv-web-01",
		Etiquetas: []string{"produccion", "nginx"},
		DiscosGB: map[string]int{
			"nvme0": 500,
			"hdd1":  2000,
		},
	}

	// Añadimos un elemento al slice y reasignamos el resultado.
	srv1.Etiquetas = append(srv1.Etiquetas, "linux")

	srv2 := Servidor{
		Hostname: "srv-db-01",
		DiscosGB: make(map[string]int), // Obligatorio inicializar antes de asignar claves
	}
	srv2.DiscosGB["ssd0"] = 1000

	// Array de objetos JSON representado como slice de structs.
	flota := []Servidor{srv1, srv2}

	for indice, srv := range flota {
		fmt.Printf("[%d] Servidor: %s | Etiquetas: %v\n", indice, srv.Hostname, srv.Etiquetas)

		// Patrón "comma ok" para comprobar si la clave existe en el map.
		capacidad, existe := srv.DiscosGB["nvme0"]
		if existe {
			fmt.Printf("    -> Tiene nvme0 de %d GB\n", capacidad)
		} else {
			fmt.Println("    -> No tiene disco nvme0")
		}
	}
}
```

---

### Ejemplo 3: Punteros y gestión de errores en funciones

```go
package main

import (
	"errors"
	"fmt"
)

type Producto struct {
	Nombre string
	Precio float64
}

// aplicarDescuento recibe *Producto para modificar el struct original y devuelve error.
func aplicarDescuento(p *Producto, porcentaje float64) error {
	// 1. Comprobar siempre nil antes de acceder a cualquier campo de p.
	if p == nil {
		return errors.New("no se puede aplicar descuento a un producto nulo")
	}

	// 2. Validar reglas de negocio.
	if porcentaje <= 0 || porcentaje > 100 {
		return fmt.Errorf("porcentaje inválido (%.2f%%): debe estar entre 0 y 100", porcentaje)
	}

	// 3. Modificar el campo del struct original a través del puntero.
	p.Precio = p.Precio * (1 - porcentaje/100)
	return nil
}

func main() {
	teclado := Producto{Nombre: "Teclado Mecánico", Precio: 100.0}

	// Pasamos la dirección en memoria usando &.
	err := aplicarDescuento(&teclado, 20)
	if err != nil {
		fmt.Println("Error:", err)
		return
	}
	fmt.Printf("Descuento aplicado -> %+v\n", teclado)

	// Intento con dato inválido: el error se controla sin hacer panic ni alterar el precio.
	err = aplicarDescuento(&teclado, 150)
	if err != nil {
		fmt.Println("Error capturado correctamente:", err)
	}
	fmt.Printf("Precio tras intento fallido -> %+v\n", teclado)
}
```

---

## 5. Errores habituales y buenas prácticas

### Errores habituales
1. **Campos en minúscula en un `struct`:** `encoding/json` ignora silenciosamente los campos no exportados.
2. **Comas finales o comillas simples en JSON:** válidos en Python o JavaScript, pero ilegales en JSON estricto.
3. **Incompatibilidad numérica (`int` vs. `float64`):** declarar un campo como `int` cuando el JSON puede traer decimales como `150.50` provoca error al decodificar.
4. **Escribir en un `map` no inicializado (`nil`):** compila sin avisar, pero lanza un `panic` en tiempo de ejecución al asignar una clave.
5. **Acceder a campos de un puntero antes de comprobar `if p == nil`:** provoca un `panic` por desreferencia de puntero nulo y anula la comprobación posterior.
6. **Confundir error de compilación con `panic`:** olvidar inicializar un `map` o pasar un puntero `nil` son válidos para el compilador y fallan únicamente en ejecución.
7. **Etiquetas de `struct` mal formateadas:** escribir `` `json: campo` `` en lugar de `` `json:"campo"` `` no da error de compilación, pero hace que `encoding/json` ignore la etiqueta.

### Buenas prácticas
* Usa **CamelCase** para nombres de campos en Go (`NombreTienda`, `StockPorSKU`), manteniendo en mayúscula siglas habituales (`ID`, `SKU`, `URL`, `HTTP`).
* Inicializa siempre los `struct` indicando el nombre de cada campo (`Nombre: "valor"`).
* Cuando un `slice` deba serializarse como `[]` vacío y no como `null`, inicialízalo con `make([]T, 0)` o `[]T{}`.
* Usa `if err != nil` inmediatamente después de cada llamada que devuelva `error`.
* Por convención en Go, escribe los mensajes de error empezando en minúscula y sin punto final.
* Separa la lógica de negocio (validación y retorno de `error`) de la impresión por consola (`fmt.Println` en `main` o en la capa de presentación).

---

## 6. Ejercicios realizados y soluciones corregidas

### Ejercicio 1.1.1 — Detección de errores en JSON y `struct`
**Enunciado resumido:** detectar todos los problemas entre el JSON de un usuario (`"saldo": 150.50`, coma final tras `"activo": true,`) y su `struct` en Go (`edad int`, `Saldo int`).

**Solución:**
1. En el JSON hay una coma final ilegal después de `"activo": true,`.
2. En el `struct`, `edad` empieza por minúscula (no exportado, invisible para `encoding/json`).
3. En el `struct`, `Saldo` es de tipo `int`, pero el JSON contiene un decimal (`150.50`), por lo que debe ser `float64`.

---

### Ejercicio 1.1.2 — Modelado e instanciación de `Clima`
**Solución final:**
```go
package main

import "fmt"

type Clima struct {
	Ciudad      string
	Temperatura float64
	Humedad     int
	Lloviendo   bool
}

func main() {
	madrid := Clima{
		Ciudad:      "Madrid",
		Temperatura: 22.5,
		Humedad:     45,
		Lloviendo:   false,
	}
	bilbao := Clima{
		Ciudad:      "Bilbao",
		Temperatura: 18.2,
	}

	fmt.Printf("%+v\n%+v\n", madrid, bilbao)
}
```

---

### Ejercicio 1.2.1 — `map` en `nil` y elección entre `struct` y `map`
**Enunciado resumido:** analizar qué ocurre al asignar una clave en `var cfg Configuracion` sin inicializar `cfg.Variables` y elegir cómo modelar `{"nombre": "Ana", "rol": "admin", "nivel": 5}`.

**Solución:**
1. El código **sí compila**, pero al ejecutarse produce un **`panic`** (*assignment to entry in nil map*) porque `cfg.Variables` vale `nil`. Para evitarlo hay que inicializarlo previamente con `cfg.Variables = make(map[string]string)` o mediante un literal.
2. Se elige un **`struct`** porque los campos son fijos y conocidos de antemano, y además tienen tipos distintos (`string` e `int`):
```go
type Empleado struct {
	Nombre string
	Rol    string
	Nivel  int
}
```

---

### Ejercicio 1.2.2 — Modelado de `Tienda` con `struct`, `slice` y `map`
**Solución final:**
```go
package main

import "fmt"

type Tienda struct {
	NombreTienda string
	Categorias   []string
	StockPorSku  map[string]int
}

func main() {
	tienda := Tienda{
		NombreTienda: "TechMadrid",
		Categorias:   make([]string, 0),
		StockPorSku:  make(map[string]int),
	}

	tienda.StockPorSku["PORT-01"] = 4
	tienda.StockPorSku["RAT-02"] = 15
	tienda.Categorias = append(tienda.Categorias, "portatiles", "perifericos", "monitores")

	value, exist := tienda.StockPorSku["TEC-99"]
	if exist {
		fmt.Printf("Hay %d unidades de stock de TEC-99\n", value)
	} else {
		fmt.Println("SKU TEC-99 no encontrado")
	}
	fmt.Printf("%+v\n", tienda)
}
```

---

### Ejercicio 1.3.1 — Paso por valor vs. puntero y puntero `nil`
**Solución:**
1. `activarPorValor(srv)` recibe una copia del `struct`, por lo que `srv.Activo` sigue valiendo `false`. `activarPorPuntero(&srv)` recibe su dirección en memoria y modifica el original, por lo que `srv.Activo` pasa a ser `true`.
2. Llamar a `activarPorPuntero(nil)` compila correctamente, pero al intentar ejecutar `s.Activo = true` con `s == nil` provoca un **`panic`** en tiempo de ejecución (*nil pointer dereference*).

---

### Ejercicio 1.3.2 — Función `retirarStock` con puntero y validaciones
**Solución final (con comprobación segura de `nil` y gestión limpia de éxito/error):**
```go
package main

import (
	"errors"
	"fmt"
)

type CuentaStock struct {
	SKU      string
	Cantidad int
}

func main() {
	stock := CuentaStock{SKU: "PORT-01", Cantidad: 5}

	err := retirarStock(&stock, 3)
	if err != nil {
		fmt.Println("Error al retirar:", err)
	} else {
		fmt.Printf("Retirada correcta -> %+v\n", stock)
	}

	err = retirarStock(&stock, 10)
	if err != nil {
		fmt.Println("Error al retirar:", err)
	} else {
		fmt.Printf("Retirada correcta -> %+v\n", stock)
	}

	fmt.Printf("Estado final -> %+v\n", stock)
}

func retirarStock(c *CuentaStock, unidades int) error {
	if c == nil {
		return errors.New("la cuenta del stock es nula")
	}
	if unidades <= 0 {
		return errors.New("las unidades a retirar tienen que ser mayor que 0")
	}
	if unidades > c.Cantidad {
		return fmt.Errorf("stock insuficiente para %s: solicitadas %d, disponibles %d", c.SKU, unidades, c.Cantidad)
	}

	c.Cantidad -= unidades
	return nil
}
```

---

## 7. Resumen de conocimientos fundamentales

* **Visibilidad:** solo los campos que empiezan por **mayúscula** son visibles para `encoding/json`.
* **Estructuras de datos:** `struct` para objetos de esquema fijo; `map[string]T` para claves variables; `[]T` (`slice`) para arrays JSON.
* **Inicialización segura:** nunca escribas en un `map` sin inicializarlo antes (`make` o literal); tampoco accedas a campos de un puntero sin comprobar antes `if p == nil`.
* **Punteros:** `&x` obtiene la dirección de `x`; `*T` declara un puntero al tipo `T`. Son indispensables para que una función modifique el dato original.
* **Errores:** en Go los errores se devuelven como valores (`error`) y se comprueban de forma explícita con `if err != nil`.

# Módulo 2: Serialización y deserialización básica (`encoding/json`)

## 1. Objetivos del módulo

Al finalizar este módulo, eres capaz de:

* Serializar estructuras de datos de Go (`struct`, `slice`, `map`) a texto JSON compacto o indentado mediante `json.Marshal` y `json.MarshalIndent`.
* Comprender por qué `encoding/json` trabaja con `[]byte` y convertir entre `[]byte` y `string`.
* Formatear un `[]byte` JSON compacto ya existente utilizando `json.Indent` y `bytes.Buffer` sin necesidad de deserializarlo.
* Deserializar datos JSON hacia variables de Go (`struct`, `slice` y `map`) con `json.Unmarshal`, entendiendo la obligatoriedad de pasar punteros (`&`).
* Predecir cómo empareja `encoding/json` los nombres de las claves (coincidencia exacta, *case-insensitive*, campos extra, campos faltantes y campos no exportados).
* Utilizar etiquetas de `struct` (*struct tags*) con sintaxis correcta (`json:"nombre"`, `json:"-"`) para desacoplar los nombres de Go de los nombres JSON y proteger campos internos.

---

## 2. Conceptos teóricos detallados

### 2.1. Serialización (Go $\rightarrow$ JSON) y `[]byte`

**Serializar** (*marshal* en Go, equivalente a `json.dumps()` en Python) es transformar una estructura de datos en memoria de Go en una secuencia de bytes con formato JSON.

A diferencia de Python, que devuelve un `str`, el paquete `encoding/json` produce y consume **`[]byte`** (slice de bytes). Las operaciones de entrada/salida (archivos, red, buffers) en Go utilizan `[]byte` porque los `string` son inmutables y operar sobre bytes evita copias innecesarias en memoria.
* Convertir `[]byte` a `string`: `string(datos)`
* Convertir `string` a `[]byte`: `[]byte(texto)`

#### Reglas por defecto al serializar (sin *struct tags*)
1. **Visibilidad:** solo los campos exportados (mayúscula inicial) aparecen en el JSON. Los campos en minúscula se omiten en silencio.
2. **Nombres:** las claves JSON toman exactamente el nombre del campo en Go (ej. `NumeroPedido` $\rightarrow$ `"NumeroPedido"`).
3. **Orden en `struct` vs. `map`:**
   * En un `struct`, los campos se serializan **en el orden de declaración** en el código fuente.
   * En un `map[string]T`, las claves se ordenan **alfabéticamente**.
4. **Slice `nil` vs. slice vacío:** un `slice` en `nil` se serializa como `null`; un `slice` inicializado vacío (`[]string{}` o `make([]string, 0)`) se serializa como `[]`.

---

### 2.2. Deserialización (JSON $\rightarrow$ Go) con `json.Unmarshal`

**Deserializar** (*unmarshal* en Go, equivalente a `json.loads()` en Python) lee un `[]byte` con formato JSON y rellena una variable de Go.

#### Por qué es obligatorio pasar un puntero (`&destino`)
Go pasa todos los argumentos por copia. Para que `json.Unmarshal` pueda modificar la variable de destino, el segundo parámetro debe ser un **puntero** (`&miStruct`, `&miSlice`, `&miMap`). Si olvidas el `&`, el programa compilará (porque el parámetro es de tipo `any`), pero `json.Unmarshal` devolverá un error en tiempo de ejecución (`json: Unmarshal(non-pointer ...)`).

#### Reglas de emparejamiento al deserializar (sin *struct tags*)
1. Busca primero un campo exportado con coincidencia exacta de nombre.
2. Si no existe, busca coincidencia **sin distinguir mayúsculas de minúsculas** (*case-insensitive*): `"nombre"` o `"NOMBRE"` rellenan `Nombre`.
3. **Los guiones bajos no coinciden automáticamente:** `"es_admin"` **no** coincide con `EsAdmin` si no hay una etiqueta JSON explícita.
4. **Campos extra en el JSON:** las claves del JSON que no existen en el `struct` se ignoran sin producir error.
5. **Campos faltantes en el JSON:** conservan su valor anterior o su valor cero en Go.
6. **Campos en minúscula en el `struct`:** siguen siendo invisibles y no se rellenan nunca.

#### Deserialización directa a `slice` o `map`
Si el JSON es un array (`[...]`) o un diccionario dinámico (`{...}`), basta con declarar `var lista []MiStruct` o `var mapa map[string]int` y pasar `&lista` o `&mapa` a `json.Unmarshal`. La propia función reserva e inicializa el `slice` o el `map` automáticamente.

#### *Raw strings* con *backticks*
Para incrustar JSON literal de prueba en Go sin escapar comillas dobles, se utilizan comillas invertidas:
```go
jsonEntrada := []byte(`{"id": 1, "nombre": "Ratón"}`)
```

---

### 2.3. Etiquetas JSON (*Struct Tags*)

Los **struct tags** son metadatos en forma de cadena cruda colocados a la derecha de cada campo del `struct`. Permiten mantener los nombres idiomáticos de Go (*CamelCase*) mientras se leen o escriben nombres JSON en *snake_case* u otros formatos.

```go
type Usuario struct {
	NombreCompleto string `json:"nombre_completo"`
	ClaveSecreta   string `json:"-"`
}
```

#### Reglas de sintaxis estrictas
* La etiqueta va encerrada entre **backticks** (`` `...` ``).
* Se escribe `json:"nombre"` **sin ningún espacio después de los dos puntos `:`** y con el valor entre **comillas dobles**.
* **Comportamiento ante errores de sintaxis en etiquetas:** el compilador de Go **no** valida el interior de las etiquetas. Una etiqueta mal escrita (como `` `json: "nombre"` `` o `` `json:nombre` ``) **no produce error de compilación ni error en `Marshal`/`Unmarshal`**: `encoding/json` simplemente la ignora y usa el nombre original del campo en Go.
* **Comprobación estática:** el comando `go vet ./...` detecta y avisa sobre etiquetas mal formateadas.
* **Etiqueta en campos privados:** poner una etiqueta a un campo en minúscula (`stock int`) no sirve de nada; sigue siendo invisible para `encoding/json`.
* **Emparejamiento cuando existe etiqueta:** al definir `` `json:"es_admin"` `` en `EsAdmin`, `Unmarshal` buscará `"es_admin"` (de forma *case-insensitive*) y dejará de buscar `"EsAdmin"`.

#### Ocultar campos exportados con `` `json:"-"` ``
Cuando un campo debe ser exportado (mayúscula) para que otros paquetes de Go accedan a él, pero nunca debe serializarse ni leerse desde JSON (por ejemplo, tokens, contraseñas o datos internos), se marca con `` `json:"-"` ``. *(Si por algún caso excepcional una clave JSON se llamase literalmente `"-"`, se usaría `` `json:"-,"` ``).*

---

## 3. Explicaciones técnicas de funciones y tipos

### `json.Marshal(v any) ([]byte, error)`
* **Qué es y para qué sirve:** serializa el valor de Go `v` en formato JSON compacto (sin saltos de línea ni espacios extra).
* **Parámetros:** `v any` (cualquier tipo compatible: `struct`, `slice`, `map`, primitivos o punteros a ellos).
* **Valores devueltos:** `[]byte` con el JSON generado y `error` (`nil` si tuvo éxito).
* **Errores posibles:** tipos no representables en JSON (funciones, canales) o flotantes no finitos (`NaN`, `Inf`).
* **Alternativas:** `json.MarshalIndent` (salida legible) y `json.NewEncoder` (escritura en flujo/archivo).

### `json.MarshalIndent(v any, prefix, indent string) ([]byte, error)`
* **Qué es y para qué sirve:** igual que `json.Marshal`, pero añade saltos de línea y sangría para facilitar la lectura humana.
* **Parámetros:** `v any`, `prefix string` (prefijo al inicio de cada línea, normalmente `""`), `indent string` (cadena de sangría por nivel, ej. `"  "`, `"    "` o `"\t"`).
* **Valores devueltos:** `([]byte, error)`.

### `json.Indent(dst *bytes.Buffer, src []byte, prefix, indent string) error`
* **Qué es y para qué sirve:** toma un `[]byte` que ya contiene JSON válido y lo escribe formateado con sangría en un buffer, sin deserializarlo a estructuras de Go.
* **Parámetros:** `dst *bytes.Buffer` (puntero al buffer de destino), `src []byte` (JSON compacto de entrada), `prefix string`, `indent string`.
* **Valores devueltos:** `error` (`nil` si `src` es JSON válido).
* **Función relacionada:** `json.Compact(dst *bytes.Buffer, src []byte) error` realiza la operación inversa (elimina espacios y saltos de línea).

### `json.Unmarshal(data []byte, v any) error`
* **Qué es y para qué sirve:** analiza un `[]byte` JSON y vuelca los datos en la variable apuntada por `v`.
* **Parámetros:** `data []byte` (texto JSON en bytes) y `v any` (obligatoriamente un puntero al destino).
* **Valores devueltos:** `error`.
* **Errores habituales:** JSON sintácticamente inválido, `v` no es un puntero o es `nil`, o incompatibilidad de tipos entre un valor JSON y el campo Go de destino.
* **Alternativa:** `json.NewDecoder(r).Decode(&v)` para leer de flujos sin cargar todo en memoria.

---

## 4. Ejemplos completos y comentados

### Ejemplo 1: `Marshal`, `MarshalIndent`, visibilidad y slice `nil` vs. vacío

```go
package main

import (
	"encoding/json"
	"fmt"
)

type Equipo struct {
	ID            int
	Modelo        string
	Etiquetas     []string
	Observaciones []string
	Puertos       map[string]int
	claveInterna  string // No exportado: se omite en JSON
}

func main() {
	pc := Equipo{
		ID:           501,
		Modelo:       "Workstation Pro",
		Etiquetas:    []string{}, // Inicializado vacío -> [] en JSON
		Puertos:      map[string]int{"USB": 4, "HDMI": 2},
		claveInterna: "SECRETO-999",
	}

	// Serialización compacta
	jsonCompacto, err := json.Marshal(pc)
	if err != nil {
		fmt.Println("Error al serializar:", err)
		return
	}
	fmt.Println("Compacto:", string(jsonCompacto))

	// Serialización legible con sangría de 2 espacios
	jsonLegible, err := json.MarshalIndent(pc, "", "  ")
	if err != nil {
		fmt.Println("Error al serializar con sangría:", err)
		return
	}
	fmt.Printf("Legible:\n%s\n", string(jsonLegible))
}
```

---

### Ejemplo 2: Formatear un `[]byte` JSON existente con `json.Indent`

```go
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
)

func main() {
	jsonCompacto := []byte(`{"ID":1,"Nombre":"Teclado","EnStock":true,"Tags":["mecanico","rgb"]}`)

	var buf bytes.Buffer
	err := json.Indent(&buf, jsonCompacto, "", "  ")
	if err != nil {
		fmt.Println("El JSON no es válido:", err)
		return
	}

	fmt.Println(buf.String())
}
```

---

### Ejemplo 3: Deserializar un array JSON y capturar errores de tipo con `json.Unmarshal`

```go
package main

import (
	"encoding/json"
	"fmt"
)

type Producto struct {
	ID      int
	Nombre  string
	Precio  float64
	EnStock bool
}

func main() {
	jsonEntrada := []byte(`[
		{"id": 101, "nombre": "Teclado Mecánico", "precio": 89.99, "marca": "KeyPro"},
		{"id": 102, "nombre": "Ratón Inalámbrico", "precio": 35.50}
	]`)

	var catalogo []Producto
	err := json.Unmarshal(jsonEntrada, &catalogo) // Obligatorio pasar &catalogo
	if err != nil {
		fmt.Println("Error al deserializar catálogo:", err)
		return
	}

	for _, prod := range catalogo {
		fmt.Printf("- %+v\n", prod)
	}

	// Caso con incompatibilidad de tipo (string en un campo float64)
	jsonMalo := []byte(`{"id": 103, "nombre": "Monitor", "precio": "caro"}`)
	var monitor Producto

	err = json.Unmarshal(jsonMalo, &monitor)
	if err != nil {
		fmt.Println("Fallo controlado:", err)
	}
}
```

---

### Ejemplo 4: Ciclo completo (JSON $\rightarrow$ Go $\rightarrow$ JSON) con *struct tags*

```go
package main

import (
	"encoding/json"
	"fmt"
)

type UsuarioSistema struct {
	ID             int    `json:"id"`
	NombreCompleto string `json:"nombre_completo"`
	EsAdmin        bool   `json:"es_admin"`
	TokenInterno   string `json:"-"` // Exportado en Go, oculto en JSON
}

func main() {
	jsonEntrada := []byte(`{
		"id": 7,
		"nombre_completo": "Mauricio García",
		"es_admin": false
	}`)

	var usuario UsuarioSistema
	err := json.Unmarshal(jsonEntrada, &usuario)
	if err != nil {
		fmt.Println("Error al deserializar:", err)
		return
	}

	usuario.EsAdmin = true
	usuario.TokenInterno = "TOKEN-ULTRA-SECRETO-123"

	jsonSalida, err := json.MarshalIndent(usuario, "", "  ")
	if err != nil {
		fmt.Println("Error al serializar:", err)
		return
	}

	fmt.Printf("%s\n", string(jsonSalida))
}
```

---

## 5. Errores habituales y buenas prácticas

### Errores habituales
1. **Olvidar `&` en `json.Unmarshal`:** compila sin errores, pero falla en tiempo de ejecución porque no recibe un puntero.
2. **Olvidar `return` tras `if err != nil`:** si falla `Marshal` o `Unmarshal` y no detienes la ejecución, el programa continuará operando sobre datos vacíos o corruptos.
3. **Confundir corchetes `[]` con llaves `{}` para `map`:** un `map` de Go se serializa siempre como un objeto JSON `{...}`, nunca como un array `[...]`.
4. **Confundir el orden en `struct` y en `map`:** los `structs` respetan el orden de declaración de sus campos; los `maps` ordenan sus claves alfabéticamente.
5. **Etiquetas mal escritas (`json: "campo"` o `json:campo`):** no generan error de compilación ni error de `Marshal`; simplemente se ignoran y el campo sale con su nombre original en Go.
6. **Poner etiqueta a un campo no exportado:** un campo que empieza por minúscula sigue siendo invisible aunque tenga `` `json:"stock"` ``.

### Buenas prácticas
* Usa `if err != nil { ... return }` después de cada llamada a `json.Marshal`, `json.MarshalIndent` o `json.Unmarshal`.
* Utiliza `%s` (o `fmt.Println`) en lugar de `%+v` cuando imprimas cadenas JSON (`string(datos)`).
* Ejecuta `go vet ./...` periódicamente para detectar *struct tags* mal formateados.
* Usa `` `json:"-"` `` en campos exportados que contengan credenciales, secretos o estado interno que no deba exponerse en JSON.
* Inicializa los slices vacíos (`[]T{}` o `make([]T, 0)`) si deseas garantizar `[]` en el JSON en lugar de `null`.

---

## 6. Ejercicios realizados y soluciones corregidas

### Ejercicio 2.1.1 — Predicción de salida JSON
**Enunciado resumido:** predecir la salida de `json.Marshal(u)` para un `Usuario` con `Nombre: "Laura"`, `Roles` sin inicializar (`nil`), `Permisos: map[string]bool{"escribir": true, "borrar": false}` y `password: "1234"`.

**Solución:**
1. Salida exacta:
```json
{"Nombre":"Laura","Roles":null,"Permisos":{"borrar":false,"escribir":true}}
```
   * `Nombre`, `Roles` y `Permisos` mantienen el orden del `struct`.
   * `Roles` es `null` por ser `nil`.
   * `Permisos` es un objeto `{...}` con claves ordenadas alfabéticamente.
   * `password` se omite por empezar en minúscula.
2. Si `Roles` se inicializara con `make([]string, 0)`, en el JSON aparecería `"Roles":[]`.

---

### Ejercicio 2.1.2 — Serialización compacta e indentada de `Pedido`
**Solución final (con formato limpio de salida usando `%s` y saltos de línea):**
```go
package main

import (
	"encoding/json"
	"fmt"
)

type Pedido struct {
	NumeroPedido int
	Cliente      string
	Articulos    []string
	Total        float64
	costoInterno float64
}

func main() {
	p := Pedido{
		NumeroPedido: 2025,
		Cliente:      "Empresa ACME",
		Articulos:    []string{"Monitor 27", "Cable HDMI"},
		Total:        315.5,
		costoInterno: 210.0,
	}

	jsonB, err := json.Marshal(p)
	if err != nil {
		fmt.Println("Error al convertir el json:", err)
		return
	}
	fmt.Printf("Compacto: %s\n\n", string(jsonB))

	jsonBh, err := json.MarshalIndent(p, "", "    ")
	if err != nil {
		fmt.Println("Error al convertir el json:", err)
		return
	}
	fmt.Printf("Legible:\n%s\n", string(jsonBh))
}
```

---

### Ejercicio 2.2.1 — Análisis de `json.Unmarshal`
**Enunciado resumido:** analizar el resultado de `json.Unmarshal` sobre `Perfil` (`Nombre`, `EsAdmin`, `CodigoPostal`, `secreto`) recibiendo `{"nombre": "Carlos", "es_admin": true, "codigopostal": 28001, "secreto": "abc", "pais": "España"}`.

**Solución:**
1. Valores finales en `p`:
   * `Nombre`: `"Carlos"` (emparejamiento *case-insensitive*).
   * `EsAdmin`: `false` (`"es_admin"` tiene guion bajo y sin tag no coincide con `EsAdmin`).
   * `CodigoPostal`: `28001` (emparejamiento *case-insensitive*).
   * `secreto`: `""` (campo no exportado, se ignora).
   * `"pais"`: se ignora silenciosamente al no existir en el `struct`.
2. Si se omite `&` (`json.Unmarshal(jsonDatos, p)`): el código **compila**, pero `json.Unmarshal` falla en tiempo de ejecución devolviendo un `error` porque no recibió un puntero.

---

### Ejercicio 2.2.2 — Deserialización y cálculo sobre un array JSON
**Solución final (con `return` en `if err != nil` y salida formateada):**
```go
package main

import (
	"encoding/json"
	"fmt"
)

type Servidor struct {
	Hostname string
	CPU      int
	RAMGB    int
	Activo   bool
}

func main() {
	jsondatos := []byte(`[
		{"hostname": "web-01", "cpu": 4, "ramgb": 16, "activo": true, "ubicacion": "Madrid"},
		{"hostname": "db-01", "cpu": 8, "ramgb": 64, "activo": true, "ubicacion": "Frankfurt"},
		{"hostname": "test-01", "cpu": 2, "ramgb": 8, "activo": false, "ubicacion": "Madrid"}
	]`)

	var servidores []Servidor
	err := json.Unmarshal(jsondatos, &servidores)
	if err != nil {
		fmt.Println("Error al deserializar:", err)
		return
	}

	total := 0
	for _, server := range servidores {
		if server.Activo {
			total += server.RAMGB
			fmt.Printf("Activo: %s (%d CPU, %d GB RAM)\n", server.Hostname, server.CPU, server.RAMGB)
		}
	}
	fmt.Printf("RAM total en servidores activos: %d GB\n", total)
}
```

---

### Ejercicio 2.3.1 — Detección de errores en *struct tags*
**Solución:**
1. Al ejecutar `json.Marshal` sobre el `struct` original **no se produce error**:
   * `ID` se serializa como `"id"`.
   * `Nombre` (espacio tras `:`) y `Precio` (sin comillas) tienen etiquetas inválidas que `encoding/json` ignora, por lo que salen como `"Nombre"` y `"Precio"`.
   * `stock` (minúscula) se omite por no estar exportado.
   * `CostoReal` se omite por tener `` `json:"-"` ``.
2. Corrección del `struct`:
```go
type Articulo struct {
	ID        int     `json:"id"`
	Nombre    string  `json:"nombre"`
	Precio    float64 `json:"precio"`
	Stock     int     `json:"stock"`
	CostoReal float64 `json:"-"`
}
```

---

### Ejercicio 2.3.2 — Ciclo completo con `Nodo`
**Solución final:**
```go
package main

import (
	"encoding/json"
	"fmt"
)

type Nodo struct {
	NumeroSerie     string `json:"numero_serie"`
	MemoriaGB       int    `json:"memoria_gb"`
	EnMantenimiento bool   `json:"en_mantenimiento"`
	ClaveSSH        string `json:"-"`
}

func main() {
	jsonEntrada := []byte(`{
	  "numero_serie": "SRV-2025-X",
	  "memoria_gb": 32,
	  "en_mantenimiento": true
	}`)

	var nodo Nodo
	err := json.Unmarshal(jsonEntrada, &nodo)
	if err != nil {
		fmt.Println("Error al deserializar:", err)
		return
	}

	nodo.EnMantenimiento = false
	nodo.MemoriaGB *= 2
	nodo.ClaveSSH = "ssh-rsa AAAAB3..."

	jsonSalida, err := json.MarshalIndent(nodo, "", "  ")
	if err != nil {
		fmt.Println("Error al serializar el struct:", err)
		return
	}

	fmt.Printf("%s\n", string(jsonSalida))
}
```

---

## 7. Resumen de conocimientos fundamentales

* **`json.Marshal(v)` / `json.MarshalIndent(v, "", "  ")`:** convierten Go $\rightarrow$ `[]byte` JSON (devuelven `[]byte, error`).
* **`json.Indent(&buf, src, "", "  ")`:** formatea un `[]byte` JSON ya existente sin deserializarlo.
* **`json.Unmarshal(data, &destino)`:** convierte `[]byte` JSON $\rightarrow$ Go (exige puntero `&destino`, devuelve `error`).
* **Etiquetas JSON:** la sintaxis obligatoria es `` `json:"clave"` `` (sin espacios tras `:`) para mapear nombres y `` `json:"-"` `` para ocultar un campo exportado.
* **Comportamiento silencioso:** los campos no exportados, las claves extra en JSON al hacer `Unmarshal` y las etiquetas mal escritas no generan errores en tiempo de ejecución; simplemente se ignoran o se degradan al comportamiento por defecto.