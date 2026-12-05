# Домашнее задание 13.03 «Защита сети» — Колесникова Анастасия

Отчёт по сохранённым результатам лабораторной работы от 4 ноября 2026 года. Две Debian-ВМ находились во внутренней сети VirtualBox. Защищаемая ВМ с адресом `192.168.91.32` использовала Suricata 7.0.10 в режиме IDS и Fail2Ban 1.0.2. Источник тестового трафика — `192.168.91.31`.

## Задание 1. Сетевые службы и события в журналах

| Проверка | Результат |
|---|---|
| TCP ACK | Все 1000 проверенных портов получили статус `unfiltered`. Этот статус показывает, что ACK-пакеты дошли до цели, и сам по себе не определяет состояние порта. |
| TCP Connect и TCP SYN | Обнаружен открытый порт `22/tcp`. Остальные 999 проверенных портов оказались закрыты. |
| Определение версии службы | На `22/tcp` обнаружен OpenSSH 9.2p1 Debian 2+deb12u4. |

[Результат TCP ACK](network-proof/nmap-sA-result.txt) · [Результат TCP Connect](network-proof/nmap-sT-result.txt) · [Результат TCP SYN](network-proof/nmap-sS-result.txt) · [Определение версии](network-proof/nmap-sV-result.txt)

**Suricata.** В 10:45:42 UTC сработали сигнатуры `LAB TCP ACK burst` и `LAB TCP SYN burst`. Каждая фиксирует серию пакетов с заданным флагом от одного источника. По этим событиям можно определить характер трафика, а точный режим проверки устанавливается по результатам Nmap. [Журнал Suricata](network-proof/scan-suricata.jsonl) · [Правила IDS](network-proof/lab.rules)

**Fail2Ban.** За тот же этап в jail `sshd` зафиксировано 0 совпадений фильтра и 0 блокировок. Проверки портов и версии службы не привели к ошибкам аутентификации. [Статус jail](network-proof/scan-fail2ban-status.txt) · [Фрагмент журнала без событий](network-proof/scan-fail2ban.log)

## Задание 2. Реакция Suricata и Fail2Ban на ошибки входа по SSH

Jail `sshd` был включён. Порог составлял три совпадения фильтра за 60 секунд, время блокировки — 120 секунд. Для блокировки использовался nftables. [Конфигурация Fail2Ban](network-proof/sshd-lab.local)

**Suricata.** В 10:45:49 UTC зафиксированы подключения к `22/tcp` и срабатывание сигнатуры `LAB Repeated SSH client banners`. IDS видит соединения и баннеры SSH. Ошибки аутентификации подтверждаются журналом OpenSSH. [События Suricata](network-proof/ssh-suricata.jsonl) · [Журнал OpenSSH](network-proof/ssh-journal.log)

**Fail2Ban.** В журнале есть совпадения фильтра `Found` и событие `Ban 192.168.91.31` в 10:45:50 UTC. Итоговый статус показал пять совпадений фильтра и один заблокированный адрес. В выводе nftables этот адрес находится в наборе блокировки для входящих подключений к `22/tcp`. [Журнал Fail2Ban](network-proof/ssh-fail2ban.log) · [Статус jail](network-proof/ssh-fail2ban-status.txt) · [Правило nftables](network-proof/ssh-firewall.txt)
