# Создание репозитория

Переходим на страницу [репозитория с шаблоном личной страницы](https://github.com/Viska97/design2-student-page). Далее создаем копию (форк) репозитория в свой аккаунт Github. Для этого нажимаем на кнопку "**Fork**" вверху страницы:

![image](https://user-images.githubusercontent.com/27818051/74609356-7a2c6f80-50fa-11ea-8c91-05d4311c0f19.png)

После создания форка Github редиректнет вас на страницу с созданным репозиторием:

![image](https://user-images.githubusercontent.com/27818051/74609447-0c347800-50fb-11ea-9300-148a89ffe025.png)

# Хостинг личной страницы на Github Pages

Переходим в настройки ранее созданного репозитория, нажав на кнопку "**Settings**":

![image](https://user-images.githubusercontent.com/27818051/74609478-4c93f600-50fb-11ea-9bcf-fa8f60f2e3db.png) 

На странице настроек убеждаемся, что выбрана вкладка "**Options**":

![image](https://user-images.githubusercontent.com/27818051/74609508-aa284280-50fb-11ea-9a14-c694dc2d56c5.png)

Здесь мы можем предварительно поменять название репозитория. Например, если назвать репозиторий в формате `username.github.io` , где `username` - имя вашего аккаунта на Github, личная страница после публикации будет размещена по короткому адресу `https://username.github.io`. Во всех остальных случаях страница будет размещена по адресу `https://username.github.io/repository`, где `repository` - имя, которое вы дадите репозиторию. Например, сменим название репозитория на pupkin-page. Страница будет размещена по адресу `https://design2020.github.io/pupkin-page`.

![image](https://user-images.githubusercontent.com/27818051/74609636-e8723180-50fc-11ea-979a-58aba7a339fc.png)

После этого вернемся снова в настройки, на вкладку **Options** и пролистаем страницу до раздела "**Github Pages**". Чтобы страница была размещена, необходимо выбрать источник. Т.к. данный проект на AngularJS представляет собой простое веб приложение, состоящее из файлов html, css и js и имеющее в корне файл index.html, для его размещения достаточно просто выбрать текущую единственную ветку репозитория - `master`, которая и содержит все необходимые файлы: 

![image](https://user-images.githubusercontent.com/27818051/74609725-d80e8680-50fd-11ea-8337-5134d007ebd3.png)

Вверху появится сообщение о том, что источник страницы сохранен:

![image](https://user-images.githubusercontent.com/27818051/74609769-39365a00-50fe-11ea-8534-482fb9e7d922.png)

Вернемся на главную страницу репозитория и увидим, что напротив последнего коммита появилась зеленая галочка, которая информирует о том, что сервис GitHub Pages успешно собрал и разместил файлы из нашего репозитория:

![image](https://user-images.githubusercontent.com/27818051/74609805-ad70fd80-50fe-11ea-8b6e-e2b7ba0fe17c.png)

![image](https://user-images.githubusercontent.com/27818051/74609829-e7da9a80-50fe-11ea-82ca-0c163921b617.png)

Страница теперь доступна по адресу `https://design2020.github.io/pupkin-page`

![image](https://user-images.githubusercontent.com/27818051/74609857-47d14100-50ff-11ea-9003-d1c2234cda45.png)

# Простейшее изменение содержимого страницы

Редактировать файлы в репозитории можно прямо в браузере. Давайте отредактируем html файлы, чтобы изменить в них статический текст. 
Для начала отредактируем файл `index.html` и изменим заголовок, который отображается в тулбаре страницы. Кликаем на файл `index.html` и нажимаем на кнопку редактирования:

![image](https://user-images.githubusercontent.com/27818051/74610058-e316e600-5100-11ea-922e-149d238cecca.png)
![image](https://user-images.githubusercontent.com/27818051/74610087-1194c100-5101-11ea-8343-09604f510fe9.png)

На вкладке "**Edit**" в редакторе меняем текст внутри тега `<title>` (для смены заголовка страницы в браузере) и содержимое внутри тегов `<h1 flex md-truncate><b></b></h1>` (для смены заголовка, отображаемого в тулбаре) на свои. Затем можно просмотреть изменения на вкладке "**Preview changes**":

![image](https://user-images.githubusercontent.com/27818051/74610133-77814880-5101-11ea-8752-ca89f9acdff1.png)

Чтобы сохранить изменения, нажимаем на кнопку "**Commit changes**":

![image](https://user-images.githubusercontent.com/27818051/74610689-81597a80-5106-11ea-8c64-ddb78fbbfb77.png)

После каждого сохранения изменений, Github заново публикует нашу страницу:

![image](https://user-images.githubusercontent.com/27818051/74610722-e57c3e80-5106-11ea-8bb4-a498b5bdf21b.png)

Через некоторое время изменения отразились на самой странице:

![image](https://user-images.githubusercontent.com/27818051/74610752-1eb4ae80-5107-11ea-92cc-e9a7ab95fe84.png)

Аналогично отредактируем текст и ссылку в разделе "О сайте". Для этого отредактируем файл `app/about/about.template.html`:

![image](https://user-images.githubusercontent.com/27818051/74610822-b61a0180-5107-11ea-8a0f-f44ae9c763d2.png)
![image](https://user-images.githubusercontent.com/27818051/74610828-c29e5a00-5107-11ea-8061-c3f92a057b5b.png)
![image](https://user-images.githubusercontent.com/27818051/74610893-46f0dd00-5108-11ea-9121-404a9a20d86d.png)


