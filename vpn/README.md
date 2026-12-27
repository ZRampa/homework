# VPN и виртуальная сеть

Две виртуалки в VirtualBox, сеть NAT Network 10.10.10.0/24.

| Машина | IP | Что настроено |
|---|---|---|
| vm1 | 10.10.10.10 | WireGuard сервер |
| vm2 | 10.10.10.20 | исходящий трафик запрещён (ufw) |
| мой компьютер | 10.10.10.100 | WireGuard клиент |

## Скриншоты

1. Клиент WireGuard подключен, получен адрес 10.10.10.100

   ![wireguard](1-wireguard-client.png)

2. Адрес на компьютере и ping обеих виртуалок через VPN

   ![windows](2-windows-ipconfig-ping.png)

3. vm1: ip адрес и состояние WireGuard

   ![vm1](3-vm1-ip-wg.png)

4. vm2: ip адрес, правила ufw, исходящий ping не проходит

   ![vm2](4-vm2-ip-ufw.png)
