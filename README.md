# V-SOL GPON OLT (V1.1.9) — Hybrid Auto-Provisioning (Router + Bridge ONU)

Готова конфігурація для **V-SOL GPON OLT** (прошивка `V1.1.9`, рушій `FRRouting 8.0.1`), яка забезпечує **повністю автоматичну реєстрацію (Zero-Touch / Plug & Play)** різних типів ONU на одному PON-порту:
* **HGU ONU з Wi-Fi (на прикладі `MONUV412` / `V412`)** — автоматично налаштовуються в режим **маршрутизатора (NAT + DHCP-клієнт + Wi-Fi)**.
* **SFU ONU без Wi-Fi (на прикладі `Picotel` / `HWTC` та інших 1-портових моделей)** — автоматично піднімаються в режим **прозорого мосту (Bridge)**.

---

## Архітектура та логіка роботи

* **L2-топологія:** єдиний нетегований `VLAN 1` (підходить для схем, де маршрутизацію, NAT та видачу IP-адрес по DHCP виконує верхній роутер, наприклад MikroTik)[cite: 4].
* **Єдиний набір профілів порту (`onu auto-learn`):**
  На порту `gpon 0/1` за замовчуванням призначається одна спільна трійка профілів (`line_1` + `srv_1` + `pri_1`) для будь-якої нової ONU[cite: 4]:
  1. **HGU ONU з Wi-Fi** приймають усі три профілі та піднімаються як **маршрутизатор із Wi-Fi `V-SOL`**.
  2. **SFU ONU без Wi-Fi** автоматично відхиляють роутерний профіль `pri_1`, зберігають `line_1` + `srv_1` (`veip 1 mode transparent`) і працюють як **прозорий міст (Bridge)** без окремого мапінгу фізичного порту.

### Структура профілів

| Профіль | Призначення | Ключові параметри |
| :--- | :--- | :--- |
| **`default1`** (`dba id 128`) | Смуга пропускання (Upstream) | `type 3`, гарантована `1 Mbps` (`1024`), максимальна `1 Gbps` (`1024000`) |
| **`line_1`** (`line id 1`) | Транспортний канал PON | `T-CONT 1` → `GEM 1` → `untag vlan 1` |
| **`srv_1`** (`srv id 1`) | Сервісний порт ONU | `portvlan veip 1 mode transparent` (працює для HGU і SFU) |
| **`pri_1`** (`pri id 1`) | OMCI-налаштування роутера та Wi-Fi | WAN DHCP + NAT, DNS `1.1.1.1`/`8.8.8.8`, прив'язка `lan1`, `lan2`, `ssid1`, Wi-Fi SSID `V-SOL`[cite: 4] |

---

## Доступ за замовчуванням (після імпорту конфігу)

* **Web / SSH IP:** `192.168.8.200` (`VLAN 1`)[cite: 4]
* **Логін:** `admin`
* **Пароль (стандартний заводський V-SOL):** `Xpon@Olt9417#`
* **Enable-пароль:** `Xpon@Olt9417#`

---

## Швидке розгортання (імпорт конфіг-файлу)

1. За потреби відредагуйте у файлі конфігурації під ваші параметри:
   * IP-адресу керування в блоці `interface vlan 1` (за замовчуванням `192.168.8.200/24`).
   * Назву Wi-Fi мережі та пароль у блоці `profile pri id 1 name pri_1` (`wifi_ssid 1 name V-SOL ... shared_key 12345678`).
2. Завантажте конфіг на OLT через веб-інтерфейс (**System → Configuration → Import / Restore**) або CLI та перезавантажте комутатор[cite: 4].

---

## Корисні команди діагностики (CLI)

Усі команди моніторингу GPON виконуються з контексту порту `interface gpon 0/1`:

```text
configure terminal
interface gpon 0/1
  show onu info           # Список зареєстрованих ONU, SN, статус, профілі
  show onu optical-info   # Повна оптична телеметрія (Rx/Tx Power, температура, вольтаж)
  show onu rx-power       # Вхідний сигнал на ONU (dBm)
  show onu tx-power       # Вихідний сигнал від ONU (dBm)
  show onu distance       # Відстань до кожної ONU (м)
  show onu state          # Стан реєстрації ONU

### Варіант Б: Вставка основних блоків через CLI (SSH / Console)
```text

configure terminal

! 1. Створення сервісного профілю (прозорий режим VEIP для HGU та SFU)
profile srv id 1 name srv_1
  portvlan veip 1 mode transparent
  commit
exit

! 2. Створення лінійного профілю (T-CONT, GEM-порт та мапінг у нетегований VLAN 1)
profile line id 1 name line_1
  tcont 1 name Tcont1 dba default1
    gemport 1 tcont 1 gemport_name gem_1
      service ser_1 gemport 1 untag vlan 1
  commit
exit

! 3. Створення профілю маршрутизатора та Wi-Fi для HGU ONU (MONUV412 / V412)
profile pri id 1 name pri_1
  wan_adv add route
  wan_adv index 1 route mode internet mtu 1500
  wan_adv index 1 route ipv4 dhcp dns primary 1.1.1.1 secondary 8.8.8.8 nat enable
  wan_adv index 1 bind lan lan1 lan2
  wan_adv index 1 bind ssid ssid1
  wifi_ssid 1 name V-SOL hide disable auth_mode wpapsk_wpa2psk encrypt_type tkipaes shared_key 12345678 rekey_interval 0
exit

! 4. Прив'язка профілів автореєстрації на порт gpon 0/1
interface gpon 0/1
  onu auto-learn line-profile name line_1
  onu auto-learn srv-profile name srv_1
  onu auto-learn pri-profile name pri_1
exit

! 5. Перемикання режиму зіставлення моделей на fuzzy
onu auto-learn bind matching-type fuzzy

! 6. Увімкнення SSH-сервера
sshd
  sshd enable
exit

! 7. Збереження конфігурації у flash-пам'ять
end
write
