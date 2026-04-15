🤖 Enterprise Omnichannel AI Agent (n8n + Chatwoot + RAG + Calendar)

![alt text](https://raw.githubusercontent.com/Vangard-Repo/ai-omnichannel-customer-agent/main/ai-omnicanal-b2b-agent.PNG)


🚀 Sobre este Proyecto
Este repositorio contiene la arquitectura de un Asistente Virtual B2B de Nivel Corporativo, diseñado actualmente para operar en entornos de alta exigencia.
No es un simple bot de respuestas automáticas; es un recepcionista inteligente capaz de agendar citas, consultar bases de datos complejas, entender notas de voz e imágenes, y lo más importante: sabe cuándo guardar silencio y transferir la conversación a un agente humano.

💬 ¿Quieres probar este bot en vivo? Entra a mi web y escríbeme en el chat: vangard-ai.com

🧠 Características Principales (Arquitectura Avanzada)

🧑‍💻 Emulación Humana (Message Chunking):
El sistema no envía "muros de texto" robóticos. El LLM procesa la respuesta y un sistema de Output Parsers la divide en 2 o 3 mensajes cortos, enviándolos con pausas calculadas (delays) que imitan el tiempo de tecleo de un humano.

📅 Gestión Dinámica de Citas (Google Calendar API):
El agente verifica la disponibilidad en tiempo real, negocia la fecha con el cliente, crea el evento, e incluso permite reprogramar o cancelar citas de forma conversacional sin intervención humana.

🤝 Protocolo de Handoff (Asistencia Humana):
Si el cliente solicita hablar con un humano o la IA no tiene la respuesta, el bot activa el sub-flujo Vangard_Asistencia_Humana:
Manda una alerta inmediata al equipo vía Slack y un mensaje de WhatsApp al dueño del negocio.
Cambia su estado a OFF (mute) temporalmente para que el agente de ventas pueda cerrar el trato sin que el bot interfiera.

🎙️👁️ Soporte Multimodal:
Integra Whisper v3 Turbo para escuchar notas de voz y Gemini 2.5 Flash para ver imágenes, permitiendo al usuario comunicarse como lo haría con un amigo.

🗄️ Infraestructura Escalable:
PostgreSQL: Para mantener la memoria persistente del chat (Context Window).
Redis: Sistema de encolamiento (Queuing) y estados para soportar picos de cientos de mensajes simultáneos sin colapsar.
Qdrant (Vector DB): Base de datos de conocimiento (RAG) con toda la información de los servicios de la empresa.
Langfuse: Sistema de telemetría y observabilidad para monitorear el consumo de tokens, calidad de las respuestas y comportamiento del agente en tiempo real.

🛠️ Stack Tecnológico Utilizado
Orquestador: n8n (Self-hosted)
Canales: Chatwoot (Omnicanal) / Evolution API (WhatsApp) / Slack (Notificaciones)
Modelos AI: DeepSeek (Razonamiento Básico), OpenAI GPT-4o-mini (Formateo Humano), Gemini 2.5 Flash (Visión), Whisper (Audio)
Bases de Datos: PostgreSQL, Redis, Qdrant
Observabilidad: Langfuse

⚠️ Nota de Seguridad
El archivo .json proporcionado está sanitizado. Las credenciales de bases de datos, webhooks, URLs de Evolution API, Chatwoot y tokens de LLMs han sido removidas para proteger la infraestructura. Este flujo requiere configuración experta de webhooks bidireccionales y servidores VPS.

💼 ¿Necesitas un Agente así para tu empresa?
Un sistema de esta magnitud aumenta drásticamente la tasa de conversión, filtra leads no calificados y le devuelve a tu equipo de ventas cientos de horas al mes.

🌐 Visita mi web corporativa: vangard-ai.com

📩 Contrátame a través de Workana: Mi Perfil de Workana
