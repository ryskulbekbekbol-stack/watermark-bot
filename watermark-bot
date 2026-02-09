import logging
import os
from telegram import Update
from telegram.ext import (
    Application, 
    CommandHandler, 
    MessageHandler, 
    filters, 
    ContextTypes, 
    ConversationHandler
)
from io import BytesIO

# Настройка логирования
logging.basicConfig(
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    level=logging.INFO
)
logger = logging.getLogger(__name__)

# Состояния для ConversationHandler
WAITING_FOR_FILE, WAITING_FOR_NEW_NAME = range(2)

# ⚠️ ВАШ ТОКЕН БОТА ЗДЕСЬ ⚠️
TOKEN = "8221052184:AAFGjj3zabbZvrs_oOrZ_-tJu_YGVSkS9M4"

async def start_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Команда /start"""
    welcome_text = (
        "📁 File Renamer Bot 📁\n\n"
        "Я помогу переименовать ваши файлы!\n\n"
        "Как использовать:\n"
        "1. Отправьте мне файл\n"
        "2. Введите новое имя\n"
        "3. Получите переименованный файл\n\n"
        "Поддерживаемые форматы:\n"
        "• Документы (PDF, DOC, TXT)\n"
        "• Изображения (JPG, PNG)\n"
        "• Архивы (ZIP, RAR)\n"
        "• Аудио/Видео (MP3, MP4)\n\n"
        "Команды:\n"
        "/rename - начать переименование\n"
        "/cancel - отменить операцию\n"
        "/help - помощь\n\n"
        "Просто отправьте мне файл!"
    )
    await update.message.reply_text(welcome_text)
    return WAITING_FOR_FILE

async def help_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Команда /help"""
    help_text = (
        "Помощь по использованию бота\n\n"
        "Основные команды:\n"
        "/start - начать работу\n"
        "/rename - переименовать файл\n"
        "/cancel - отменить\n"
        "/help - эта справка\n\n"
        "Как переименовать файл:\n"
        "1. Отправьте файл\n"
        "2. Введите новое имя\n"
        "3. Получите файл с новым именем\n\n"
        "Примеры имен:\n"
        "• документ_важный\n"
        "• фото_отпуск\n"
        "• presentation_work\n\n"
        "Отправьте файл, чтобы начать!"
    )
    await update.message.reply_text(help_text)

async def rename_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Команда /rename"""
    await update.message.reply_text("📤 Пожалуйста, отправьте мне файл для переименования.")
    return WAITING_FOR_FILE

async def handle_document(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Обработка документов"""
    try:
        document = update.message.document
        file_id = document.file_id
        original_name = document.file_name or "file"
        
        # Сохраняем в контексте
        context.user_data['file_id'] = file_id
        context.user_data['original_name'] = original_name
        
        await update.message.reply_text(
            f"📄 Файл: {original_name}\n\n"
            f"✏️ Введите новое имя для файла (расширение сохранится автоматически):"
        )
        
        return WAITING_FOR_NEW_NAME
        
    except Exception as e:
        logger.error(f"Ошибка обработки документа: {e}")
        await update.message.reply_text("❌ Произошла ошибка при обработке файла.")
        return WAITING_FOR_FILE

