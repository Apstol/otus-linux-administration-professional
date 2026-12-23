# Задание 15. Настройка мониторинга

## Текст задания
Настроить дашборд с 4-мя графиками
- память;
- процессор;
- диск;
- сеть.

Настроить на одной из систем:
- zabbix (использовать screen (комплексный экран));
- prometheus - grafana.

Скриншот дашборда (в названии дашборда - ваше имя).


## Используемое окружение
Arch Linux (6.18.68-1-lts) -> Vagrant -> prometheus-machine (Prometheus, Grafana), service-machine (node_exporter)

# Что сделано
- С помощью Vagrant созданы две виртуальные машины. На prometheus-machine установлены Prometheus и Grafana. На service-machine установлен node_exporter, собирающий метрики для Prometheus
- На хостовой машине проброшены порты в prometheus-machine для доступа в веб-интерфейс Prometheus и Grafana
- В Grafana создан дашборд с 4-мя графиками: память, процессор, диск, сеть

## Демо
<img width="3816" height="2100" alt="2026-12-23_14-01_1" src="https://github.com/user-attachments/assets/3c3b8e7e-3de8-4a05-9f71-f9c7e01f2c51" />

https://github.com/user-attachments/assets/d1f6101d-167e-4e91-9c16-781dbab768d4




