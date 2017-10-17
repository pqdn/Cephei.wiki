* Пушим ветку
* На гитхабе переключаемся в запушенную ветку, нажимаем кнопку "New pull request" 
* Создаем pull request на master, желательно добавляем description. Assigned - выбираем меня

При этом не должно конфликтов с мастером

![example](https://preview.ibb.co/cymwY6/conflict_master.png)
* После создания PR запустятся автоматически тесты на Travis.org 
На момент написание статьи настройки сервера интеграции 

`mvn test -B && mvn checkstyle:check -B  && mvn pmd:cpd-check -B && mvn pmd:check -B`

Чтобы посмотреть текущие настройки, смотрим файл
`Cephei/.travis.yml`

Чтобы активировалась кнопка merge в PR необходимо чтобы на сервере CI всё выполнилось успешно. 
Время выполнения на сервере ~3-5 мин.


