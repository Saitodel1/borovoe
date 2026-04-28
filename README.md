# Любимый Отель - Боровое

Полнофункциональный сайт загородного отеля "Любимый" в Боровое, Казахстан с системой бронирования и админ панелью.

## Features

- 🏨 Современный дизайн с акцентом на конверсию
- 📱 Полностью адаптивный интерфейс
- 🗓️ Календарь доступности номеров
- 📝 Система онлайн-бронирования
- 👥 Админ панель для управления заявками
- 🎨 Плавные анимации и интерактивность
- 🌐 SEO-оптимизированная структура

## Технологический стек

### Frontend
- React 19
- Vite
- Tailwind CSS
- React Router
- Axios
- Date-fns

### Backend
- Node.js
- Express.js
- JWT Authentication
- bcryptjs
- CORS

## Установка и запуск

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend будет доступен по адресу: http://localhost:3000

### Backend

```bash
cd backend
npm install
npm run dev
```

Backend API будет доступен по адресу: http://localhost:5000

## Админ панель

- URL: http://localhost:3000/admin
- Email: admin@lyubimiy.kz
- Пароль: admin123

## API Эндпоинты

### Публичные
- `POST /api/bookings` - Создание заявки на бронирование
- `GET /api/availability` - Проверка доступности номеров

### Админ (требует авторизации)
- `POST /api/admin/login` - Вход в админ панель
- `GET /api/admin/bookings` - Получение всех заявок
- `PUT /api/admin/bookings/:id` - Обновление статуса заявки
- `DELETE /api/admin/bookings/:id` - Удаление заявки

## Статусы заявок

- **Новая** - Только что созданная заявка
- **Подтверждена** - Подтверждена администратором
- **Отказ** - Отклонена администратором
- **Удалена** - Удалена администратором
- **Заехал** - Гость прибыл
- **Не приехал** - Гость не прибыл

## Структура проекта

```
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Header.jsx
│   │   │   ├── Hero.jsx
│   │   │   ├── Rooms.jsx
│   │   │   ├── Cafe.jsx
│   │   │   ├── Promo.jsx
│   │   │   ├── AvailabilityCalendar.jsx
│   │   │   ├── About.jsx
│   │   │   ├── Gallery.jsx
│   │   │   ├── Location.jsx
│   │   │   ├── Footer.jsx
│   │   │   ├── BookingForm.jsx
│   │   │   ├── AdminLogin.jsx
│   │   │   └── AdminDashboard.jsx
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── index.html
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── package.json
├── backend/
│   ├── index.js
│   ├── .env
│   └── package.json
└── README.md
```

## Дизайн и UX

### Цветовая схема
- Фон: #F7F4EF
- Основной текст: #1C2B1A
- Акцент (кнопки): #C0392B
- Вторичный: #4A7C59

### Типографика
- Заголовки: Playfair Display
- Текст: Inter

### Анимации
- Плавное появление элементов при скролле
- Hover-эффекты на карточках
- Микро-взаимодействия для улучшения UX

## Развертывание

### Production развертывание

#### Frontend (Vercel/Netlify)
```bash
cd frontend
npm run build
# Загрузить папку dist на хостинг
```

#### Backend (Heroku/Railway/DigitalOcean)
```bash
cd backend
npm install
npm start
# Настроить переменные окружения
```

### Переменные окружения
```bash
PORT=5000
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
NODE_ENV=production
```

### База данных
Для production рекомендуется:
- PostgreSQL (с Sequelize)
- MongoDB (с Mongoose)
- Firebase Firestore

### Email уведомления
- Nodemailer + SMTP
- SendGrid
- Mailgun

### Мониторинг
- Sentry для ошибок
- LogRocket для пользовательских сессий
- Google Analytics для аналитики

## Contributing

1. Fork проект
2. Создать feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit изменения (`git commit -m 'Add some AmazingFeature'`)
4. Push в branch (`git push origin feature/AmazingFeature`)
5. Открыть Pull Request

## Лицензия

MIT License

## Контакты

- Проект: Отель "Любимый" Боровое
- Технологии: React + Node.js
- Год: 2024

---

**⭐ Если проект вам помог, поставьте звезду!**
