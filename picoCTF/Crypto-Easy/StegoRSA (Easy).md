---
tags:
  - ctf
  - picoCTF
  - steganography
  - RSA
  - Cryptography
  - OpenSSL
  - CyberChef
  - diffie-hellman
---

# PicoCTF: StegoRSA (Easy)

## 📋 Описание задания

Задание объединяет **стеганографию** и **RSA**. Приватный ключ спрятан в метаданных JPEG-изображения и нужен для расшифровки флага.

**Файлы:**
- `image.jpg` - изображение со скрытым RSA-ключом
- `flag.enc` - зашифрованный флаг

**Подсказка:** Проверьте метаданные!

---

## 🔍 Решение

### Шаг 1. Извлечение ключа из метаданных

Переходим в папку с файлами и смотрим метаданные:

```bash
cd /mnt/c/Users/Alena/Downloads
exiftool image.jpg
```

В поле `Comment` находим hex-строку:

![Pasted image 20260623143821.png](Pasted image 20260623143821.png)

### Шаг 2. Декодирование ключа

Копируем hex в **CyberChef** → получаем приватный RSA-ключ:

```
-----BEGIN PRIVATE KEY-----
MIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSkAgEAAoIBAQCyi2qh7k1+l1Q7
... (ключ сокращён)
-----END PRIVATE KEY-----
```

### Шаг 3. Сохранение ключа

```bash
cat << 'EOF' > private.key
-----BEGIN PRIVATE KEY-----
MIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSkAgEAAoIBAQCyi2qh7k1+l1Q7
... (полный ключ)
-----END PRIVATE KEY-----
EOF
```

### Шаг 4. Проверка ключа

```bash
openssl rsa -in private.key -check -noout
```

Ключ корректен ✅

### Шаг 5. Расшифровка флага

```bash
openssl pkeyutl -decrypt -inkey private.key -in flag.enc -out flag.txt
cat flag.txt
```

![Pasted image 20260623145613.png](Pasted image 20260623145613.png)

---

## 🏆 Флаг

```
picoCTF{rs4_k3y_1n_1mg_a9a7c4c9}
```

---

## 🧠 Что усвоено

**Стеганография:**
- Данные можно прятать в метаданных (Comment, EXIF)
- exiftool — главный инструмент для извлечения скрытой информации
- hex-кодирование маскирует данные

**Криптография:**
- RSA — асимметричное шифрование
- Приватный ключ расшифровывает то, что зашифровано публичным
- openssl — универсальный инструмент для криптоопераций

**Навыки:**
- Работа с метаданными
- Декодирование hex
- Создание файлов через heredoc
- Расшифровка RSA через OpenSSL

---

## 📝 Схема решения

| Инструмент | Действие |
|------------|----------|
| **exiftool** | Извлечение hex из метаданных |
| **CyberChef** | Декодирование hex → ключ |
| **openssl** | Проверка ключа и расшифровка |

---

## 🔒 Вывод

Задание показывает, почему нельзя хранить приватные ключи в метаданных — даже "невидимые" данные легко извлекаются специальными инструментами.

---
