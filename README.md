1) SELinux установлен и запущен:
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/e829f34d200068c4d3665c0fe188aad9bc99f5cf/1.png

2) После изменения порта nginx на 8000 и перевода SELinux в режим “Enforcing” сервис перестал запускаться:
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/e829f34d200068c4d3665c0fe188aad9bc99f5cf/2.png
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/e829f34d200068c4d3665c0fe188aad9bc99f5cf/3.png
   
3) Формируем модуль nis (дистр. “Ubuntu” по дефолту не содержит), принимаем и открываем через неё порт 8000 для nginx:
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/e829f34d200068c4d3665c0fe188aad9bc99f5cf/4.png
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/e829f34d200068c4d3665c0fe188aad9bc99f5cf/5.png

4) Запрашиваем информацию по порту 80, и изменяем метку для работы по порту 8000 для всех веб-приложений:
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/e829f34d200068c4d3665c0fe188aad9bc99f5cf/6.png

5) Включаем булевую политику для возможности проксирования веб-сервера:
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/e829f34d200068c4d3665c0fe188aad9bc99f5cf/7.png
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/e829f34d200068c4d3665c0fe188aad9bc99f5cf/8.png

6) Стенд запущен:
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/e829f34d200068c4d3665c0fe188aad9bc99f5cf/9.png

7) Попытка внести изменения с VM “client”:
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/e829f34d200068c4d3665c0fe188aad9bc99f5cf/10.png

8) Отключаем запрет на изменение булевым переключателем:
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/e829f34d200068c4d3665c0fe188aad9bc99f5cf/11.png

9) Меняем некорректно заданный контекст для каталога /etc/named/dynamic и перечитываем его:
   https://github.com/UtochkaJZX100/Professional-homeworks/blob/e829f34d200068c4d3665c0fe188aad9bc99f5cf/12.png

10) Проверяем, что ошибка больше не появляется:
    https://github.com/UtochkaJZX100/Professional-homeworks/blob/e829f34d200068c4d3665c0fe188aad9bc99f5cf/13.png
