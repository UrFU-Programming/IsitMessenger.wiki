## UDP
- порт 29031.
- все пакеты — с префиксом ```s_header = "IsitMessenger"```.
- поиск сервера: ```s_header + ":?"```
- уведомление о сервере: ```s_header + ":" + QString::number(m_port)```

## TCP
- m:<сообщение>
- setNickname:<новый ник>
- nickNameStatus: "0" если ник не принят, "1" если ник установлен
