# Wiki Personal

Recopilación de errores técnicos, problemas de configuración y soluciones que he ido encontrando en mis proyectos. El objetivo es documentar la solución para no perder tiempo buscando lo mismo dos veces y tomar nota de ello por si a alguien le puede ser de utilidad.

## Índices

* [Desarrollo](./Desarrollo)
* [DevOps y CI-CD](./DevOps-CI-CD)

# Desarrollo

## Pantalla blanca en Android (Capacitor + Vite)

**El problema**
Generas la APK, la instalas y al abrirla se ve todo blanco. No carga nada. Sin embargo, si lanzas la web en local (`npm run dev`) funciona perfectamente.
Si depuras con el cable USB, la consola muestra errores 404 al cargar los scripts `.js` y estilos.

**Causa**
Vite configura por defecto las rutas como absolutas (`/`).
Cuando la app corre en un servidor web, funciona. Pero en Android, la app corre sobre el sistema de archivos (`file://`). Al buscar `/assets/algo.js`, intenta buscar en la raíz del teléfono en vez de en la carpeta de la app.

**Solución**
Hay que cambiar la configuración de Vite para que use rutas relativas (`./`). Así buscará los archivos en la propia carpeta.

En el archivo `vite.config.js`:

```javascript
export default defineConfig({
  base: './', // Cambiar '/' por './'
  plugins: [react()],
})
```
Nota: Después de cambiar esto, hay que hacer npm run build y npx cap sync otra vez.