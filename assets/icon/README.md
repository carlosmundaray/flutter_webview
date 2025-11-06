# Instrucciones para el Ícono de la App

## 📋 Pasos para configurar tu logo como ícono:

1. **Guarda tu logo** en esta carpeta con el nombre `icon.png`
   - Recomendado: 1024x1024 píxeles
   - Formato: PNG con fondo transparente (preferible) o con fondo blanco
   - El logo debe ser cuadrado

2. **Una vez que hayas guardado el archivo**, ejecuta estos comandos:

```bash
# Instala las dependencias
flutter pub get

# Genera todos los íconos automáticamente
dart run flutter_launcher_icons
```

3. **¡Listo!** Los íconos se generarán automáticamente en todas las resoluciones necesarias para Android.

## 📝 Notas:

- Si tu logo tiene fondo transparente, se aplicará sobre un fondo blanco
- Si prefieres otro color de fondo, edita el archivo `pubspec.yaml` y cambia `adaptive_icon_background: "#FFFFFF"` por el color que desees
- El formato debe ser PNG para mantener la calidad

## 🎨 Requisitos del ícono:

- **Tamaño recomendado**: 1024x1024 píxeles
- **Formato**: PNG
- **Fondo**: Transparente o blanco
- **Forma**: Cuadrada (1:1)

