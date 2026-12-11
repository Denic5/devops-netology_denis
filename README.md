# devops-netology_denis
Начало работы с GIT

Строка в .gitignore	Что игнорируется
.terraform/	Вся папка .terraform — локальные служебные файлы Terraform, которые создаются при работе.
*.tfstate	Любой файл состояния Terraform, например terraform.tfstate.
*.tfstate.*	Любые файлы, в имени которых есть .tfstate., например резервные копии состояния terraform.tfstate.backup.
crash.log	Файл crash.log — журнал падения Terraform.
crash.*.log	Любой файл вида crash.что-угодно.log, например crash.2024-01-01.log.
*.tfvars	Любые файлы с расширением .tfvars — обычно там переменные, пароли, ключи и другие секреты.
*.tfvars.json	То же самое, но файлы переменных в формате JSON.
override.tf	Файл override.tf — локальные переопределения настроек.
override.tf.json	То же, но в JSON.
*_override.tf	Любой файл, имя которого заканчивается на _override.tf, например my_override.tf.
*_override.tf.json	Любой файл, имя которого заканчивается на _override.tf.json.
.terraform.tfstate.lock.info	Служебный файл блокировки состояния, который создаётся во время terraform apply.
.terraformrc	Личный конфигурационный файл Terraform CLI.
terraform.rc	То же самое, альтернативное имя конфигурационного файла Terraform CLI.

Клонировал репозиторий
![img/1.png](img/1.png) 


Добавил конфиги репозитория
![img/1.png](img/2.png) 

Внесены изменения в файл README

![img/1.png](img/3.png) 

Создал папку Терраформ, добавил гитигнор и закомитил

![img/1.png](img/4.png) 

Удаление и перемещение файлов, новый комит

![img/1.png](img/5.png) 

Гит лог


![img/1.png](img/6.png) 
