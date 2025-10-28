# Cap App — Registro & Asistencia a Capacitaciones

App React (Vite) lista para Vercel y repo GitHub.

## Características
- Crear capacitaciones (título, fecha/hora, lugar, instructor, cupos, notas)
- Registro de asistentes con QR descargable
- Control de asistencia con lector QR (cámara) o código manual
- **Firma digital del asistente** (opcional obligatoria)
- Exportación CSV (inscritos y asistencias)
- Persistencia local (localStorage)

## Ejecutar local
```bash
npm i
npm run dev
```

## Desplegar en Vercel
- Build: `npm run build`
- Output: `dist`

## Publicar en GitHub
```bash
git init
git add .
git commit -m "feat: app capacitaciones con QR + firma"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/cap-app.git
git push -u origin main
```
