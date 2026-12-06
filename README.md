# V-SOL GPON OLT (V1.1.9) — Hybrid Auto-Provisioning (Router + Bridge ONU)

Готова конфігурація для **V-SOL GPON OLT** (прошивка `V1.1.9`, рушій `FRRouting 8.0.1`), яка забезпечує **повністю автоматичну реєстрацію (Zero-Touch / Plug & Play)** різних типів ONU на одному PON-порту:
* **HGU ONU з Wi-Fi (на прикладі `MONUV412`)** — автоматично налаштовуються в режим **маршрутизатора (NAT + DHCP-клієнт + Wi-Fi)**.
* **SFU ONU без Wi-Fi (на прикладі `Picotel` / `HWTC` та інших 1-портових моделей)** — автоматично піднімаються в режим **прозорого мосту (Bridge)** через `eth 1`.

---

## Архітектура та логіка роботи

* **L2-топологія:** єдиний нетегований `VLAN 1` (підійде для схем, де маршрутизацію, NAT та видачу IP-адрес по DHCP виконує верхній роутер, наприклад MikroTik).
* **Пріоритет вибору режиму (`onu auto-learn`):**
  1. За замовчуванням на порту `gpon 0/1` призначаються профілі `line_1` + `srv_2` (`eth 1` у режимі `transparent`), тому будь-яка невідома або 1-портова ONU піднімається як **Bridge**.
  2. Глобальні правила `onu auto-learn bind ... MONUV412` (із нечітким пошуком `matching-type fuzzy`) перекривають дефолт порту для Wi-Fi моделей і призначають їм `line_1` + `srv_1` (`veip 1`) + `pri_1` (**Router + Wi-Fi**).

### Структура профілів

| Профіль | Призначення | Ключові параметри |
| :--- | :--- | :--- |
| **`default1`** (`dba id 128`) | Смуга пропускання (Upstream) | `type 3`, гарантована `1 Mbps` (`1024`), максимальна `1 Gbps` (`1024000`) |
| **`line_1`** (`line id 1`) | Транспортний канал PON | `T-CONT 1` → `GEM 1` → `untag vlan 1` |
| **`srv_1`** (`srv id 1`) | Сервісний порт для HGU (Router) | `portvlan veip 1 mode transparent` |
| **`srv_2`** (`srv id 2`) | Сервісний порт для SFU (Bridge) | `portvlan eth 1 mode transparent` |
| **`pri_1`** (`pri id 1`) | OMCI-налаштування роутера та Wi-Fi | WAN DHCP + NAT, DNS `1.1.1.1`/`8.8.8.8`, прив'язка `lan1`, `lan2`, `ssid1`, Wi-Fi SSID `V-SOL` |

---

#### Доступ за замовчуванням (після імпорту конфігу)

* **Web / SSH IP:** `192.168.8.200` (`VLAN 1`)
* **Логін:** `admin`
* **Пароль (стандартний заводський V-SOL):** `Xpon@Olt9417#`
* **Enable-пароль:** `Xpon@Olt9417#`

## Швидке розгортання

### Варіант А: Завантаження конфіг-файлу через Web / TFTP / FTP
1. Відредагуйте у файлі `vsol-gpon-olt-hybrid.conf` під ваші потреби:
   * IP-адресу керування в блоці `interface vlan 1` (за замовчуванням `192.168.8.200/24`).
   * Назву Wi-Fi мережі (за замовчуванням V-SOL) та пароль (за замовчуванням 12345678) у блоці `profile pri id 1 name pri_1` (`wifi_ssid 1 name V-SOL ... shared_key 12345678`).
2. Завантажте файл на OLT через веб-інтерфейс (**System Configuration → Device Management → Config File → Restore Configuration → Select File (вибрати файл конфігурації) → Restore**). Після відновлення конфігурації пристрій перезавантажиться автоматично.
3. Змініть пароль адміністратора на власний (**System Configuration → User Management → User Table (натисніть на олівець) → введіть двічі новий пароль → Edit**)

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
