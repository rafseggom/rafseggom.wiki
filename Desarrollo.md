# Desarrollo

## Pantalla blanca en Android (Capacitor + Vite)

### El problema

Generas la APK, la instalas y al abrirla se ve todo blanco. No carga nada. Sin embargo, si lanzas la web en local (`npm run dev`) funciona perfectamente.
Si depuras con el cable USB, la consola muestra errores `404` al cargar los scripts `.js` y estilos.

### Causa

Vite configura por defecto las rutas como absolutas (`/`).
Cuando la app corre en un servidor web, funciona bien. Pero en Android, la app corre sobre el sistema de archivos (`file://`). Al buscar `/assets/algo.js`, intenta buscar en la raíz del teléfono en vez de en la carpeta de la app.

### Solución

Hay que cambiar la configuración de Vite para que use rutas relativas (`./`). Así buscará los archivos en la propia carpeta del proyecto.

En el archivo `vite.config.js`:

```javascript
export default defineConfig({
  base: './', // Cambiar '/' por './'
  plugins: [react()],
})
```
Nota: Después de cambiar esto, es obligatorio ejecutar _npm run build_ y _npx cap sync_ para que se apliquen los cambios en la versión nativa.

## Bucles infinitos en CI/CD (Infinite Loops)

### El problema

Al configurar un workflow que automatiza tareas (como subir la versión en el `package.json`), la acción entra en un bucle infinito: se ejecuta, hace un commit, ese commit dispara la acción otra vez, y así sucesivamente. Esto consume todos los minutos de GitHub Actions rápidamente.

### Causa

Por defecto, GitHub Actions reacciona a cualquier evento de `push` en las ramas configuradas. Cuando el propio "runner" de la acción hace un `git push` para actualizar archivos en el repositorio, GitHub detecta un nuevo commit y vuelve a disparar el flujo de trabajo, ya que no diferencia si el push lo hizo un humano o una máquina.

### Solución

Para romper el ciclo, hay que incluir una "etiqueta de salto" en el mensaje del commit automático. GitHub está programado para ignorar commits que contengan ciertas palabras clave.

La más común es `[skip ci]`.

En la configuración de tu archivo `.yml`, el comando de commit debe quedar así:

```bash
git commit -m "chore: update version to $VERSION [skip ci]"
```

**Otras etiquetas válidas:**
* `[ci skip]`
* `no-check: true`
* `/skip-ci`

Nota: Al usar esta etiqueta, GitHub guardará el commit en el historial pero **no** iniciará ninguna Action para ese commit específico, deteniendo el bucle.