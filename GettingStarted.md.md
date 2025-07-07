# Primeros Pasos en Dividis

## Introducción
¡Bienvenido/a al equipo de Dividis! Esta guía te ayudará a integrarte rápidamente al flujo de trabajo profesional del proyecto. Aquí aprenderás cómo clonar el repositorio, crear ramas para tus mejoras, y contribuir siguiendo las mejores prácticas de GitHub.

## Requisitos Previos

- Tener una cuenta en [GitHub](https://github.com/)
- Tener instalado [Git](https://git-scm.com/) en tu equipo
- Un editor de código (recomendado: [Visual Studio Code](https://code.visualstudio.com/))
- Acceso al repositorio de Dividis (solicítalo a tu líder de proyecto si aún no lo tienes)

## Procedimiento para Contribuir

### 1. Clona el repositorio

Abre la terminal y ejecuta:

```bash
git clone https://github.com/tu-organizacion/dividis.git
cd dividis
```

### 2. Crea una nueva rama para tu mejora

Siempre trabaja en una rama diferente a `main` o `develop`. Usa un nombre descriptivo para tu rama:

```bash
git checkout -b feature/nombre-de-tu-mejora
```

Ejemplo:  
`git checkout -b feature/agregar-login-social`

### 3. Realiza tus cambios

Haz los cambios necesarios en el código. Recuerda seguir las convenciones del proyecto y comentar tu código cuando sea necesario.

### 4. Guarda y sube tus cambios

Agrega los archivos modificados y realiza un commit con un mensaje claro:

```bash
git add .
git commit -m "Descripción breve de la mejora o corrección"
```

Sube tu rama al repositorio remoto:

```bash
git push origin feature/nombre-de-tu-mejora
```

### 5. Crea un Pull Request (PR)

- Ve a la página del repositorio en GitHub.
- Haz clic en "Compare & pull request" o "New pull request".
- Elige tu rama como origen y `develop` (o la rama indicada por el equipo) como destino.
- Escribe una descripción clara de los cambios realizados.
- Solicita revisión a tu líder o compañeros.

### 6. Revisión y Merge

- Espera la revisión de tu PR.
- Realiza los cambios sugeridos si es necesario.
- Cuando tu PR sea aprobado, un responsable lo integrará a la rama principal.

## Buenas Prácticas

- Haz commits pequeños y descriptivos.
- No subas archivos innecesarios (usa `.gitignore`).
- Actualiza tu rama frecuentemente con los últimos cambios de `develop`:
  ```bash
  git checkout develop
  git pull origin develop
  git checkout feature/nombre-de-tu-mejora
  git merge develop
  ```
- Resuelve conflictos antes de solicitar el PR.

## Recursos Útiles

- [Guía oficial de GitHub Flow (español)](https://docs.github.com/es/get-started/quickstart/github-flow)
- [Convenciones de código del proyecto](./CodingStandards.md) *(agrega este archivo si aplica)*

---

## Próximos Pasos

- [Contexto del Producto](ProductContext.md)
- [Características](Features.md)
- [Roadmap](Roadmap.md)
- [Guia de Testing](GuiaTesting.md)

¡Gracias por sumarte a Dividis! Si tienes dudas, pregunta a tu mentor o líder de