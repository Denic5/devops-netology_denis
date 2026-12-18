# Домашнее задание «Инструменты Git»

## 1. Коммит на aefea
- Хеш: aefead2207ef7e2aa5dc81a34aedf0cad4c32545
- Комментарий: Update CHANGELOG.md
- Команда: `git show aefea --pretty=format:'%H %s' -q`

## 2. Тег для 85024d3
- Тег: v0.12.23
- Команда: `git show 85024d3 --oneline -q`

## 3. Родители b8d720
- Количество: 2
- Хеши: 56cd7859e, 9ea88f22f
- Команда: `git show --source b8d720 --pretty=short`

## 4. Коммиты между v0.12.23 и v0.12.24
(список хешей и комментариев)

## 5. Коммит, создавший func providerSource
- 5e06e39fc — Use registry alias to fetch providers
- Команда: `git log --oneline -S "func providerSource"`

## 6. Коммиты, менявшие globalPluginDirs
- 52dbf9483 — keep .terraform.d/plugins for discovery
- 41ab0aef7 — Add missing OS_ARCH dir to global plugin paths
- Команда: `git log --oneline -L :globalPluginDirs:plugins.go`
![img/16.png](img/16.png)

![img/17.png](img/17.png) 
## 7. Автор synchronizedWriters
- Martin Atkins
- Команда: `git log -S "func synchronizedWriters" --pretty=format:'%h %an %s'`

функция была создана в коммите 5ac311e2a9, автором которого является Martin Atkins. Коммит bdfea50cc8 от James Bardin лишь удалил её как неиспользуемую — это не авторство, а удаление.
![img/18.png](img/18.png) 
