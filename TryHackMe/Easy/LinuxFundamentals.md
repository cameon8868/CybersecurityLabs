# Linux Fundamentals Part 1
## Task 1

Справедливо сказать, что Linux гораздо более пугает, чем операционная система (OS), такая как Windows. Оба варианта имеют свои преимущества и недостатки. Например, Linux значительно более легкий, и вы будете удивлены, узнав, что есть хороший шанс, что вы использовали Linux в той или иной форме каждый день! Linux поддерживает такие вещи, как:

- Сайты, которые вы посещаете
- Автомобильные развлекательные/управляющие панели
- Системы точек продаж (PoS), такие как кассы и регистры в магазинах
- Критически важные инфраструктуры, такие как диспетчеры светофора или промышленные датчики
- Телефоны и подобные маленькие вычислительные устройства
- И etc.

### Ответ

`-`

## Task 2 and Task 3 and Task 4

Команда - это инструкция, которую мы можем дать компьютеру для выполнения заданной задачи. 

| Команда | Что делает |
|-----------|-----------|
| `whoami` | Говорит вам, кто в системе |
| `echo` | Вывод некоторых конкретных текстов |
| `cd` | изменить каталог — переместить в папку |
| `cat` | Показать содержимое файла |
| `pwd` | Показывает путь текущей папки |
| `find` | Поиск файлов по их имени. Например, например, `find -name passwords.txt` |
| `grep` | Поиск внутри для текста. Например, например, `grep "password123" passwords.txt` |

### Ответ Task 2

1. What command would we use to find out who we are on the system? `whoami`
2. What command would we use to output some text? `echo`

### Ответ Task 3

1. Run ls in the current folder. How many folders are there? `4`

<img width="597" height="73" alt="изображение" src="https://github.com/user-attachments/assets/8438dfe6-801f-4e2d-886c-4356df9bc44b" />

2. One of those folders contains a file. Which folder is it? `folder1`

<img width="472" height="128" alt="изображение" src="https://github.com/user-attachments/assets/46b86954-99bb-4e72-afb6-21b489dc6e41" />

3. Use cat to read the file within this folder. What does it say? `password123`

<img width="613" height="67" alt="изображение" src="https://github.com/user-attachments/assets/288f5047-055b-4418-8afe-82ae2622dcbe" />

### Ответ Task 4

1. After using grep THM access.log a flag was found. What is the flag? `THM{ACCESS}`

<img width="975" height="102" alt="изображение" src="https://github.com/user-attachments/assets/3f0d2587-b7fe-4edf-b156-c8e317d5922a" />

## Task 5

В Linux есть "Операторы", которые говорят Linux, как он должен обрабатывать обе команды.

| Оператор | Что делает |
|-----------|-----------|
| & | Запускает команду, но не ждет, пока она закончится, прежде чем вы сможете сделать что-то еще. Команда работает в фоновом режиме и полезна для команд, которые могут занять некоторое время, или тех, которые вы хотите продолжать работать. |
| && | Запускает обе команды, но ждет, когда первая команда закончится первой, до следующей. Как набор домино. |
| > | Используется для перенаправления вывода. Мы можем взять вывод команды и отправить ее в файл. Этот оператор перезапишет все, что существует в файле.|
| >> | Этот перенаправление делает то же самое, но вместо перезаписи он просто добавит вывод в нижнюю часть файла. |

1. Все в одной линии, используйте echoВыводить текст "TryHackMe"«TryHackMe». Использовать >redirector для хранения его как файл называется thm. Например, например, echo "test" > thm.

  <img width="711" height="606" alt="изображение" src="https://github.com/user-attachments/assets/7fca15be-2beb-490f-a975-17b076d62ca6" />

  
2. Теперь попробуйте еще раз, но используя >> перенаправление с текстом «Тм». Затем вы можете проверить это, используя cat thm. Обратите внимание, что он не заменил предыдущий текст полностью.

<img width="688" height="190" alt="изображение" src="https://github.com/user-attachments/assets/f6f3e733-5e62-4678-aef2-ec9ec2b420d0" />

### Ответ

1. What operator waits for the first command to finish before running the next command? `&&`
2. What redirector allows us to save the output of a command without overwriting the contents of a file? `>>`
