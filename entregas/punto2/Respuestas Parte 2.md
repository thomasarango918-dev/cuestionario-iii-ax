# Punto 2 — Preguntas de entrevista

---

### 1. Principio SOLID: Responsabilidad Única (SRP)

**En qué consiste:** el principio de responsabilidad única dice que una clase debe tener una sola razón para cambiar. Es decir, cada clase se encarga de una sola cosa y si hay que modificarla es por un solo motivo.

**Caso donde se viola:** pensando en InvestigaPB, imaginemos una clase `PropuestaService` que hace todo esto:

```java
public class PropuestaService {
    public void enviarAAval(Propuesta p) {
        // 1. valida los campos de la propuesta
        // 2. cambia el estado a EN_AVAL
        // 3. guarda en la base de datos con SQL escrito aqui mismo
        // 4. arma el correo y lo envia por SMTP
    }
}
```

Esta clase tiene varias razones para cambiar. Si cambian las reglas de validación hay que tocarla, si cambia la base de datos también, y si cambia el servidor de correo también. Además es muy difícil hacerle pruebas unitarias porque para probar la validación toca tener BD y correo funcionando.

**Cómo corregirlo:** separar cada responsabilidad en su propia clase.

```java
public class ValidadorPropuesta { void validar(Propuesta p) { ... } }
public class PropuestaRepository { void guardar(Propuesta p) { ... } }
public class NotificadorCorreo { void notificarCambioEstado(Propuesta p) { ... } }

public class PropuestaService {
    // recibe las otras clases y solo coordina el flujo
    public void enviarAAval(Propuesta p) {
        validador.validar(p);
        p.cambiarEstado(Estado.EN_AVAL);
        repository.guardar(p);
        notificador.notificarCambioEstado(p);
    }
}
```

Ahora cada clase cambia por un solo motivo y se pueden probar por separado.

---

### 2. Inyección de dependencias (Dependency Injection)

La inyección de dependencias es una técnica donde un objeto **no crea por si mismo** los objetos que necesita (sus dependencias), sino que se los entregan desde afuera. Normalmente se los pasan por el constructor, aunque también puede ser por un método set o por una propiedad.

Ejemplo sin DI:

```java
public class PropuestaService {
    private NotificadorCorreo notificador = new NotificadorCorreo(); // acoplado
}
```

Ejemplo con DI:

```java
public class PropuestaService {
    private final Notificador notificador;
    public PropuestaService(Notificador notificador) {
        this.notificador = notificador;
    }
}
```

En el segundo caso `PropuestaService` depende de una interfaz `Notificador` y no le importa cual implementación le llegue. Esto va de la mano con el principio de inversión de dependencias (la D de SOLID).

**Escenarios donde usarla:**

- **Pruebas unitarias:** se puede pasar un mock o un notificador falso y probar la lógica sin mandar correos de verdad.
- **Cuando hay varias implementaciones posibles:** por ejemplo un notificador por correo y otro por SMS, o una BD en desarrollo y otra en producción.
- **Integración con servicios externos** que pueden cambiar (correo, pagos, almacenamiento de archivos).
- **Aplicaciones medianas o grandes** donde hay muchas clases que dependen unas de otras. Ahí ayuda mucho usar un contenedor de DI como el de Spring, ASP.NET Core o NestJS, que se encarga de crear y conectar los objetos.

Para un script pequeño o algo muy simple no vale tanto la pena porque agrega capas que no se necesitan.

---

### 3. Complejidad esencial vs. complejidad accidental

Estos conceptos vienen del artículo *No Silver Bullet* de Fred Brooks.

- **Complejidad esencial:** es la que viene del problema mismo y no se puede eliminar. Si el negocio tiene reglas complicadas, el software las tiene que tener. En InvestigaPB por ejemplo, el flujo de estados, que la propuesta no pueda llegar al comité sin aval y que cada cambio genere una notificación es complejidad esencial, porque así funciona el trámite.
- **Complejidad accidental:** es la que agregamos nosotros por las herramientas, tecnologías o decisiones de diseño que tomamos, y que no tiene que ver con el problema. Esta si se puede reducir.

**Ejemplo de complejidad accidental por mala decisión de diseño:** que el equipo decida construir InvestigaPB con una arquitectura de microservicios, un microservicio para propuestas, otro para aval, otro para evaluación y otro para notificaciones, cada uno con su propia base de datos y comunicándose por un broker de mensajes. El sistema es pequeño, lo usa solo la universidad y tiene pocos usuarios. Con esa decisión ahora hay que manejar despliegues de varios servicios, consistencia de datos entre bases distintas, fallas de red, monitoreo distribuido, etc. Nada de eso lo pide el problema, lo trajo la arquitectura. Un monolito bien modular habría resuelto lo mismo con mucha menos complejidad.

Otro ejemplo más pequeño seria manejar los estados como strings sueltos (`"EN_AVAL"`, `"en aval"`, `"EnAval"`) repartidos por todo el código en vez de un enum. Eso genera errores que no tienen nada que ver con el negocio.

---

### 4. Modelo de vistas 4+1 de Kruchten

Philippe Kruchten propuso en 1995 describir la arquitectura de un sistema usando varias vistas, porque un solo diagrama no le sirve a todos los interesados. Son 4 vistas más una que las une:

