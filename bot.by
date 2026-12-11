import os
import logging
from telegram.ext import ApplicationBuilder, CommandHandler
from http.server import BaseHTTPRequestHandler, HTTPServer
import threading

# Servidor web falso para mantener a Render feliz
class SimpleHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"Bot is running")

def run_server():
    server = HTTPServer(('0.0.0.0', int(os.environ.get("PORT", 8080))), SimpleHandler)
    server.serve_forever()

async def start(update, context):
    await update.message.reply_text('¡Hola! Soy tu bot, estoy funcionando en la nube.')

if __name__ == '__main__':
    # Iniciar el servidor web en segundo plano
    threading.Thread(target=run_server, daemon=True).start()
    
    # Iniciar el bot
    token = os.environ.get("BOT_TOKEN")
    app = ApplicationBuilder().token(token).build()
    app.add_handler(CommandHandler("start", start))
    app.run_polling()
