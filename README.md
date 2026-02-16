# Diagramas

Actividad 2

Materia: Programación móvil 1

## Diagrama de clases

```mermaid
classDiagram
InicioDeSesion <|-- Servicio
InicioDeSesion : -String usuario
InicioDeSesion : -String contrasena
InicioDeSesion: +iniciarSesion()
class Servicio{
+iniciarSesion()
}
```

## Diagrama de flujo

```mermaid
flowchart TD
    %% Inicio del proceso
    A([Inicio]) --> B@{ shape: curv-trap, label: "Ingrese su usuario y Contraseña"}
    B--> C[/Leer Usuario y Contraseña/]
    %% Servicio
    C --> D{¿Servicio: <br/>iniciarSesion?}
    %% If
    D -- "Correctos" --> E[/Acceso permitido/]
    D -- "Incorrectos" --> F@{shape: curv-trap, label: "Error: Credenciales inválidas"}

    E-->G(Consumir servicio)
    %% Bucle
    F --> B
    G --> H([Fin])


```
