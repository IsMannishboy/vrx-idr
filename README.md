# vrx-idr

Сервис на VRX: клиент шлёт `IDR` на UDP :5605, сервис просит у VTX опорный кадр
(байт `0x0A` на 127.0.0.1:4486) и отвечает `OK <мс>`, когда кадр виден в потоке :5601,
или `ERR timeout` через 3 с. Запросы к VTX не чаще раза в секунду.

Сборка: `CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -trimpath -ldflags "-s -w" -o vrx-idr .`
Тесты: `go test ./...`

Установка на VRX: `vrx-idr` -> `/usr/bin/vrx-idr`, `S99vrx-idr` -> `/etc/init.d/S99vrx-idr` (оба 755), `sync`.
Управление: `/etc/init.d/S99vrx-idr {start|stop|restart|status}`, лог: `grep vrx-idr /var/log/messages`.
Удаление: `/etc/init.d/S99vrx-idr stop; rm /etc/init.d/S99vrx-idr /usr/bin/vrx-idr; sync`
# vrx-idr