async def handle_photo(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Обработка фотографий"""
    try:
        photo = update.message.photo[-1]
        file_id = photo.file_id
        
        # Сохраняем в контексте
        context.user_data['file_id'] = file_id
        context.user_data['original_name'] = "photo.jpg"
        context.user_data['is_photo'] = True
        
        await update.message.reply_text(
            "📸 Получено фото\n\n"
            "✏️ Введите новое имя для фото (можно с расширением .jpg или без):"
        )
        
        return WAITING_FOR_NEW_NAME
        
    except Exception as e:
        logger.error(f"Ошибка обработки фото: {e}")
        await update.message.reply_text("❌ Произошла ошибка при обработке фото.")
        return WAITING_FOR_FILE

async def handle_new_filename(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Получение нового имени файла"""
    try:
        new_name = update.message.text.strip()
        
        if 'file_id' not in context.user_data:
            await update.message.reply_text("❌ Сначала отправьте файл!")
            return WAITING_FOR_FILE
        
        if not new_name:
            await update.message.reply_text("❌ Имя файла не может быть пустым. Введите имя:")
            return WAITING_FOR_NEW_NAME
        
        file_id = context.user_data['file_id']
        original_name = context.user_data.get('original_name', 'file')
        is_photo = context.user_data.get('is_photo', False)
        
        # Очищаем имя от недопустимых символов
        invalid_chars = '<>:"/\\|?*'
        for char in invalid_chars:
            new_name = new_name.replace(char, '_')
        
        # Убеждаемся, что у фото есть расширение
        if is_photo and '.' not in new_name:
            new_name = new_name + '.jpg'
        
        # Для документов сохраняем оригинальное расширение
        elif not is_photo and '.' in original_name:
            original_ext = '.' + original_name.split('.')[-1]
            if '.' not in new_name:
                new_name = new_name + original_ext
        
        await update.message.reply_text(f"🔄 Переименовываю в: {new_name}")
        
        # Скачиваем файл
        file = await context.bot.get_file(file_id)
        file_bytes = await file.download_as_bytearray()
        
        # Отправляем переименованный файл
        if is_photo:
            await update.message.reply_photo(
                photo=bytes(file_bytes),
                caption=f"✅ Переименовано: {original_name} → {new_name}"
            )
        else:
            await update.message.reply_document(
                document=bytes(file_bytes),
                filename=new_name,
                caption=f"✅ Переименовано: {original_name} → {new_name}"
            )
        
        # Очищаем контекст
        context.user_data.clear()
        
        await update.message.reply_text(
            "✅ Файл успешно переименован!\n\n"
            "📤 Хотите переименовать еще один файл? Просто отправьте его мне!"
        )
        
        return WAITING_FOR_FILE
        
    except Exception as e:
        logger.error(f"Ошибка переименования: {e}")
        await update.message.reply_text(f"❌ Ошибка: {e}")
        return WAITING_FOR_FILE

async def cancel_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Команда /cancel"""
    context.user_data.clear()
    await update.message.reply_text(
        "❌ Операция отменена.\n\n"
        "📤 Для начала новой операции отправьте файл или используйте /rename"
    )
    return ConversationHandler.END

async def handle_text(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Обработка текстовых сообщений вне диалога"""
    await update.message.reply_text(
        "📁 File Renamer Bot\n\n"
        "Для переименования файла:\n"
        "1. Отправьте мне файл\n"
        "2. Или используйте команду /rename\n\n"
        "Помощь: /help"
    )

def main():
    """Запуск бота"""
    print("=" * 50)
    print("🤖 TELEGRAM FILE RENAMER BOT")
    print("=" * 50)
    
    if TOKEN == "ВАШ_ТОКЕН_БОТА_ЗДЕСЬ":
        print("\n❌ ОШИБКА: Замените TOKEN на настоящий токен!")
        print("\nКак получить токен:")
        print("1. В Telegram найдите @BotFather")
        print("2. Отправьте /newbot")
        print("3. Создайте бота и скопируйте токен")
        return
    
    try:
        # Создаем Application
        application = Application.builder().token(TOKEN).build()
        
        # Создаем ConversationHandler
        conv_handler = ConversationHandler(
            entry_points=[
                CommandHandler('start', start_command),
                CommandHandler('rename', rename_command),
                MessageHandler(filters.Document.ALL, handle_document),
                MessageHandler(filters.PHOTO, handle_photo)
            ],
            states={
                WAITING_FOR_FILE: [
                    MessageHandler(filters.Document.ALL, handle_document),
                    MessageHandler(filters.PHOTO, handle_photo),
                    CommandHandler('cancel', cancel_command)
                ],
                WAITING_FOR_NEW_NAME: [
                    MessageHandler(filters.TEXT & ~filters.COMMAND, handle_new_filename),
                    CommandHandler('cancel', cancel_command)
                ]
            },
            fallbacks=[
                CommandHandler('cancel', cancel_command),
                CommandHandler('help', help_command)
            ]
        )
        
        # Добавляем ConversationHandler
        application.add_handler(conv_handler)
        
        # Добавляем другие обработчики
        application.add_handler(CommandHandler('help', help_command))
        
        # Обработчик для текстовых сообщений вне диалога
        application.add_handler(MessageHandler(
            filters.TEXT & ~filters.COMMAND, 
            handle_text
        ))
        
        print("\n✅ Бот запущен!")
        print("📁 Отправьте файл или фото для переименования")
        print("=" * 50)
        
        # Запускаем бота
        application.run_polling()
        
    except Exception as e:
        print(f"\n❌ Ошибка запуска: {e}")

if __name__ == '__main__':
    main()
