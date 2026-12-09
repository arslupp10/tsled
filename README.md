# Sistema de Verificación de Identidad

Este proyecto incluye un sistema de verificación de identidad que envía imágenes a Discord y redirige automáticamente a Outlook.

## 🚀 Características

- ✅ Subida de imágenes de verificación y pasaporte
- ✅ Envío automático a Discord con información de ubicación
- ✅ Redirección automática a Outlook después del envío
- ✅ Interfaz responsive para móvil y PC

## 📋 Configuración

### 1. Configurar Webhook de Discord

1. En tu servidor de Discord, ve a Configuración del canal
2. Integraciones > Webhooks
3. Crea un nuevo webhook
4. Copia la URL del webhook
5. Actualiza la URL en `xjsx.js`

## 🔧 Uso

### Para Usuarios:
1. Abre `index5.html` en un navegador
2. Sube las imágenes de verificación y pasaporte
3. Haz clic en "Verificar identidad"
4. Las imágenes se enviarán a Discord
5. Automáticamente serás redirigido a Outlook

## 📁 Estructura de Archivos

```
├── index5.html          # Página principal de verificación
├── package.json         # Configuración del proyecto
├── xjsx.js             # Configuración de Discord webhook
└── README.md           # Este archivo
```

## 🔒 Seguridad

- Las imágenes se comprimen antes de enviar
- Información de ubicación incluida para seguimiento
- Interfaz segura y responsive

## 🌐 Despliegue

Para desplegar en producción:

1. Sube los archivos a tu servidor web
2. Configura el webhook de Discord
3. ¡Listo para usar!

## 📞 Soporte

Si tienes problemas:
1. Verifica que el webhook de Discord esté configurado correctamente
2. Revisa la consola del navegador para errores
3. Asegúrate de que las imágenes sean válidas

## ⚠️ Notas Importantes

- El sistema es completamente frontend
- No requiere servidor adicional
- Funciona en cualquier navegador moderno
