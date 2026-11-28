# ⚡ AXION VPN ULTRA

<div align="center">

![AXION VPN Banner](axion_preview.png)

### **Next-Gen Cyberpunk VPN Client for Windows**
*Быстрый, стильный и полностью кастомизируемый VPN-клиент на базе мощного ядра Xray Core.*

[![License: MIT](https://img.shields.io/badge/License-MIT-06B6D4.svg)](LICENSE)
[![Platform: Windows](https://img.shields.io/badge/Platform-Windows-06B6D4.svg)](https://microsoft.com/windows)
[![Xray-Core: Supported](https://img.shields.io/badge/Engine-Xray--Core-22D3EE.svg)](https://github.com/XTLS/Xray-core)
[![DonationAlerts](https://img.shields.io/badge/Support-DonationAlerts-FF5900.svg?logo=donationalerts)](https://www.donationalerts.com/r/dexiex)

[🚀 Скачать последний релиз (.zip)](https://github.com/wkbro/AXION-VPN/releases/latest) • [📖 Возможности](#-основные-возможности) • [☕ Поддержать автора](#-поддержать-проект)

---

</div>

## 🌟 Основные возможности

- ⚡ **Мульти-протокольный движок**: Поддержка протоколов `VLESS`, `VMess`, `Trojan`, `Shadowsocks` (включая XTLS Reality, gRPC, WebSocket).
- 🛡️ **Обход блокировок**: Встроенная умная маршрутизация YouTube (без рекламы и замедлений), ChatGPT, Gemini, зарубежных стримингов и сайтов.
- 🎨 **Apex Cyberpunk интерфейс**:
  - Анимированный 3D-щит с динамическим статусом соединения.
  - 8 неоновых игровых палитр (Cyan, Crimson, Emerald, Nordic, Solar, Violet, Rose, Dark).
  - Сворачивание в системный трей и удобный плавающий Gaming HUD.
- 🌍 **Авто-определение стран и флаги**: Умное распознавание более 45 стран с круговыми HD-флагами и замер пинга в реальном времени.
- 📂 **Умная категоризация**: Разделение серверов по категориям (*Избранное*, *Быстрые*, *Обход блокировок*, *YouTube*, *AI*).
- 🔒 **Безопасность**: Личные ссылки подписок шифруются алгоритмами `SHA-384 / Base85` в изолированном системном сейфе `%AppData%\AXION VPN`.

---

## 📥 Быстрый старт (для пользователей)

1. Перейдите во вкладку [**Releases**](https://github.com/wkbro/AXION-VPN/releases) и скачайте `AXION-VPN-Setup.zip`.
2. Распакуйте архив в любую удобную папку.
3. Запустите **`Setup-AXION-VPN.exe`** (или `AXION.exe`).
4. При первом запуске вставьте ссылку на вашу подписку (VLESS/Trojan/VMess).
5. Нажмите **«ПОДКЛЮЧИТЬ»** и наслаждайтесь свободным интернетом!

---

## 🛠️ Сборка из исходников (для разработчиков)

```bash
# Клонировать репозиторий
git clone https://github.com/wkbro/AXION-VPN.git
cd AXION-VPN

# Установить зависимости
pip install -r requirements.txt

# Запустить проект
python main.py
```

### Сборка исполняемого файла:
```bash
pyinstaller --clean --noconfirm AXION.spec
```

---

## ☕ Поддержать проект

Если вам понравился AXION VPN и вы хотите поддержать дальнейшую разработку, выпуск обновлений и новых фич:

<div align="center">

[![Поддержать на DonationAlerts](https://img.shields.io/badge/DonationAlerts-Подарить_на_кофе_и_сервера-FF5900?style=for-the-badge&logo=donationalerts&logoColor=white)](https://www.donationalerts.com/r/dexiex)

**Любая поддержка очень мотивирует делать проект еще круче!**

</div>

---

## 📜 Лицензия
Распространяется под свободной лицензией [MIT](LICENSE).
Xray Core принадлежит команде [XTLS](https://github.com/XTLS/Xray-core).
