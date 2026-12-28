# TwinCAT3-HA-MQTT

Home Assistant **MQTT Discovery** for Beckhoff **TwinCAT 3** PLCs.
One function block, `FB_HaMqtt`. Each entity is one line of Structured Text.

Home Assistant creates the devices and entities itself: sensors, binary sensors, switches, lights (on/off, dimmable, tunable white), covers (with and without position) and buttons. States are sent only when they change.

```iecst
fbHa(sHostName:='192.168.1.10', sClientId:='PLC1', sDevIds:='plc1', sDevName:='CX9020');

fbHa.Sensor(name:='Temp', subName:='Kitchen', devClass:='temperature', stateClass:='measurement',
            unit:=sLiteral_TO_UTF8('°C'), Data:=fbHa.Db(fTemp, 0.1, 1));
fbHa.Light(name:='Light', subName:='Kitchen', Value:=bLight);       // HA can switch it
fbHa.CoverPos(name:='Shutter', subName:='Kitchen', Value:=stShutter);

fbHa.CycleEnd();
```

It has run in production on a CX9020 since 2022: one house, about 120 entities, KNX, shutters and lights.

## Features

- **Discovery:** retained config messages, one per PLC cycle, so the cycle time stays flat.
- **Sub-devices:** `subName` makes an HA device per room or machine, linked to the PLC via `via_device`.
- **Availability:** `<base>/state` holds `online`/`offline` (LWT), retained, and is refreshed every hour.
- **State handling:** retained, sent only on change, with a cooldown per entity. `Db()` adds a deadband for analog values and resends at least every 15 min.
- **Commands:** subscriptions are restored automatically after every reconnect. Command topics are only compared when a message has arrived.
- **Automatic re-discovery:** after an online change, or when the number of entities changes, discovery and all states are sent again. No `Set_Conf` toggle needed.
- **Diagnostics outputs:** `nEntities`, `nConnects`, `nRediscoveries`, `bOverflow`.

## Requirements

- TwinCAT 3.1 (tested on 4024, CX9020 / WEC7)
- Libraries: `Tc2_System`, `Tc2_Utilities`, `Tc3_IotBase`, `Tc3_JsonXml`
- Licence **TF6701 TC3 IoT Communication** (MQTT client)
- An MQTT broker, for example the Mosquitto add-on in Home Assistant, with the MQTT integration enabled

## Installation

1. Add the files from `src/Tc3_HaMqtt` to your PLC project: `FB_HaMqtt.TcPOU` and the four `ST_Ha*.TcDUT`.
   Right-click a folder, choose *Add → Existing Item*.
   Or create a library project from them and use *Save as library*.
2. Copy `examples/GVL_MqttSecrets.example.TcGVL` to `GVL_MqttSecrets.TcGVL` and fill in the broker data.
   **Do not commit it**; it is listed in `.gitignore`.
3. Call it once per cycle, as in `examples/MAIN.TcPOU`.

## Rules

- **Call every entity method every cycle, in the same order.** Each call owns one internal slot, numbered by call order. Never put an entity call inside an `IF`.
- `fbHa.Db(...)` must be the `Data` argument of the `Sensor` call itself, because it uses that entity's slot.
- Each instance takes up to 256 entities (`bOverflow` reports more). For more entities, use several instances with different `sBaseTopic`/`sDevIds`.
- Strings must be UTF-8 for HA. Use `sLiteral_TO_UTF8('°C')` for umlauts and the degree sign.

## Topics

| Purpose | Topic |
|---|---|
| Discovery | `homeassistant/<component>/<base>/[<sub>_]<name>/config` |
| State | `<base>/[<sub>/]<name>/stat_t` (more: `bri_stat_t`, `clr_temp_stat_t`, `pos_t`) |
| Command | `<base>/[<sub>/]<name>/cmd_t` (more: `bri_cmd_t`, `clr_temp_cmd_t`, `set_pos_t`) |
| Availability | `<base>/state` → `online` / `offline` |

`uniq_id` = `[sUidPrefix][<sub>_]<name>`

## Entities

| Method | HA component | PLC side |
|---|---|---|
| `Sensor` | sensor | `Data : STRING` |
| `BinarySensor` | binary_sensor | `Value : BOOL` |
| `Switch` | switch | `Value : BOOL` (IN_OUT, both sides write) |
| `Light` | light | `Value : BOOL` (IN_OUT) |
| `LightBri` | light + brightness | `ST_HaLightBri` |
| `LightCt` | light + brightness + colour temp. | `ST_HaLightCt` |
| `Cover` | cover | `ST_HaCover` (command in `Cmd`/`Cmd_Ub`) |
| `CoverPos` | cover + position | `ST_HaCoverPos` (`SollPos` / `IstPos`) |
| `Button` | button | return value TRUE for one cycle |

Helpers:

- `Publish` / `Subscribe` for your own topics. Renew your own subscriptions when `bSubReset` is set.
- `RcvJsonString` / `RcvJsonNumber`
- `TopicOf`
- outputs `bRcv`, `sRcvTopic`, `sRcvPayload`

## Licence

MIT, see [LICENSE](LICENSE). Michael Thallmayer (MT-Automation).

---

**Deutsch, kurz:** Mit dem Funktionsbaustein bindest du TwinCAT-3-Variablen per MQTT-Discovery automatisch in Home Assistant ein: eine Zeile ST je Entität. Zugangsdaten gehören in eine eigene GVL, die nicht ins Git kommt. Nach einem Online-Change läuft die Discovery automatisch neu.
