# Random User Lab

Laboratorio de Flutter para consumir la API pública de RandomUser usando el paquete `http` y `FutureBuilder`.

## Descripción

Esta aplicación muestra información de usuarios aleatorios obtenidos de la API [randomuser.me](https://randomuser.me/api/). La app demuestra cómo:

- Consumir una API REST con el paquete `http`
- Mapear JSON a modelos Dart
- Manejar estados de carga, error y éxito con `FutureBuilder`

## Características

- ✅ Consumo de API REST con `http`
- ✅ Modelo de datos `RandomUser`
- ✅ Manejo de estados con `FutureBuilder`
- ✅ Interfaz con Material Design
- ✅ Botón para recargar nuevos usuarios

## Instalación

1. Asegúrate de tener Flutter instalado
2. Clona o descarga este proyecto
3. Ejecuta en la terminal:
   ```bash
   flutter pub get
   ```
4. Ejecuta la app:
   ```bash
   flutter run
   ```

## Estructura del Proyecto

```
lib/
  ├── main.dart          # Pantalla principal y lógica de la API
  └── random_user.dart   # Modelo de datos RandomUser
```

## Conceptos Clave

### Future y async/await
- `Future<RandomUser>` indica que la función es asíncrona y devolverá un `RandomUser` en el futuro
- `async/await` permite esperar operaciones asíncronas sin bloquear la UI

### JSON y Modelos
- `jsonDecode()` convierte el texto JSON en un `Map<String, dynamic>`
- El factory constructor `fromJson()` mapea el JSON a nuestro modelo Dart

### FutureBuilder
- Observa un `Future` y reconstruye la UI cuando cambia su estado
- Maneja tres estados: `waiting` (cargando), `hasError` (error), `hasData` (éxito)

## API Utilizada

- **URL**: https://randomuser.me/api/
- **Método**: GET
- **Respuesta**: JSON con un arreglo `results` que contiene información del usuario

## Autor

Proyecto creado como laboratorio educativo.

