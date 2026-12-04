---
id: SRS-01
tipo: SRS
titulo: Requisitos de Simulador de Agujero Negro
estado: borrador
version: 0.1
autor: Samara y Alecsis
fecha: 2026-12-04
depende_de: [VISION-00]
trazabilidad:
  origen: [VISION-00]
  afecta: [SDD-01]
---

# SRS-01 — Requisitos de Simulador de Agujero Negro

## 1. Glosario
| Término | Definición |
|---|---|
| **Ray-marching** | Técnica de renderizado en GPU que calcula paso a paso la trayectoria de un rayo de luz a través de un espacio deformado. |
| **Radio de Schwarzschild ($R_s$)** | El radio del horizonte de sucesos; el límite a partir del cual la luz no puede escapar del agujero negro. |
| **Efecto Doppler Relativista** | Cambio visual en los colores del disco de acreción: la luz se desplaza al azul (brillante) cuando el gas gira hacia la cámara y al rojo (tenue) cuando se aleja. |
| **Esfera de fotones** | Región esférica en $r = 1.5 R_s$ donde la luz orbita en círculos antes de caer o escapar. Define el tamaño visual de la sombra oscura. |

## 2. Áreas del sistema
| AA | Área |
|---|---|
| 01 | Motor Físico y Renderizado (Shaders) |
| 02 | Interfaz de Usuario y Controles (Cámara y HUD) |

## 3. Requisitos funcionales

### FR-01-001 — Lente Gravitacional y Fondo Estelar
- **Descripción:** El sistema debe deformar visualmente un fondo de estrellas basándose en la gravedad de la masa central, simulando el anillo de Einstein.
- **Prioridad:** Must
- **Decidió:** (pareja)
- **CA1 — Dado** un agujero negro activo en el centro, **cuando** el usuario mueve la cámara, **entonces** las estrellas de fondo deben curvarse y duplicarse alrededor del borde oscuro sin generar cortes rectos.
- **CA2 — Dado** el renderizado en curso, **cuando** un rayo de luz pasa lejos de la masa ($r > 35.0$), **entonces** el rayo sigue una trayectoria recta sin distorsión matemática.

### FR-01-002 — Absorción en el Horizonte de Sucesos
- **Descripción:** La luz que cruce el límite crítico del agujero negro debe dejar de renderizarse, formando la sombra negra.
- **Prioridad:** Must
- **Decidió:** (pareja)
- **CA1 — Dado** un rayo de luz entrante, **cuando** su distancia al centro es menor o igual al Radio de Schwarzschild ($r \le R_s$), **entonces** el píxel se renderiza como negro puro (color RGB 0,0,0).
- **CA2 — Dado** un rayo de luz entrante, **cuando** la distancia es exactamente $r = 1.5 R_s$, **entonces** el rayo entra en órbita inestable, trazando el borde exacto de la sombra esférica visible.

### FR-02-001 — Controles Orbitales de Cámara
- **Descripción:** El usuario puede orbitar libremente alrededor del agujero negro usando el mouse.
- **Prioridad:** Must
- **Decidió:** (pareja)
- **CA1 — Dado** el lienzo cargado, **cuando** el usuario hace clic izquierdo y arrastra el cursor, **entonces** la cámara rota alrededor del agujero negro actualizando los ejes de guiñada (yaw) y cabeceo (pitch).
- **CA2 — Dado** un usuario arrastrando el mouse fuera de los límites superior o inferior, **cuando** el cabeceo supera los $\pm 1.5$ radianes, **entonces** la cámara se bloquea para evitar dar vueltas de campana (gimbal lock).

### FR-02-002 — Alternancia de Cuadrícula Espacial
- **Descripción:** El usuario puede encender o apagar una cuadrícula celeste para visualizar mejor la deformación del espacio-tiempo.
- **Prioridad:** Should
- **Decidió:** (pareja)
- **CA1 — Dado** el simulador activo, **cuando** el usuario presiona la tecla "G", **entonces** aparece una cuadrícula azul de coordenadas sobre el fondo espacial.
- **CA2 — Dado** que la cuadrícula está encendida, **cuando** se vuelve a presionar "G", **entonces** la cuadrícula desaparece dejando solo el ruido procedural de las estrellas.

## 4. Reglas del negocio (BR)
| ID | Regla | Decidió |
|---|---|---|
| BR-001 | La masa y el Radio de Schwarzschild ($R_s$) nunca pueden ser valores negativos ni cero; el mínimo absoluto matemático es $0.001$. | (pareja) |
| BR-002 | El paso de integración de tiempo en el shader (dt) debe ser adaptativo: pequeño cerca del horizonte de sucesos para no saltarse la colisión, y grande lejos para mantener el rendimiento. | (pareja) |

## 5. Requisitos no funcionales (NFR), incluida la seguridad
| ID | Métrica | Umbral | Verificación |
|---|---|---|---|
| NFR-001 | Rendimiento en GPU estándar (ej. NVIDIA GTX 1050) | $\ge 30$ FPS estables | Prueba automática / manual monitoreando los cuadros por segundo al rotar la cámara. |
| NFR-002 | Compatibilidad de API gráfica | 100% nativo | El código debe compilar el Fragment Shader en `#version 300 es` (WebGL2) sin arrojar errores de consola. |
| NFR-003 | Seguridad: Validación de entradas (ASVS 2.2.1) | No aplica inyección de código | Si se implementan sliders HTML futuros para la masa, los valores se sanitizan con `parseFloat()` y se limitan por código (clamp) antes de pasar al shader como *uniforms*. Prueba automática. |

## 6. Supuestos
| ID | Supuesto | Etiqueta | Fuente / justificación |
|---|---|---|---|
| SUP-001 | Los navegadores de los usuarios tendrán soporte nativo para WebGL2 habilitado. | [supuesto] | Estándar actual en Chrome/Edge/Firefox; necesario para evitar fallos de inicialización del canvas. |

## 7. Preguntas abiertas
| ID | Pregunta | Respuesta | Quién respondió | Estado |
|---|---|---|---|---|
| PA-001 | ¿Se agregará en esta fase un disco de acreción con textura de ruido procedural, o el MVP inicial será solo la lente gravitacional contra el fondo de estrellas? | | | abierta |

## 8. Historial
| Versión | Fecha | Cambio | Origen |
|---|---|---|---|
| 0.1 | 2026-12-04 | Borrador inicial | VISION-00 |