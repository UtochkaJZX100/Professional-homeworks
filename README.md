1) SELinux установлен и запущен:
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/d808a243e64fd69482b5a27f9a9a07f0c4f07f98/1.png
   
3) После изменения порта nginx на 8000 и перевода SELinux в режим “Enforcing” сервис перестал запускаться:
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/d808a243e64fd69482b5a27f9a9a07f0c4f07f98/2.png
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/d808a243e64fd69482b5a27f9a9a07f0c4f07f98/3.png
   
4) Формируем модуль nis (дистр. “Ubuntu” по дефолту не содержит), принимаем и открываем через неё порт 8000 для nginx:
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/d808a243e64fd69482b5a27f9a9a07f0c4f07f98/4.png
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/d808a243e64fd69482b5a27f9a9a07f0c4f07f98/5.png

5) Запрашиваем информацию по порту 80, и изменяем метку для работы по порту 8000 для всех веб-приложений:
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/d808a243e64fd69482b5a27f9a9a07f0c4f07f98/6.png

6) Включаем булевую политику для возможности проксирования веб-сервера:
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/d808a243e64fd69482b5a27f9a9a07f0c4f07f98/7.png
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/d808a243e64fd69482b5a27f9a9a07f0c4f07f98/8.png

7) Стенд запущен:
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/d808a243e64fd69482b5a27f9a9a07f0c4f07f98/9.png

8) Попытка внести изменения с VM “client”:
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/d808a243e64fd69482b5a27f9a9a07f0c4f07f98/10.png

9) Отключаем запрет на изменение булевым переключателем:
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/d808a243e64fd69482b5a27f9a9a07f0c4f07f98/11.png

10) Меняем некорректно заданный контекст для каталога /etc/named/dynamic и перечитываем его:
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/d808a243e64fd69482b5a27f9a9a07f0c4f07f98/12.png
11) Проверяем, что ошибка больше не появляется:
    https://github.com/UtochkaJZX100/Professional-homeworks/blob/d808a243e64fd69482b5a27f9a9a07f0c4f07f98/13.png
