# Установка NGINX, СУБД Postgres, интерпретатора PHP и Drupal.

Этот документ описывает все шаги, которые я выполнил для развертывания WordPress на виртуальной машине Debian ARM64 с использованием UTM и Ansible.


## 1. Подготовка виртуальной машины

1. **Скачал образ Debian ARM64** с официального сайта.  
2. **Запустил виртуальную машину в UTM**:  
   - Выбрал архитектуру ARM64  
   - Настроил сеть (рекомендуется Shared Network для автоматического получения IP)  
   - Установил логин: debian, пароль: debian  
3. **Определил IP-адрес ВМ**:  
```bash
ip a
```
(192.168.64.10)


## 2. Настройка Ansible

1. **Создал рабочую папку**:
```bash
mkdir ~/drupal-debian && cd ~/drupal-debian
```
2. **Создал inventory.ini (указал IP виртуальной машины)**:
```ini
[drupal_servers]
192.168.64.10 ansible_user=debian ansible_ssh_private_key_file=~/.ssh/id_rsa

[drupal_servers:vars]
ansible_python_interpreter=/usr/bin/python3

ansible_become=true
ansible_become_method=sudo
```

## 3. Подготовка Playbook и конфигов

1. **Создал playbook.yml (основной сценарий развертывания)**.
2. **Проверил доступность сервера**:
```bash
ansible webservers -i inventory.ini -m ping
```

## 4. Запуск развертывания

1. **Выполнил playbook (с записью логов)**:
```bash
ansible-playbook -i inventory.ini playbook.yml -vvv > ansible.log 2>&1
```
2. **Проверил результат**:
* Открыл в браузере: http://192.168.64.10
![s](s1.png)
3. **Перезапустил Apache**:
bash
sudo systemctl restart apache2
### Случай 2: Отсутствует index.php

1. **Проверил содержимое папки**:
```bash
ls -la /var/www/wordpress
```
2. **Если папка пуста — переустановил WordPress**:
```bash
sudo rm -rf /var/www/wordpress/*
cd /tmp
wget https://wordpress.org/latest.tar.gz
tar -xzvf latest.tar.gz
sudo cp -r wordpress/* /var/www/wordpress/
```
## 6. Проверка работоспособности

1. **Открыл WordPress в браузере**:
```text
http://192.168.64.10
```
2. **Вход в админку**:
```text
http://192.168.64.10/wp-admin
```
* Логин: admin
* Пароль: admin_secure_password (из install_wordpress.yml)
7. Полезные команды для диагностики


|Команда| Описание |
|:---------------------------|--------------:|
|sudo tail -f /var/log/apache2/error.log | Просмотр логов Apache |
|curl -I http://localhost|	Проверка HTTP-ответа |
|sudo apache2ctl configtest |	Проверка конфигурации|

## Итог

* #### WordPress успешно развернут на Debian ARM64 в UTM.
* #### Все настройки сохранены в Ansible-playbook для повторного использования.
* ##### Логи развертывания сохранены в install.log.