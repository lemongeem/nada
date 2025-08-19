# 🚀 Despliegue en Render - Dashboard Solar

## 📋 Pasos para Desplegar en Render

### 1. Preparar el Repositorio
- ✅ El proyecto ya está configurado para Render
- ✅ Base de datos cambiada a SQLite (más simple)
- ✅ Archivos de configuración creados

### 2. Subir a GitHub
```bash
# Inicializar git si no está inicializado
git init

# Agregar todos los archivos
git add .

# Hacer commit inicial
git commit -m "Configuración inicial para Render"

# Agregar repositorio remoto (reemplaza con tu URL)
git remote add origin https://github.com/tu-usuario/tu-repositorio.git

# Subir a GitHub
git push -u origin main
```

### 3. Desplegar en Render

1. **Ir a [render.com](https://render.com)** y crear cuenta
2. **Crear nuevo Web Service**
3. **Conectar tu repositorio de GitHub**
4. **Configuración automática:**
   - **Name:** `solar-hydrogen-dashboard`
   - **Environment:** `Python 3`
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `gunicorn app:app`
   - **Plan:** `Free`

### 4. Variables de Entorno (Opcional)
En Render, puedes agregar:
- `FLASK_ENV=production`
- `DATABASE_URL=solar_data.db`

### 5. Desplegar
- Hacer click en **"Create Web Service"**
- Render construirá automáticamente tu aplicación
- La URL será: `https://tu-app.onrender.com`

## 🔧 Archivos de Configuración Creados

- `render.yaml` - Configuración de Render
- `Procfile` - Comando de inicio
- `runtime.txt` - Versión de Python
- `requirements.txt` - Dependencias actualizadas
- `.gitignore` - Archivos a ignorar

## 📊 Características del Despliegue

- ✅ **Base de datos SQLite** - No requiere configuración externa
- ✅ **Datos de ejemplo** - Se generan automáticamente
- ✅ **Gunicorn** - Servidor WSGI para producción
- ✅ **Plan gratuito** - Funciona en el tier gratuito de Render

## 🚨 Notas Importantes

1. **Plan gratuito:** La app se "duerme" después de 15 minutos de inactividad
2. **Primera carga:** Puede tardar 1-2 minutos en "despertar"
3. **Base de datos:** Los datos se reinician cada vez que se despliega
4. **Límites:** 750 horas/mes en plan gratuito

## 🧪 Probar Localmente

```bash
# Instalar dependencias
pip install -r requirements.txt

# Ejecutar
python app.py

# Abrir http://localhost:5000
```

## 🔄 Actualizaciones

Para actualizar en Render:
```bash
git add .
git commit -m "Nueva funcionalidad"
git push origin main
# Render se actualiza automáticamente
```

---

**¡Tu dashboard solar estará disponible en la web en minutos!** 🌞⚡
