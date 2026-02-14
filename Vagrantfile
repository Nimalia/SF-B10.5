# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  config.vm.box = "generic/ubuntu1804"

  # Настройки для KVM (Libvirt)
  config.vm.provider :libvirt do |libvirt|
    libvirt.memory = 1024
    libvirt.cpus = 1
  end

  # Скрипт установки
  config.vm.provision "shell", inline: <<-SHELL
    set -e
    
    # ЛЕЧИМ ИНТЕРНЕТ (DNS) 
    echo "nameserver 8.8.8.8" > /etc/resolv.conf
    #

    echo ">>> Обновляем пакеты..."
    apt-get update
    apt-get install -y build-essential libreadline-dev zlib1g-dev wget

    # Установка Postgres 8.4
    if [ ! -f /usr/local/pgsql/bin/postgres ]; then
      echo ">>> Скачиваем Postgres..."
      wget -q https://ftp.postgresql.org/pub/source/v8.4.22/postgresql-8.4.22.tar.gz
      tar -xzf postgresql-8.4.22.tar.gz
      cd postgresql-8.4.22

      echo ">>> Компилируем..."
      ./configure
      make
      make install
      
      if ! id "postgres" >/dev/null 2>&1; then
        adduser --disabled-password --gecos "" postgres
      fi
      
      mkdir -p /usr/local/pgsql/data
      chown postgres /usr/local/pgsql/data
      su - postgres -c "/usr/local/pgsql/bin/initdb -D /usr/local/pgsql/data"
      
      echo ">>> Запускаем..."
      touch /var/log/pgsql.log
      chown postgres /var/log/pgsql.log
      su - postgres -c "/usr/local/pgsql/bin/pg_ctl -D /usr/local/pgsql/data -l /var/log/pgsql.log start"
    else
      echo ">>> Уже запущено."
      su - postgres -c "/usr/local/pgsql/bin/pg_ctl -D /usr/local/pgsql/data -l /var/log/pgsql.log start" || true
    fi
  SHELL
end