| Vista | Para qué sirve | A quién le interesa | Diagramas UML típicos |
|-------|----------------|---------------------|------------------------|
| **Lógica** | Muestra la funcionalidad que el sistema le da al usuario, las clases, objetos y sus relaciones. | Analistas, diseñadores | Clases, objetos, estados |
| **De procesos** | Muestra el comportamiento en ejecución: procesos, hilos, concurrencia, comunicación entre ellos, rendimiento. | Integradores, quienes miran rendimiento y escalabilidad | Secuencia, actividades, comunicación |
| **De desarrollo (implementación)** | Muestra cómo está organizado el código: módulos, paquetes, librerías, capas. | Programadores, gestión del proyecto | Componentes, paquetes |
| **Física (despliegue)** | Muestra en que hardware o nodos corre el software y cómo se conectan. | Ingenieros de infraestructura, operaciones | Despliegue |
| **+1 Escenarios (casos de uso)** | Son los casos de uso o escenarios principales que unen las otras 4 vistas y sirven para validarlas. | Todos, especialmente usuarios finales | Casos de uso |

La idea es que los escenarios son los que guían el diseño, y se usan para comprobar que las otras vistas sí funcionan juntas. Por ejemplo en InvestigaPB el escenario "el investigador envía una propuesta y el director la avala" se puede seguir en la vista lógica (clases Propuesta, Aval), en la de procesos (secuencia de llamadas), en la de desarrollo (módulos de la API) y en la física (servidor de la universidad y servidor de correo).

---

### 5. Patrón Strategy

Strategy es un patrón de comportamiento que permite definir una familia de algoritmos, poner cada uno en su propia clase y hacerlos intercambiables. La clase que los usa (el contexto) trabaja con una interfaz común y no sabe cual algoritmo concreto está usando.

Ejemplo: en InvestigaPB podría haber diferentes formas de evaluar una propuesta según el tipo de convocatoria.

```java
public interface EstrategiaEvaluacion {
    Resultado evaluar(Propuesta p);
}

public class EvaluacionConvocatoriaInterna implements EstrategiaEvaluacion { ... }
public class EvaluacionSemilleros implements EstrategiaEvaluacion { ... }
public class EvaluacionConvocatoriaExterna implements EstrategiaEvaluacion { ... }

public class Comite {
    private EstrategiaEvaluacion estrategia;
    public Comite(EstrategiaEvaluacion estrategia) { this.estrategia = estrategia; }
    public Resultado decidir(Propuesta p) { return estrategia.evaluar(p); }
}
```

**Cuándo usarlo:**

- Cuando hay varias formas de hacer la misma tarea y se escoge una dependiendo del caso o en tiempo de ejecución (formas de cálculo, de pago, de notificación, de ordenamiento, etc.).
- Cuando se ve un `if/else` o `switch` grande que crece cada vez que aparece un tipo nuevo.

**Ventaja frente a muchos `if/else` o `switch`:**

- Cumple el principio abierto/cerrado: para agregar una forma nueva se crea otra clase y no hay que modificar el código que ya funciona.
- Cada algoritmo queda en su clase, entonces el código es más fácil de leer y de probar por separado.
- Se evita que una sola clase se vuelva gigante y que un cambio en un caso rompa los demás.
- Se puede cambiar el comportamiento en tiempo de ejecución, por ejemplo por configuración.

La desventaja es que se crean más clases, así que si solo hay dos casos que casi nunca cambian un `if` puede ser suficiente.

---

### 6. Adapter vs. Facade

**Adapter (adaptador):** convierte la interfaz de una clase en otra interfaz que es la que el cliente espera. Se usa cuando ya existe algo que funciona pero su interfaz no es compatible con la nuestra. Es como el adaptador de enchufe cuando uno viaja: el aparato es el mismo, solo se cambia la forma de conectarlo.

**Facade (fachada):** ofrece una interfaz sencilla y unificada para un subsistema complejo que tiene muchas clases o pasos. No cambia interfaces, lo que hace es esconder la complejidad para que el cliente haga una sola llamada en vez de diez.

| | Adapter | Facade |
|---|---------|--------|
| Objetivo | Hacer compatible una interfaz con otra | Simplificar el uso de un subsistema |
| Envuelve | Normalmente una clase o servicio | Un conjunto de clases o pasos |
| Interfaz | Se ajusta a una interfaz ya definida por nosotros | Crea una interfaz nueva más simple |

**Si hay que integrar un proveedor externo (pagos, correo, identity provider):** elegiríamos **Adapter**.

La razón es que lo que más nos interesa es no amarrar nuestro sistema al proveedor. Lo correcto es definir una interfaz propia del dominio, por ejemplo `ServicioCorreo` con un método `enviar(destinatario, asunto, cuerpo)`, y crear un adaptador por cada proveedor (`SmtpInstitucionalAdapter`, `SendGridAdapter`, etc.) que traduce esa llamada al API o SDK del proveedor. Así, si la universidad cambia de proveedor de correo, de pasarela de pagos o de identity provider (por ejemplo de Azure AD a Keycloak), solo se crea un adaptador nuevo y el resto del código no se entera. Además se combina muy bien con la inyección de dependencias y facilita las pruebas porque se puede usar un adaptador falso.

Igual vale la pena decir que en la práctica a veces se usan los dos: si el SDK del proveedor es muy complicado (varios pasos para autenticar, crear el mensaje, adjuntar, enviar), el adaptador por dentro puede funcionar como una fachada que simplifica todo eso. Pero el patrón principal para la integración sería el Adapter, porque lo que resuelve es la incompatibilidad y la dependencia con un tercero.
