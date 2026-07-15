# Práctica: Agente de Q-learning para respuesta a incidentes
Libreta de práctica para los estudiantes del curso CIB-209, Temas Especiales en Seguridad de Datos y Sistemas
## Aviso sobre los datos
Este ejercicio no usa datos reales ni un archivo de datos. El entorno de simulación, los niveles de alerta, la probabilidad de que cada nivel corresponda a un ataque real y la matriz de recompensa, se define completamente en el código y busca ilustrar los conceptos de aprendizaje por refuerzo, no reproducir el comportamiento exacto de un SOC real.
## Cómo ejecutar en Binder
1. Abrir el repositorio en Binder con el botón de abajo:
[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/wrodriguez-cenfotec/ejercicio4_agente_respuesta_incidentes_qlearning/HEAD?urlpath=%2Fdoc%2Ftree%2Fejercicio4_agente_respuesta_incidentes_qlearning.ipynb)
2. La primera carga tarda unos minutos mientras se construye el entorno. Tener paciencia.
3. Ejecutar las celdas en orden, de arriba hacia abajo.
4. La sesión de Binder es temporal. Antes de cerrar, descargar la libreta o guardar capturas de los resultados.
## Qué hace la libreta
- Define un entorno simulado de niveles de alerta y una matriz de recompensa según la naturaleza real del evento.
- Entrena un agente con Q-learning tabular durante 20000 episodios.
- Grafica la curva de recompensa promedio para verificar si el entrenamiento convergió.
- Extrae la política aprendida, es decir, la acción recomendada para cada nivel de alerta.
- Sutton y Barto, Reinforcement Learning, An Introduction. http://incompleteideas.net/book/the-book-2nd.html
- OpenAI, Spinning Up, conceptos clave de RL. https://spinningup.openai.com/en/latest/spinningup/rl_intro.html
- Binder. https://mybinder.org/
