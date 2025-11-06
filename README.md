# PandaVen - Flutter

Aplicación Flutter que convierte cualquier página web en una aplicación móvil usando WebView (similar a un iframe).

## Características

- ✅ Convierte cualquier sitio web en una app móvil
- ✅ Navegación completa (atrás, adelante, recargar)
- ✅ Barra de URL con búsqueda
- ✅ Indicador de progreso de carga
- ✅ Soporte para JavaScript
- ✅ Interfaz moderna y fácil de usar

## Requisitos

- Flutter SDK 3.0.0 o superior
- Dart SDK 3.0.0 o superior
- Android Studio / VS Code con extensiones de Flutter
- Android SDK (para Android)
- Xcode (para iOS - solo en macOS)

## Instalación

1. Clona o descarga este proyecto

2. Instala las dependencias:
```bash
flutter pub get
```

3. Ejecuta la aplicación:
```bash
# Para Android
flutter run

# Para iOS (solo macOS)
flutter run -d ios

# Para Web
flutter run -d chrome
```

## Uso

1. Al abrir la app, verás una página web predeterminada
2. Para cambiar la URL:
   - Escribe en la barra de URL y presiona Enter
   - O haz clic en el botón de búsqueda (🔍) para abrir un diálogo
3. Usa los botones de navegación:
   - ⬅️ Atrás: Regresa a la página anterior
   - ➡️ Adelante: Avanza a la siguiente página
   - 🏠 Inicio: Vuelve a la página inicial
   - 🔄 Recargar: Recarga la página actual

## Personalización

Para cambiar la URL inicial, edita el archivo `lib/main.dart`:

```dart
String _currentUrl = 'https://tu-web-aqui.com';
```

## Plataformas Soportadas

- ✅ Android
- ✅ iOS
- ✅ Web (con limitaciones)

## Dependencias

- `webview_flutter`: ^4.4.2 - Widget WebView principal
- `webview_flutter_android`: ^3.10.7 - Soporte para Android
- `webview_flutter_wkwebview`: ^3.9.4 - Soporte para iOS

## Notas

- Algunas páginas web pueden tener restricciones que impidan su carga en un WebView
- Las páginas web con autenticación compleja pueden requerir configuración adicional
- El rendimiento puede variar según el sitio web que se cargue

## Licencia

Este proyecto es de código abierto y está disponible para uso personal y comercial.

