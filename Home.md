# LOG

Pruebas y experimentos sobre las Interfaces de usuario en modo texto

# 2026-12-08

Quiero experimentar con interfaces de texto para crear aplicaciones de circuitos digitales. Quiero simular primero botones y luces, y luego puertas lógicas. Pero para ello tengo que aprender más sobre las TUI. Voy a utilizar el lenguaje python, y voy a comentar aprendiendo sobre la biblioteca textual: https://github.com/textualize/textual

Ya he instalado **textual** en un entorno virtual. Estoy usando el VSCode. Para hacer las pruebas he creado este "hola mundo":

## test-01.py

```python
#!/usr/bin/env python3

print("Hola mundo!!")
print("vamooooss")
```
Este es el aspecto que tiene el vscode con el hola mundo ejecutado, y los paquetes de textualice instalados. Para su instalación he seguido las instrucciones de aquí: https://textual.textualize.io/getting_started/

![](https://github.com/Obijuan/Learn-Text-UI/blob/main/Log/images/2026-12-08-img-01-Hola-mundo.png)  

Ya tengo el hola mundo funcionando, lo puedo ejecutar y lo puedo depurar

## Ejemplos de textual

Nos metemos en el entorno virtual y ejecutamos el módulo textual para ver los ejemplos:

```bash
obijuan@JANEL:~/Develop/Learn-Text-UI$ . .venv/bin/activate
(.venv) obijuan@JANEL:~/Develop/Learn-Text-UI$ python -m textual
```

Esto es lo que nos aparece:

![](https://github.com/Obijuan/Learn-Text-UI/blob/main/Log/images/2026-12-08-img-02-Textual-demo.png)

## test-02.py

Este es el primer ejemplo de uso de Textual. Simplemente arranca una aplicación que no hace nada. Pone la pantalla en negro. Se termina apretando Ctrl-q

```python
#!/usr/bin/env python3

from textual.app import App

# -- Aplicación de Textual
class MyApp(App):
    pass


# -- Crear la aplicacion y ejecutarla
if __name__ == "__main__":
    app = MyApp()
    app.run()
```

Al ejecutarlo sale esto:

![](https://github.com/Obijuan/Learn-Text-UI/blob/main/Log/images/2026-12-08-img-03-minimal-app.png)  

Cuando se ejecuta un elemento de la clase App, se entra en el **modo aplicación**. En este modo se apropia del teclado, y ya no se hace eco de todo lo que se teclea, hasta que se termine la app, y se finaliza este modo

## Eventos: test-03.py

En este ejemplo se captura el evento `mount` que se produce cuando se entra en el modo aplicación: es decir, cuando arranca la aplicación. En cuanto se produce ese evento se cambia el color del fondo a azul

```python
#!/usr/bin/env python3

# -- Evento mount: Este evento se genera cuando se entra en el modo
# -- aplicacion
from textual.app import App


class EventApp(App):

    # -- Funcion de retrollamada: Se ejecuta al arrancar la
    # -- aplicación
    def on_mount(self) -> None:

        # -- Cambiar el color del fondo
        self.screen.styles.background = "darkblue"


if __name__ == "__main__":
    app = EventApp()
    app.run()
```

Esto es lo que aparece al ejecutarlo:

![](https://github.com/Obijuan/Learn-Text-UI/blob/main/Log/images/2026-12-08-img-04-blue-background.png)  

## Label: test-04.py 

Este es el programa "hola mundo" que imprime un mensaje en la pantalla. En la aplicación existe la **función generadora** `compose`. Es un generador de widgets. En este ejemplo sólo hay 1 widget: Label(), que crea un widget que consiste únicamente en un texto. La palabra reservada `yield` devuelve el widget y detiene el generador

```python
#!/usr/bin/env python3
from textual.app import App, ComposeResult
from textual.widgets import Label


class HolaMundoApp(App):
    def compose(self) -> ComposeResult:
        yield Label("Hola mundo")


if __name__ == "__main__":
    app = HolaMundoApp()
    app.run()
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-Text-UI/blob/main/Log/images/2026-12-08-img-05-Label.png)  

## Boton: test-05.py

Ejemplo de un botón. Al apretarlo se sale de la aplicación

El botón se crea con la clase `Button()`. Cuando se aprieta se sale de la aplicación. A cada botón creado se le asigna una ideantificación (atributo id), que luego se usa para identificar el pulsador apretado

```python
#!/usr/bin/env python3

from textual.app import App, ComposeResult
from textual.widgets import Button


class MyApp(App):
    def compose(self) -> ComposeResult:
        yield Button("Salir", id="btn-salir")

    # -- Funcion de retrollamada del pulsador
    def on_button_pressed(self, event: Button.Pressed) -> None:

        # -- Comprobar el boton de salir. Si pulsado, se termina
        if event.button.id == "btn-salir":
            self.exit()


if __name__ == "__main__":
    app = MyApp()
    app.run()
```
Este es el resultado:

![](https://github.com/Obijuan/Learn-Text-UI/blob/main/Log/images/2026-12-08-img-06-button.png)  

El testo `Salir` aparece blanco porque tiene el foco (y por tanto, si se aprieta enter se aprieta el botón)

## LEDon: test-06.py

Vamos a crear nuestro propio widget: un LED. Pero empezamos por lo más básico. Es un LED que siempre está encendido. Para dibujarlo hay que llamar al métido `self.update()`, pasándolo como argumento la cadena de texto que dibuja el widget. Lo vamos a dibujar con el carácter `O`

La aplicación construye un led, e invoca a la función `on_mount()`. Esta función es para dibujar el LED inicialmente

```python
#!/usr/bin/env python3
from textual.app import App, ComposeResult
from textual.widgets import Static

# ------ LED encendido


# -- Widget: Un LED siempre encendido
class Led(Static):

    # -- Este método se ejecuta al comienzo
    def on_mount(self):

        # -- Actualizar la visualizacion
        self.update("O")


class MyApp(App):
    def compose(self) -> ComposeResult:
        yield Led()


if __name__ == "__main__":
    app = MyApp()
    app.run()
```

La ejecución NO es muy espectacular. Simplemente muestra el carácter `O`

![](https://github.com/Obijuan/Learn-Text-UI/blob/main/Log/images/2026-12-08-img-07-ledon.png)  

Pero ahora el LED es un WIDGET, y por tanto podemos añadir los métodos que queramos

## LED-button: test-07.py

Ahora creamos el método `set_state()` en el LED, para cambiar su estado. En función de este estado, se dibuja el carácter `*` (apagado) o `O` (encendido)

Desde la aplicación principal se crea un led (que por defecto está apagado). Al apretarse el botón ON se enciende este led

```python
#!/usr/bin/env python3
from textual.app import App, ComposeResult
from textual.widgets import Static, Button


class Led(Static):

    def set_state(self, state: bool):
        """Establecer el estado del LED"""

        # -- Obtener el caracter a mostrar en funcion del estado
        car = "O" if state else "*"

        # -- Actualizar la visualización del widget
        self.update(car)

    def on_mount(self):
        """Dibujar el LED inicial"""

        # -- LED apagado, inicialmente
        self.set_state(False)


class MyApp(App):

    # -- Crear el led
    led = Led()

    # -- Renderizado
    def compose(self) -> ComposeResult:

        # -- Dibujar el LED
        yield self.led

        # -- Dibujar pulsador ON
        yield Button("ON", id="btn_on")

    # -- Retrollamada del boton
    def on_button_pressed(self, event: Button.Pressed) -> None:

        # -- Solo hay un boton: Activar el led!
        self.led.set_state(True)


if __name__ == "__main__":
    app = MyApp()
    app.run()
```

Esto es lo que aparece al arrancar la aplicación:

![](https://github.com/Obijuan/Learn-Text-UI/blob/main/Log/images/2026-12-08-img-08-button-led-off.png)  

Al apretar el botón sucede esto:

![](https://github.com/Obijuan/Learn-Text-UI/blob/main/Log/images/2026-12-08-img-09-button-led-on.png)  

¡El LED cambia de estado!



