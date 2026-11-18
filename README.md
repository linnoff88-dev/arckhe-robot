# ðŸ¦¾ RobÃ³tica do Zero ao Expert â€” ediÃ§Ã£o 2026

Curso aberto e gratuito do **INEMA.CLUB**: do primeiro LED no ESP32 ao braÃ§o robÃ³tico que aprende por demonstraÃ§Ã£o. Sem carga horÃ¡ria: cada trilha resolve um problema e vocÃª entra pela que precisa hoje.

**Acesse:** [PortuguÃªs](https://inematds.github.io/robot/) Â· [English](https://inematds.github.io/robot/en/) Â· [EspaÃ±ol](https://inematds.github.io/robot/es/)

## Trilhas

| Trilha | MÃ³dulos |
|---|---|
| 1 Â· Primeiros passos | O que Ã© um robÃ´ e o seu kit Â· EletrÃ´nica essencial Â· ESP32: o primeiro programa Â· Sensores Â· Motores e energia Â· **Projeto:** rover que desvia de obstÃ¡culos |
| 2 Â· RobÃ´ autÃ´nomo | Controle pelo celular (Wi-Fi e BLE) Â· IMU e encoders Â· Controle PID Â· VÃ¡rias tarefas ao mesmo tempo Â· Telemetria Â· **Projeto:** seguidor de linha com PID |
| 3 Â· VisÃ£o e IA embarcada | Raspberry Pi 5 e Linux Â· CÃ¢mera e OpenCV Â· YOLO26 Â· IA no microcontrolador Â· Pi conversa com o ESP32 Â· **Projeto:** robÃ´ que segue um objeto |
| 4 Â· ROS 2 e navegaÃ§Ã£o | ROS 2 sem medo Â· URDF e Gazebo Â· micro-ROS no ESP32 Â· LiDAR e SLAM Â· Nav2 Â· **Projeto:** robÃ´ que mapeia e navega |
| 5 Â· IA moderna e braÃ§o robÃ³tico | LLM como cÃ©rebro Â· Voz local Â· SO-101 e LeRobot Â· Aprender por demonstraÃ§Ã£o Â· Simular antes do real Â· **Projeto final:** robÃ´ assistente |
| 6 Â· Para o professor | Como ministrar este curso (turmas, kits, avaliaÃ§Ã£o, seguranÃ§a) |

SÃ£o 31 mÃ³dulos e 188 tÃ³picos. Cada mÃ³dulo tem explicaÃ§Ã£o, diagramas, cÃ³digo pronto para copiar e "como verificar". O progresso, as dÃºvidas e as anotaÃ§Ãµes ficam salvos no seu navegador, e vocÃª pode exportÃ¡-los em "Minha jornada".

## O que mudou na ediÃ§Ã£o 2026

- Formato novo (INEMA curso v2), com progresso, anotaÃ§Ãµes e temas de leitura.
- ConteÃºdo atualizado: ESP32 core 3.x (`ledcAttach`), ROS 2 Lyrical/Jazzy, Gazebo, YOLO26, LeRobot com o braÃ§o SO-101.
- Todos os sketches de ESP32 compilados com `arduino-cli` + esp32 core 3.3.12.
- Trilha 6 nova, para quem vai dar o curso em escola ou clube.
- A versÃ£o antiga continua em [/robot/v1/](https://inematds.github.io/robot/v1/).

## Estrutura do repositÃ³rio

```
docs/              site publicado (GitHub Pages)
  index.html       landing
  curso/trilhaN/   Ã­ndice e mÃ³dulos de cada trilha
  curso/_shared/   manifesto, convenÃ§Ãµes, currÃ­culo, fatos conferidos
  en/  es/         versÃµes traduzidas (geradas)
  v1/              site antigo
i18n/              catÃ¡logo PT e traduÃ§Ãµes EN/ES (cache)
scripts/           validate.py, compile-check.py, browser-check.cjs, localization.py, translate.py, render-locales.py
```

Para conferir: `python3 scripts/validate.py pt|en|es` e `python3 scripts/compile-check.py <filtro>`.

---

## English

**Robotics from Zero to Expert, 2026 edition.** A free, open INEMA.CLUB course that goes from your first LED on an ESP32 to a robot arm that learns by demonstration. Six tracks (first steps, autonomous robot, vision and edge AI, ROS 2 and navigation, modern AI and the SO-101 arm, and a track for teachers), 31 modules, no fixed schedule. â†’ [inematds.github.io/robot/en/](https://inematds.github.io/robot/en/)

## EspaÃ±ol

**RobÃ³tica de Cero a Experto, ediciÃ³n 2026.** Curso abierto y gratuito de INEMA.CLUB: del primer LED en el ESP32 al brazo robÃ³tico que aprende por demostraciÃ³n. Seis rutas (primeros pasos, robot autÃ³nomo, visiÃ³n e IA embebida, ROS 2 y navegaciÃ³n, IA moderna y el brazo SO-101, y una ruta para el docente), 31 mÃ³dulos, sin carga horaria. â†’ [inematds.github.io/robot/es/](https://inematds.github.io/robot/es/)

## Mais no INEMA.CLUB

- [Ficha deste curso](https://www.inema.club/cursos/29-robotica-do-zero-ao-expert-do-primeiro-led-ao-robo-com-ia/)
- [Guia: como aprender inteligÃªncia artificial](https://www.inema.club/aprender-inteligencia-artificial/)
- [Todos os cursos](https://www.inema.club/cursos/)

## LicenÃ§a

MIT. Veja [LICENSE](LICENSE).

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe