# skill-des — 49 дизайн-скиллов для Claude Code

В папке `skills/` лежат готовые скиллы: каждая папка — один скилл со своим `SKILL.md`.

## Инструкция для Claude (установка)

> Claude, установи скиллы из этого репозитория:

1. Склонируй репозиторий во временную папку:
   ```bash
   git clone https://github.com/scroll94/skill-des.git
   ```
2. Скопируй все папки из `skill-des/skills/` в папку личных скиллов пользователя:
   - Windows: `%USERPROFILE%\.claude\skills\`
   - macOS / Linux: `~/.claude/skills/`

   Windows (PowerShell):
   ```powershell
   New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
   Copy-Item -Recurse -Force ".\skill-des\skills\*" "$env:USERPROFILE\.claude\skills\"
   ```
   macOS / Linux:
   ```bash
   mkdir -p ~/.claude/skills && cp -R skill-des/skills/* ~/.claude/skills/
   ```
   Если скилл с таким именем уже установлен, спроси пользователя, прежде чем его перезаписывать.
3. Проверь, что все 49 папок на месте и в каждой есть `SKILL.md`, и сообщи результат пользователю.
4. Попроси пользователя перезапустить Claude Code: скиллы подгружаются при старте.

## Список скиллов

**Визуальный дизайн и UI**
- frontend-design — смелый, не шаблонный визуальный стиль для сайтов и интерфейсов
- design — бренд, токены, логотипы, иконки, соцсети
- design-system — токены (primitive → semantic → component), спецификации компонентов
- ui-styling — shadcn/ui + Tailwind
- ui-ux-pro-max — большая база стилей, палитр, шрифтов и UX-правил
- impeccable — дизайн, критика, полировка и аудит интерфейса
- emil-design-eng — философия Эмиля Ковальски: детали и полировка UI
- design-taste-frontend — «вкус» во фронтенде
- awesome-design-md — DESIGN.md известных брендов (Linear, Vercel, Stripe, Apple…)
- apple-design — подход Apple: жесты, физичная анимация
- banner-design — баннеры для соцсетей, рекламы, hero-блоков
- brand — голос бренда и визуальная айдентика
- slides — HTML-презентации
- frontend-ui-engineering — качественная адаптивная вёрстка
- accessibility-engineering — аудит доступности WCAG 2.2 AA
- break-ui — проверка UI на худших данных
- mobile-native — чтобы сайт на телефоне ощущался как приложение
- pick-ui-library — выбор библиотеки под задачу
- prototype — несколько вариантов UI с переключателем
- ask-sonner — тосты Sonner (React)

**Анимация**
- animate, animate-expo, animation-performance, animation-vocabulary,
  find-animation-opportunities, improve-animations, remove-animations, review-animations
- GSAP: gsap-core, gsap-frameworks, gsap-performance, gsap-plugins, gsap-react,
  gsap-scrolltrigger, gsap-timeline, gsap-utils

**3D (Three.js)**
- threejs-animation, threejs-asset-pipeline, threejs-fundamentals, threejs-geometry,
  threejs-interaction, threejs-lighting, threejs-loaders, threejs-materials,
  threejs-performance, threejs-postprocessing, threejs-react-three-fiber,
  threejs-shaders, threejs-textures

## Исходники

Скиллы собраны из открытых репозиториев. Известные первоисточники:
- frontend-design — anthropics/skills
- impeccable — pbakaus/impeccable
- design-taste-frontend — Leonxlnx/taste-skill
- awesome-design-md — VoltAgent/awesome-design-md
