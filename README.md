# VRack2-Service

Репозиторий для запуска сервисов на основе **VRack2-Core**, включая официальный **VRack2**.  

 - [Запуск/Установка VRack2](https://github.com/VRack2/vrack2)

### Запуск своего сервиса  
1. Склонируйте репозиторий:  
   ```bash
   git clone https://github.com/VRack2/vrack2-service.git /opt/vrack2-service
   cd /opt/vrack2-service
   ```

2. Установите зависимости:
   ```bash
   npm install
   ```

3. Создайте структуру директорий:  
   ```bash
   mkdir -p devices storage structure
   ```

4. Поместите свой сервис в `./devices/`:  
   ```bash
   cd devices
   git clone <ваш-репозиторий-с-сервисом>  # Или вручную скопируйте файлы
   ```

5. Запустите сервис:  
   ```bash
   cd ..
   npm run start "./devices/ваш_сервис/service.json"
   ```

### Где искать документацию?

- для ИИ [AI-Docs](./ai-doc-en/00-ai-start.md)
- **VRack2**: Расширеная документация  → [VRack2](https://github.com/VRack2/vrack2).
- **VRack2-Core**: Фреймворк для создания сервисов → [документация ядра](http://github.com/VRack2/vrack2-core).  
