# Задание 13. Расширенная настройка дисков и сетей

## Текст задания
1. Подготовка окружения:
    - Убедитесть, что установлен VirtualBox и Vagrant.
    - Создайте директорию для проекта.
2. Создать базовую виртуальную машину:
    - Использовать можно любой образ.
    - Настроите память ВМ: 1024 МБ.
3. Добавление дисков:
    - Добавьте пару виртуальных диска размером 1 ГБ каждый.
4. Настройка сети:
    - Настройте проброс 80 порта с гостевой системы на порт 8080 хостовой системы.
5. Провижининг:
    Напишите провижининг, который:
    - Форматирует добавленные диски в файловую систему ext4.
    - Создает точки монтирования /mnt/disk1 и /mnt/disk2.
    - Монтирует диски в указанные директории.
    - Добавляет записи в /etc/fstab для автоматического монтирования при загрузке.

## Используемое окружение
Arch Linux -> Vagrant -> Ubuntu 22

## Заметки
Вместо порта 8080 использовался порт 8081, так как на хосте порт 8080 был занят другим процессом

## Vagranfile
```
Vagrant.configure("2") do |config|
  # Ubuntu Jammy
  config.vm.define "ubuntu-jammy" do |srv|
    srv.vm.box     = "ubuntu-jammy-yandex"
    srv.vm.box_url = "https://mirror.yandex.ru/ubuntu-cloud-images/jammy/current/jammy-server-cloudimg-amd64-vagrant.box"
    srv.vm.provider "virtualbox" do |vb|
      vb.memory = 1024
      vb.cpus = 2
      vb.name = "ubuntu-jammy-vm"
      vb.customize ['modifyvm', :id, '--audio', 'none']
    end

    # Синхронизация папок
    srv.vm.synced_folder "./", "/vagrant"

    # Подключение дисков
    srv.vm.disk :disk, size: "1GB", name: "disk1"
    srv.vm.disk :disk, size: "1GB", name: "disk2"

    # Проброс порта для HTTP (будет доступен по localhost:8081)
    srv.vm.network(:forwarded_port,
                    guest: 80,
                    host: 8081,
                    host_ip: "127.0.0.1")

    srv.vm.network(:private_network,
                   ip: "192.168.56.11",
                   auto_config: true)
  end
  config.vm.provision "ansible" do |ansible|
    ansible.playbook = "disks-provisioning.yml"
    ansible.verbose = "v"
  end
end
```

## disks-provisioning.yml
```
---
- name: Disks | Provision disks - format, create filesystem, mount
  hosts: all
  become: true
  vars:
    disks:
      - dev: /dev/sdc
        mount_point: /mnt/disk1
      - dev: /dev/sdd
        mount_point: /mnt/disk2

  tasks:
    - name: Format disks and create ext4 filesystems
      community.general.filesystem:
        fstype: ext4
        dev: "{{ item.dev }}"
      loop: "{{ disks }}"

    - name: Mount disks and make persistent in /etc/fstab
      ansible.posix.mount:
        path: "{{ item.mount_point }}"
        src: "{{ item.dev }}"
        fstype: ext4
        state: mounted
      loop: "{{ disks }}"
```

## Демо
<img width="1200" height="82" alt="2026-12-12_07-42" src="https://github.com/user-attachments/assets/67ea0273-8d25-4a7a-a629-a2ee3bdb3903" />


<img width="825" height="318" alt="2026-12-12_07-26" src="https://github.com/user-attachments/assets/f79d7fd2-717c-4d9a-b105-4e4c10df966c" />


https://github.com/user-attachments/assets/8cc0fec2-830b-4010-8fa9-749eb9f4632c




