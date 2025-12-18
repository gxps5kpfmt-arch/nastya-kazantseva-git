# nastya-kazantseva-git

#

# Snakemake workflow

#




## Что выполняет этот проект?

#
#### При выполнении выполняет простой скрипт и создает файл
    ./output/result.txt
#### с его результатами - несколькими строчками "hello world!"

#

---

## Требования

#

####  - Git
####  - Python 3+, pip
####  - PyCharm / VS Code / Debian (Linux) / Debian, Docker
####  - Snakemake

#

###### В настройках PyCharm и VS Code в разделе Git необходимо установить
###### токен вашего аккаунта во избежание ошибок при пуше

#

------

## Установка и запуск (терминал PyCharm)

#

### Компоненты и клонирование репозитория:


    pip install snakemake
    
    git clone https://github.com/gxps5kpfmt-arch/nastya-kazantseva-git.git
    git pull

#

### Запуск:

    cd prog_task1

    snakemake --core 1
    
    cat ./prog_task1/output/result.txt

    # будет выведен результат из файла (строчки hello world)

#

----

## При необходимости изменений:

#

### Добавить нужный файл в индекс гита:

    git add ./scripts/task.py

    или

    git add Snakefile

#

### Совершить коммит и пуш:

    git commit    # написать сообщение коммита, нажать Esc и написать wq! 

    git push
