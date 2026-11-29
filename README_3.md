1. Funcionalidad
• Resultado esperado: Todos los comandos activos con el prefijo ! se ejecutan correctamente y devuelven la información esperada sobre cambio climático o pruebas básicas (ping).
• Tareas y prioridades:
• [Alta] Probar !ping y !hola para verificar conexión básica y respuesta en el canal.
• [Alta] Probar los comandos informativos activos (!cambioq, !cambioa, !cambiog, !cambiof, !cambioi) y comprobar que devuelven el texto adecuado.
• [Alta] Comprobar y corregir los comandos que no tienen @bot.command() (cambiofa, cambioga, cambioa2) para verificar si deben activarse o eliminarse de la ayuda.
• [Media] Probar comandos inexistentes (por ejemplo, !noexiste) y confirmar que no provocan excepciones no controladas en la consola.
2. Síntesis de voz y rendimiento asíncrono
• Resultado esperado: Los comandos con lectura en voz alta (!hola2, !hello, !ping2, !cambioqa, !cambioia, !ayudame2, y los comandos 2/a corregidos) envían el mensaje al canal y reproducen el audio en macOS sin congelar ni bloquear el bot.
• Tareas y prioridades:
• [Alta] Ejecutar !ping2 y !cambioqa y comprobar que el mensaje aparece en Discord y suena la voz por los altavoces.
• [Media] Verificar que la función speak usa la voz esperada en cada comando (por ejemplo, inglés en !hello y español en los comandos en español) sin sobrescribirse por definiciones repetidas.
• [Media] Enviar un comando normal (como !ping) justo mientras suena una lectura larga (!ayudame2) para confirmar que el bot responde sin quedarse bloqueado.
3. Interfaz y mensajes en Discord
• Resultado esperado: Los mensajes se muestran limpios, legibles, dentro del límite de caracteres de Discord (2000 caracteres) y con una ayuda coherente.
• Tareas y prioridades:
• [Media] Probar !ayudame y !ayudame2 y comprobar que la longitud total del mensaje no supera los 2000 caracteres.
• [Media] Revisar que cada comando listado en !ayudame exista realmente y haga lo que indica su descripción.
• [Baja] Comprobar la sangría y el formato de los textos multilínea para que se lean bien tanto en escritorio como en móvil.
4. Seguridad y configuración
• Resultado esperado: El token del bot queda protegido fuera del código fuente y el bot arranca de forma limpia con la configuración correcta.
• Tareas y prioridades:
• [Alta] Mover el token de Discord de bot.run('...') a una variable de entorno (os.getenv(...)) o archivo .env y comprobar que el bot inicia igual.
• [Alta] Verificar que el token real no quede visible en archivos subidos a Git o compartidos en el código.
• [Media] Comprobar que intents.message_content = True está habilitado tanto en el código como en el portal de desarrolladores de Discord para que los comandos con ! funcionen.
