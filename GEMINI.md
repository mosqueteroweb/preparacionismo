# Reglas y Guías de Desarrollo · Wiki Prep (Preparacionismo)

Este repositorio contiene la wiki **Wiki Preparacionismo** (**Wiki Prep**), construida con **MkDocs Material** y desplegada automáticamente en **GitHub Pages** mediante GitHub Actions.

## 📂 Estructura del Sitio

- `mkdocs.yml`: Configuración general del sitio (tema Material, paleta brown/orange, búsqueda, extensiones markdown).
- `docs/`: Directorio raíz de contenidos:
  - **Escenarios de Emergencia**:
    - `docs/inundacion/`: Protocolos, decálogos y evacuación ante riadas e inundaciones.
    - `docs/fuego/`: Prevención y escape ante incendios forestales y domésticos.
    - `docs/nevadas/`: Aislamiento, frío extremo y tormentas de nieve.
    - `docs/virus-confinamiento/`: Confinamiento, higiene, aislamiento y cuarentenas.
    - `docs/apagon/`: Cortes eléctricos prolongados y resiliencia energética.
  - **Ejes Transversales**:
    - `docs/agua/`: Potabilización, almacenamiento y racionamiento.
    - `docs/alimentacion/`: Despensa de emergencia, conservación y cocina sin suministros.
    - `docs/salud/`: Primeros auxilios, traumatología, botiquín táctico/familiar y medicamentos.
    - `docs/comunicaciones/`: Radio (walkies, PMR, onda corta), frecuencias de emergencia y enlaces.
    - `docs/documentacion/`: Copias de seguridad de identidad, escrituras y planes de emergencia.
    - `docs/energia-luz/`: Baterías, paneles solares portátiles, linternas y generadores.
    - `docs/herramientas/`: Herramientas esenciales, corte, fijación y mantenimiento.
  - **Recursos multimedia**:
    - `docs/img/`: Infografías, fotos de material y diagramas.
    - `docs/video/`: Vídeos explicativos o tutoriales prácticos.
    - `docs/pdf/`: Manuales oficiales, guías de protección civil y descargables.

---

## ✍️ Estándares para Crear y Editar Artículos

1. **Nomenclatura**:
   - Nombre de archivo en formato kebab-case: `docs/<seccion>/protocolo-nombre.md`.
2. **Estructura y Tono**:
   - Tono directo, práctico, protocolario y orientado a la acción y seguridad.
   - Uso de listas numeradas para pasos secuenciales de evacuación o actuación inmediata.
   - Uso de avisos destacados:
     ```markdown
     !!! danger "Riesgo Crítico / Prioridad Absoluta"
         Acciones peligrosas o advertencias vitales.

     !!! warning "Atención"
         Precauciones técnicas o logísticas.

     !!! tip "Consejo / Material Recomendado"
         Buenas prácticas o recomendaciones de equipo.
     ```
3. **Infografías y Multimedia**:
   - Embeber infografías en la cabecera o paso correspondiente:
     ```markdown
     <img src="../img/nombre-infografia.jpg" alt="Descripción" style="max-width:100%;border:1px solid #ccc;border-radius:8px;margin-bottom:1rem;">
     ```
   - Vídeos locales embebidos con `<video controls preload="none" src="../video/nombre.mp4">` o YouTube con `<iframe>`.

4. **Indexación y Navegación**:
   - Actualizar el `index.md` de la sección correspondiente dentro de la cuadrícula de tarjetas (`<div class="grid cards" markdown>`).
   - Mantener alineado `docs/.pages` y los `.pages` de cada subdirectorio.

---

## 🛠️ Comprobación y Despliegue

1. **Validación local**:
   - Ejecutar `mkdocs build` para verificar que la compilación concluye sin errores ni enlaces rotos.
2. **Publicación automática**:
   - Al hacer `git push` a la rama `main`, el workflow `.github/workflows/build.yml` compila el sitio y lo publica en `https://mosqueteroweb.github.io/preparacionismo/`.

---

## ⚡ Regla Permanente de Flujo Completo
- Al añadir o actualizar contenido en la wiki:
  1. Crear el artículo y descargar o generar los recursos multimedia necesarios en local.
  2. **Indexar y actualizar menús**: Actualizar las tarjetas en el `index.md` de la sección y los archivos `.pages` de navegación lateral de la subcategoría correspondiente.
  3. Validar la compilación con `mkdocs build`.
  4. **Ejecutar siempre en local y subir a GitHub (`git add`, `git commit`, `git push origin main`) de forma directa y automática, sin preguntar.**
  5. **Verificar con `gh run watch` o `gh run list` que el GitHub Action ha finalizado con éxito (`completed / success`) sin errores de despliegue.**
  6. **Entregar al usuario únicamente el enlace web directo al artículo publicado, sin incluir resúmenes ni listas de tareas al final.**

