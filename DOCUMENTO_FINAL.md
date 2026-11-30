# Documento Final — Marketplace UAO

**Universidad Autónoma de Occidente** · Estructuras de Datos · Proyecto Final (Angular)

| Integrante | Código | Rama | Aporte |
|---|---|---|---|
| Juan José Hinestroza Guasguita | 2240080 | `feature/juan-jose` | Autenticación, perfil, publicar, detalle de producto, favoritos, categorías |
| Miguel Ángel Ararat Riascos | 2244235 | `feature/miguel` | Catálogo, buscador, carrito, chat, mapa del campus |

- **Repositorio:** https://github.com/JJHG-p/ProyectoEstructuras (ramas integradas en `main`)
- **Aplicación publicada (Netlify):** https://deft-chebakia-d61687.netlify.app/
- **Propuesta gráfica:** ver imagen en el `README.md`

---

## 1. Alcance del sistema

Marketplace UAO es una plataforma web para que los estudiantes de la UAO compren, vendan e intercambien libros, calculadoras y apuntes. El sistema permite:

- **Registro e inicio de sesión reales** con correo y contraseña (Firebase Authentication); los datos del usuario se guardan en la base de datos.
- **Menú público** (login, registro) y **menú privado** protegido con un *guard* (`authGuard`): sin sesión no se puede entrar al resto de la app.
- **Publicar, editar y ver productos** con su detalle, organizados por categorías y materias.
- **Catálogo con buscador** y ranking de **productos más solicitados**.
- **Carrito de compras** y **lista de favoritos**.
- **Historial** de productos vistos recientemente.
- **Chat en tiempo real** entre estudiantes (Firebase Realtime Database).
- **Mapa del campus** que calcula la ruta más corta entre dos puntos de la universidad.
- **Perfil** del usuario con sus publicaciones.

Fuera del alcance: pagos en línea y envíos; la entrega se acuerda entre estudiantes por el chat.

## 2. Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| **Angular 21** (componentes standalone, signals) | Frontend |
| **Angular Router** + `CanActivateFn` | Navegación y protección de rutas privadas |
| **TypeScript** | Lenguaje; todas las estructuras de datos están implementadas a mano |
| **SCSS** | Estilos |
| **Firebase Authentication** | Login y registro |
| **Firebase Realtime Database** | Almacenamiento de usuarios, productos, solicitudes y mensajes; actualización en tiempo real (`onValue`) |
| **Netlify** | Despliegue del frontend |
| **Git / GitHub** | Control de versiones, una rama por integrante mezclada en `main` |

**Organización del proyecto (`src/app`):**

```
core/             servicios (auth, productos, carrito, chat, etc.), guard y configuración de Firebase
data-structures/  lista enlazada, pila, árbol y heap
models/           interfaces y el grafo del campus
pages/            una carpeta por pantalla (componentes padre)
shared/           componentes reutilizables (layout, buscador, tarjeta de producto)
```

Ejemplos de componentes padre-hijo: `catalogo` → `tarjeta-producto` / `buscador`; `categorias` → `nodo-categoria` (componente recursivo que dibuja el árbol); `layout` envuelve todas las páginas privadas.

## 3. Estructuras de datos y por qué se usaron

| # | Estructura | Archivo | Dónde se usa |
|---|---|---|---|
| 1 | Lista enlazada | `data-structures/lista-enlazada.ts` | Carrito y favoritos |
| 2 | Pila | `data-structures/pila.ts` | Historial de productos vistos |
| 3 | Árbol | `data-structures/arbol.ts` | Categorías → materias → productos |
| 4 | Heap (máximo) | `data-structures/heap.ts` | Ranking de productos más solicitados |
| 5 | Grafo (Dijkstra) | `models/grafo.ts` | Ruta más corta en el mapa del campus |

**1. Lista enlazada — carrito y favoritos.**
El usuario agrega y quita productos constantemente y en cualquier posición. En una lista enlazada insertar o eliminar solo implica reacomodar referencias entre nodos, sin desplazar los demás elementos como ocurre en un arreglo. Además, el tamaño crece y decrece sin tener que reservar memoria de antemano.

**2. Pila — historial de productos vistos.**
El historial debe mostrar primero lo último que se vio, que es exactamente el comportamiento **LIFO** de una pila. `apilar` y `desapilar` son O(1), así que registrar cada visita no tiene costo.

**3. Árbol — categorías.**
Las categorías son jerárquicas por naturaleza: una categoría tiene materias y cada materia tiene productos. Un árbol n-ario representa esa jerarquía de forma directa, permite navegarla por niveles y buscar un nodo por su ruta (por ejemplo `libros/calculo`). En la interfaz se recorre con un componente recursivo (`nodo-categoria`).

**4. Heap máximo — productos más solicitados.**
Para el ranking interesa siempre el producto con **más solicitudes**. En un heap máximo ese elemento está siempre en la raíz: insertar cuesta O(log n) y sacar el máximo también O(log n), por lo que obtener el "top k" es más eficiente que ordenar toda la lista cada vez que cambian las solicitudes. En caso de empate gana el producto más reciente.

**5. Grafo con Dijkstra — mapa del campus.**
Los edificios y puntos del campus son **vértices** y los caminos entre ellos son **aristas con peso** (distancia). Como los caminos tienen pesos distintos, un recorrido BFS no sirve (solo cuenta saltos); Dijkstra encuentra la ruta de menor distancia total entre el origen y el destino que elige el usuario.

## 4. Base de datos y tiempo real

- **Login y registro:** Firebase Authentication; al registrarse se crea el perfil en `usuarios/{uid}`.
- **Transacción de datos:** creación, edición y eliminación de productos, mensajes del chat y conteo de solicitudes en Realtime Database.
- **Tiempo real:** el chat, el catálogo y el ranking escuchan los cambios con `onValue`, así que lo que publica un usuario aparece de inmediato en las pantallas de los demás sin recargar.
