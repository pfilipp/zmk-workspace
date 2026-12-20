# Offline switch chord + left-first dongle rule — Implementation Plan (Amendment 1)

> **Superseded in part (2026-12-20):** Task 2 (the held-chord listener, its devicetree binding and
> the keymap node) was replaced by an automatic no-dongle fallback, see `design.md`. Task 1 was
> implemented as written, plus `src/split/mode_fallback.c` and two Kconfig options. Task 3 (dongle
> left-first rule) and the checklist rows that do not mention the chord still stand and are not
> implemented yet.

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let the left half switch to standalone mode by holding a key chord when no dongle is reachable, and make the dongle refuse the right half whenever the left half is not connected to it, so a switch the dongle never saw cannot leave the right half captured.

**Architecture:** The reboot-and-switch work moves out of the `&split_mode` behavior into `src/split/role.c` as one entry point, `zmk_split_role_request_mode()`. A new listener (`src/split/mode_chord.c`, dynamic build only) watches raw `zmk_position_state_changed` events while the half runs as a peripheral with no central connected, and calls that entry point after a configurable hold. On the dongle, `central_mode_gate.c` stops persisting the mode and instead allows a non-left peripheral only while the left slot is connected and no switch is in flight.

**Tech Stack:** ZMK fork `pfilipp/zmk` (checked out at `zmk/`, branch `split-dual-role`), Zephyr 4.1 (`zephyr/`), Kconfig, devicetree, C. Builds: `just build <artifact-name> -p` from the workspace root inside the direnv/nix shell. No unit-test harness runs on this macOS host (native_sim is Linux-only): every task is verified by clean builds plus the on-hardware checklist, as in the base plan.

**Spec:** `docs/spec/split-dual-role/design.md` — sections marked *Amendment 1*. Base plan: `docs/spec/split-dual-role/plan.md`.

## Global Constraints

- All fork changes stay behind `CONFIG_ZMK_SPLIT_ROLE_DYNAMIC` (left half) or `CONFIG_ZMK_SPLIT_CENTRAL_MODE_GATE` (dongle). Targets `halcyon_ferris_left`, `halcyon_ferris_right`, `halcyon_ferris_dongle`, `halcyon_ferris_left_standalone` and both Sweep targets must build with no new warnings and no behavioral change.
- Dongle-mode power is untouched: the chord listener does no scanning and no advertising; its only radio activity is the switch itself.
- Chord hold default `1500` ms. Halcyon chords: `LH0 LT3` → `&split_mode SM_HOST 1`, `LH0 LT2` → `&split_mode SM_HOST 2` (34-key labels: `LH0`=31, `LT3`=1 (W), `LT2`=2 (E)).
- The chord never fires when `zmk_split_role_is_central()` or `zmk_split_bt_peripheral_is_connected()` is true; both are re-checked at hold expiry.
- Dongle: `split/mode` is no longer persisted; `split/left_slot` still is. RAM mode: standalone from the command until the left slot reconnects.
- Work in `zmk/` goes on the existing branch `split-dual-role`; never force-push. Commit format `feat|fix|chore|docs(<scope>): <description>`. Every commit message ends with:
  ```
  Co-Authored-By: Claude Fable 5.1 <noreply@anthropic.com>
  ```
- The behavior node name stays `splmode` (≤ 8 chars, BLE run-behavior payload).
- Do not touch unrelated code. If `git -C zmk status` shows uncommitted changes you did not make, leave them alone and commit only your files by path.

## Review Focus

Failure modes the spec implies that no build can exercise. Each has a line in the hardware checklist (Task 4) and the reviewer reads the owning code with it in mind:

1. **Chord held while the dongle is reconnecting after wake**: the hold must not switch if the central connected during the 1.5 s. Owner: Task 2 (`chord_work_cb` re-checks `zmk_split_bt_peripheral_is_connected()`; `zmk_split_peripheral_status_changed` with `connected` cancels the timer).
2. **A third key pressed during the hold** (e.g. a typo while the laptop is off): must cancel, not fire. Owner: Task 2 (`exactly this chord and nothing else` rule in `evaluate_chords`).
3. **Right half wakes alone in dongle mode** (left still asleep): the dongle must refuse it, then take it after the left reconnects, with no manual step. Owner: Task 3 (`allows()` returns false while left slot not `CONNECTED`; scanning continues because `split_central_eir_found` returns false without stopping it).
4. **Dongle reboots while the left is standalone** (laptop power-cycled): RAM mode resets to dongle, yet the right must still be refused because the left never connects. Owner: Task 3 (left-first rule is independent of RAM mode).
5. **Chord keys are the same keys as `&lt 2 SPACE` and `W`/`E` online**: with the dongle connected the listener must stay inert so typing is unchanged. Owner: Task 2 (early bubble on `zmk_split_bt_peripheral_is_connected()`).

---

## File Structure

Fork (`zmk/app/`):

| Path | Responsibility |
|---|---|
| `include/zmk/split/role.h` | add `zmk_split_role_request_mode()` (modify) |
| `src/split/role.c` | the switch work item (moved here from the behavior) (modify) |
| `src/behaviors/behavior_split_mode.c` | thin caller of `zmk_split_role_request_mode()` (modify) |
| `dts/bindings/zmk,split-mode-chords.yaml` | devicetree binding for the chord container (create) |
| `src/split/mode_chord.c` | chord listener, dynamic build only (create) |
| `src/split/CMakeLists.txt` | compile `mode_chord.c` under dynamic (modify) |
| `include/zmk/split/bluetooth/central.h` | `zmk_split_bt_central_peripheral_connected()` (create) |
| `src/split/bluetooth/central.c` | implement it (modify) |
| `include/zmk/split/central_mode_gate.h`, `src/split/central_mode_gate.c` | left-first rule, drop mode persistence (modify) |

Workspace:

| Path | Responsibility |
|---|---|
| `config/halcyon_ferris.keymap` | chord node under `#ifdef HALCYON_DUAL_ROLE` (modify) |
| `docs/spec/split-dual-role/hardware-checklist.md` | new/changed checks (modify) |

---

### Task 1: Move the switch work into `role.c` behind `zmk_split_role_request_mode()`

**Files:**
- Modify: `zmk/app/include/zmk/split/role.h`
- Modify: `zmk/app/src/split/role.c`
- Modify: `zmk/app/src/behaviors/behavior_split_mode.c:36-130`

**Interfaces:**
- Produces: `int zmk_split_role_request_mode(enum zmk_split_mode mode, bool set_profile, uint8_t profile);` — schedules the switch (persist profile if `set_profile`, persist mode, switch-pending guard, stop scan/adv, drop links, reboot). Returns `0` when scheduled, `-EBUSY` when a switch is already in progress. Must be called from a work-queue/thread context (it is called from the keymap on the dongle-forwarded path and from a delayable work in Task 2), never from a BLE callback. Only available under `CONFIG_ZMK_SPLIT_ROLE_DYNAMIC`.

- [ ] **Step 1: Declare the entry point in `role.h`**

Inside the `#if IS_ENABLED(CONFIG_ZMK_SPLIT_ROLE_DYNAMIC)` block of `zmk/app/include/zmk/split/role.h`, after `zmk_split_role_set_switch_pending(void);`, add:

```c
/* Switch the persisted mode (and, with set_profile, the host profile) and reboot into it. Runs
 * the switch from the system work queue; the running role is fixed until the reboot. Returns
 * -EBUSY while a previous switch is still in flight. */
int zmk_split_role_request_mode(enum zmk_split_mode mode, bool set_profile, uint8_t profile);
```

- [ ] **Step 2: Move the switch work into `role.c`**

In `zmk/app/src/split/role.c` add the includes after `#include <zephyr/bluetooth/conn.h>`:

```c
#include <zephyr/kernel.h>
#include <zephyr/sys/reboot.h>
#include <zephyr/bluetooth/bluetooth.h> /* bt_le_scan_stop / bt_le_adv_stop */
```

Append at the end of the file (before `SETTINGS_STATIC_HANDLER_DEFINE` is fine too; order inside the file does not matter):

```c
/* Leave the context that delivered the request; the switch work persists, drops links and
 * reboots. */
#define SWITCH_DELAY_MS 100
/* Time for the disconnects to go out on air before the reboot. */
#define REBOOT_DELAY_MS 300

/* Request captured at call time, acted on from the system work queue. */
static enum zmk_split_mode pending_mode;
static bool pending_profile_set;
static uint8_t pending_profile;

static void reboot_work_cb(struct k_work *work) {
    LOG_INF("Rebooting into new split mode");
    sys_reboot(SYS_REBOOT_WARM);
}

static K_WORK_DELAYABLE_DEFINE(reboot_work, reboot_work_cb);

static void disconnect_conn(struct bt_conn *conn, void *data) {
    bt_conn_disconnect(conn, BT_HCI_ERR_REMOTE_USER_TERM_CONN);
}

static void switch_work_cb(struct k_work *work) {
    int err;

    if (pending_profile_set) {
        err = zmk_ble_prof_select_persist(pending_profile);
        if (err) {
            LOG_ERR("Failed to select host profile %d (%d); mode switch aborted", pending_profile,
                    err);
            return;
        }
    }

    err = zmk_split_role_set_mode(pending_mode);
    if (err) {
        LOG_ERR("Failed to persist split mode %d (%d); mode switch aborted", pending_mode, err);
        return;
    }

    /* Block every advertising/scanning restart that the disconnects would otherwise trigger,
     * and stop whatever is running now so nothing connects inside the reboot window. */
    zmk_split_role_set_switch_pending();
    err = bt_le_scan_stop();
    if (err && err != -EALREADY) {
        LOG_DBG("Scan stop: %d", err);
    }
    err = bt_le_adv_stop();
    if (err && err != -EALREADY) {
        LOG_DBG("Advertising stop: %d", err);
    }

    bt_conn_foreach(BT_CONN_TYPE_LE, disconnect_conn, NULL);
    LOG_INF("Split mode -> %s, rebooting shortly",
            pending_mode == ZMK_SPLIT_MODE_DONGLE ? "dongle" : "standalone");
    k_work_schedule(&reboot_work, K_MSEC(REBOOT_DELAY_MS));
}

static K_WORK_DELAYABLE_DEFINE(switch_work, switch_work_cb);

int zmk_split_role_request_mode(enum zmk_split_mode mode, bool set_profile, uint8_t profile) {
    if (k_work_delayable_is_pending(&switch_work) || k_work_delayable_is_pending(&reboot_work)) {
        return -EBUSY;
    }

    pending_mode = mode;
    pending_profile_set = set_profile;
    pending_profile = profile;
    k_work_schedule(&switch_work, K_MSEC(SWITCH_DELAY_MS));
    return 0;
}
```

- [ ] **Step 3: Make the behavior a thin caller**

In `zmk/app/src/behaviors/behavior_split_mode.c`, inside `#if IS_ENABLED(CONFIG_ZMK_SPLIT_ROLE_DYNAMIC)`, delete everything from the `/* Leave the BLE callback ... */` comment through `static K_WORK_DELAYABLE_DEFINE(switch_work, switch_work_cb);` (the two `#define`s, the three `pending_*` statics, `reboot_work_cb`, `reboot_work`, `disconnect_conn`, `switch_work_cb`, `switch_work`). Replace the tail of `handle_pressed` so the whole function reads:

```c
static int handle_pressed(struct zmk_behavior_binding *binding,
                          struct zmk_behavior_binding_event event) {
    bool host_cmd = binding->param1 == SPLIT_MODE_HOST_CMD;
    enum zmk_split_mode requested = host_cmd ? ZMK_SPLIT_MODE_STANDALONE : ZMK_SPLIT_MODE_DONGLE;

    if (host_cmd && binding->param2 >= ZMK_BLE_PROFILE_COUNT) {
        LOG_ERR("Host profile %d out of range (max %d)", binding->param2,
                ZMK_BLE_PROFILE_COUNT - 1);
        return ZMK_BEHAVIOR_OPAQUE;
    }

    if (requested == zmk_split_role_get_mode()) {
        if (host_cmd) {
            /* Already standalone: just change the host profile, no reboot. This runs on the
             * system work queue (local keymap), never in a BLE callback. */
            int err = zmk_ble_prof_select_persist(binding->param2);
            if (err) {
                LOG_ERR("Failed to select host profile %d (%d)", binding->param2, err);
            }
        } else {
            LOG_DBG("Already in dongle mode");
        }
        return ZMK_BEHAVIOR_OPAQUE;
    }

    int err = zmk_split_role_request_mode(requested, host_cmd, binding->param2);
    if (err == -EBUSY) {
        LOG_DBG("Mode switch already in progress");
    } else if (err) {
        LOG_ERR("Failed to request split mode %d (%d)", requested, err);
    }
    return ZMK_BEHAVIOR_OPAQUE;
}
```

Then remove the now-unused includes from the top of the file: `<zephyr/sys/reboot.h>`, `<zephyr/bluetooth/bluetooth.h>`, `<zephyr/bluetooth/conn.h>`. Keep `<zephyr/kernel.h>`, `<zmk/split/role.h>` and the rest.

- [ ] **Step 4: Build the three dual targets**

```bash
cd /Users/pfilipp/Projects/private/zmk-workspace
just build halcyon_ferris_left_dual -p 2>&1 | grep -E "error|warning|FLASH:" ; echo "left exit: ${PIPESTATUS[0]}"
just build halcyon_ferris_dongle_dual -p 2>&1 | grep -E "error|warning|FLASH:" ; echo "dongle exit: ${PIPESTATUS[0]}"
just build halcyon_ferris_right_dual -p 2>&1 | grep -E "error|warning|FLASH:" ; echo "right exit: ${PIPESTATUS[0]}"
```
Expected: all three exit 0, no `error`, no warnings mentioning `split_mode`, `role.c` or unused functions/includes. Note the `FLASH:` line of `halcyon_ferris_left_dual`; it should be within a few hundred bytes of before (this is a move, not an addition).

- [ ] **Step 5: Confirm the symbol moved**

```bash
nm .build/halcyon_ferris_left_dual/zephyr/zephyr.elf | grep -E "zmk_split_role_request_mode|switch_work_cb"
nm .build/halcyon_ferris_dongle_dual/zephyr/zephyr.elf | grep -c zmk_split_role_request_mode
```
Expected: the first prints both symbols (`T zmk_split_role_request_mode`, `t switch_work_cb`); the second prints `0` (dongle is not a dynamic build).

- [ ] **Step 6: Commit (fork)**

```bash
cd zmk && git add app/include/zmk/split/role.h app/src/split/role.c app/src/behaviors/behavior_split_mode.c && git commit -q -m "refactor(split): move the mode switch work into role.c behind zmk_split_role_request_mode

Co-Authored-By: Claude Fable 5.1 <noreply@anthropic.com>" && git log --oneline -1 && cd ..
```

---

### Task 2: Offline switch chord — binding, listener, keymap node

**Files:**
- Create: `zmk/app/dts/bindings/zmk,split-mode-chords.yaml`
- Create: `zmk/app/src/split/mode_chord.c`
- Modify: `zmk/app/src/split/CMakeLists.txt:22`
- Modify: `config/halcyon_ferris.keymap` (after the `#endif` of the `BT_KEY_*` block, line ~39)

**Interfaces:**
- Consumes: `zmk_split_role_request_mode(mode, set_profile, profile)` from Task 1; `zmk_split_role_is_central()` (`zmk/split/role.h`); `zmk_split_bt_peripheral_is_connected()` (`zmk/split/bluetooth/peripheral.h`); events `zmk_position_state_changed` (`.position`, `.state`) and `zmk_split_peripheral_status_changed` (`.connected`); dt-binding constants `SPLIT_MODE_HOST_CMD`/`SPLIT_MODE_DONGLE_CMD` (`dt-bindings/zmk/split_mode.h`).
- Produces: devicetree compatible `zmk,split-mode-chords` with property `hold-ms` and children carrying `key-positions` + `bindings = <&split_mode ...>`.

- [ ] **Step 1: Write the binding**

`zmk/app/dts/bindings/zmk,split-mode-chords.yaml`:

```yaml
# Copyright (c) 2026 The ZMK Contributors
# SPDX-License-Identifier: MIT

description: |
  Key chords a dynamic-role split half detects on its own, without a keymap, while it runs as a
  split peripheral with no central connected. Holding a chord for hold-ms runs its &split_mode
  binding. Only consumed by builds with CONFIG_ZMK_SPLIT_ROLE_DYNAMIC.

compatible: "zmk,split-mode-chords"

properties:
  hold-ms:
    type: int
    default: 1500
    description: How long every key of a chord must stay pressed before it fires.

child-binding:
  description: "A chord: raw key positions on this half and the &split_mode binding to run"

  properties:
    key-positions:
      type: array
      required: true
    bindings:
      type: phandle-array
      required: true
      description: Exactly one &split_mode binding (SM_HOST n or SM_DONGLE).
```

- [ ] **Step 2: Write the listener**

`zmk/app/src/split/mode_chord.c`:

```c
/*
 * Copyright (c) 2026 The ZMK Contributors
 *
 * SPDX-License-Identifier: MIT
 */

#define DT_DRV_COMPAT zmk_split_mode_chords

#include <zephyr/device.h>
#include <zephyr/kernel.h>
#include <zephyr/logging/log.h>

#include <dt-bindings/zmk/split_mode.h>
#include <zmk/event_manager.h>
#include <zmk/events/position_state_changed.h>
#include <zmk/events/split_peripheral_status_changed.h>
#include <zmk/matrix.h>
#include <zmk/split/role.h>
#include <zmk/split/bluetooth/peripheral.h>

LOG_MODULE_DECLARE(zmk, CONFIG_ZMK_LOG_LEVEL);

#if DT_HAS_COMPAT_STATUS_OKAY(DT_DRV_COMPAT)

/* Escape hatch for dongle mode: the half runs no keymap then, so a mode switch is only reachable
 * through the dongle. These chords are matched on raw positions and only arm while no central is
 * connected, so with the dongle present the ordinary keymap path is the only one that acts. */

#define HOLD_MS DT_INST_PROP(0, hold_ms)

struct mode_chord {
    const uint8_t *positions;
    uint8_t len;
    uint8_t cmd; /* SPLIT_MODE_DONGLE_CMD / SPLIT_MODE_HOST_CMD */
    uint8_t profile;
};

#define CHORD_POSITIONS(n) static const uint8_t _CONCAT(chord_pos_, n)[] = DT_PROP(n, key_positions);
DT_INST_FOREACH_CHILD(0, CHORD_POSITIONS)

#define CHORD_INST(n)                                                                              \
    {                                                                                              \
        .positions = _CONCAT(chord_pos_, n),                                                       \
        .len = DT_PROP_LEN(n, key_positions),                                                      \
        .cmd = DT_PHA_BY_IDX(n, bindings, 0, param1),                                              \
        .profile = DT_PHA_BY_IDX(n, bindings, 0, param2),                                          \
    }

static const struct mode_chord chords[] = {DT_INST_FOREACH_CHILD_SEP(0, CHORD_INST, (, ))};

static bool pressed[ZMK_KEYMAP_LEN];
static uint8_t pressed_count;
static const struct mode_chord *armed;

static bool chord_is_down(const struct mode_chord *chord) {
    if (pressed_count != chord->len) {
        /* Exactly this chord and nothing else. */
        return false;
    }
    for (int i = 0; i < chord->len; i++) {
        if (chord->positions[i] >= ZMK_KEYMAP_LEN || !pressed[chord->positions[i]]) {
            return false;
        }
    }
    return true;
}

static bool guards_block(void) {
    /* Central role: the keymap owns &split_mode. Connected peripheral: the dongle owns it. */
    return zmk_split_role_is_central() || zmk_split_bt_peripheral_is_connected();
}

static void chord_work_cb(struct k_work *work) {
    const struct mode_chord *chord = armed;
    armed = NULL;

    if (chord == NULL) {
        return;
    }
    if (guards_block() || !chord_is_down(chord)) {
        /* A central connected during the hold, or the keys moved. */
        LOG_DBG("Chord no longer valid at hold expiry");
        return;
    }

    enum zmk_split_mode mode =
        chord->cmd == SPLIT_MODE_HOST_CMD ? ZMK_SPLIT_MODE_STANDALONE : ZMK_SPLIT_MODE_DONGLE;
    if (mode == zmk_split_role_get_mode()) {
        LOG_DBG("Chord requests the current mode; ignoring");
        return;
    }

    LOG_INF("Offline chord held %d ms: switching to %s", HOLD_MS,
            mode == ZMK_SPLIT_MODE_STANDALONE ? "standalone" : "dongle");
    int err = zmk_split_role_request_mode(mode, chord->cmd == SPLIT_MODE_HOST_CMD, chord->profile);
    if (err) {
        LOG_WRN("Chord switch not scheduled (%d)", err);
    }
}

static K_WORK_DELAYABLE_DEFINE(chord_work, chord_work_cb);

static void disarm(void) {
    if (armed != NULL) {
        k_work_cancel_delayable(&chord_work);
        armed = NULL;
    }
}

static void evaluate_chords(void) {
    const struct mode_chord *match = NULL;

    for (int i = 0; i < ARRAY_SIZE(chords); i++) {
        if (chord_is_down(&chords[i])) {
            match = &chords[i];
            break;
        }
    }

    if (match == armed) {
        return;
    }
    disarm();
    if (match != NULL) {
        armed = match;
        k_work_schedule(&chord_work, K_MSEC(HOLD_MS));
    }
}

static int mode_chord_listener(const zmk_event_t *eh) {
    const struct zmk_split_peripheral_status_changed *status;
    if ((status = as_zmk_split_peripheral_status_changed(eh)) != NULL) {
        if (status->connected) {
            disarm();
        }
        return ZMK_EV_EVENT_BUBBLE;
    }

    const struct zmk_position_state_changed *pos = as_zmk_position_state_changed(eh);
    if (pos == NULL || pos->position >= ZMK_KEYMAP_LEN) {
        return ZMK_EV_EVENT_BUBBLE;
    }

    /* Always track key state so a chord assembled before the guard cleared is still seen. */
    if (pressed[pos->position] != pos->state) {
        pressed[pos->position] = pos->state;
        pressed_count += pos->state ? 1 : -1;
    }

    if (guards_block()) {
        disarm();
        return ZMK_EV_EVENT_BUBBLE;
    }

    evaluate_chords();
    return ZMK_EV_EVENT_BUBBLE;
}

ZMK_LISTENER(mode_chord, mode_chord_listener);
ZMK_SUBSCRIPTION(mode_chord, zmk_position_state_changed);
ZMK_SUBSCRIPTION(mode_chord, zmk_split_peripheral_status_changed);

#endif /* DT_HAS_COMPAT_STATUS_OKAY(DT_DRV_COMPAT) */
```

Notes for the implementer:
- `DT_PHA_BY_IDX(n, bindings, 0, param1)` reads the first cell of `bindings = <&split_mode SM_HOST 1>`; the `splmode` node's binding (`two_param.yaml`) names its cells `param1`/`param2`. If the build says the cell name is unknown, check `zmk/app/dts/bindings/behaviors/two_param.yaml` for the real names and use those.
- `pressed_count` uses `+= pos->state ? 1 : -1`; `uint8_t` wraps correctly because we only subtract when a press was recorded.

- [ ] **Step 3: Compile it under the dynamic option**

In `zmk/app/src/split/CMakeLists.txt`, after the `target_sources_ifdef(CONFIG_ZMK_SPLIT_ROLE_DYNAMIC app PRIVATE role.c)` line add:

```cmake
target_sources_ifdef(CONFIG_ZMK_SPLIT_ROLE_DYNAMIC app PRIVATE mode_chord.c)
```

- [ ] **Step 4: Add the Halcyon chords to the shared keymap**

In `config/halcyon_ferris.keymap`, directly after the `#endif` that closes the `BT_KEY_0..2` block (currently line 39), insert:

```c
/* Offline escape hatch for dongle mode: the dongle normally interprets the BT keys, so with the
 * dongle off the left half detects these raw chords itself (inner thumb + the HOST 1 / HOST 2
 * key, held 1.5 s) and switches to standalone. See docs/spec/split-dual-role/design.md. */
#ifdef HALCYON_DUAL_ROLE
/ {
    split_mode_chords {
        compatible = "zmk,split-mode-chords";
        hold-ms = <1500>;

        host1 {
            key-positions = <LH0 LT3>;
            bindings = <&split_mode SM_HOST 1>;
        };

        host2 {
            key-positions = <LH0 LT2>;
            bindings = <&split_mode SM_HOST 2>;
        };
    };
};
#endif
```

`LH0`/`LT3`/`LT2` come from `zmk-helpers/key-labels/34.h`, already included above (`LH0`=31, `LT3`=1, `LT2`=2).

- [ ] **Step 5: Build the left dual target and inspect the devicetree**

```bash
cd /Users/pfilipp/Projects/private/zmk-workspace
just build halcyon_ferris_left_dual -p 2>&1 | grep -E "error|warning|FLASH:" ; echo "left exit: ${PIPESTATUS[0]}"
grep -n -A12 "split_mode_chords {" .build/halcyon_ferris_left_dual/zephyr/zephyr.dts
nm .build/halcyon_ferris_left_dual/zephyr/zephyr.elf | grep -E "mode_chord_listener|chord_work_cb"
```
Expected: exit 0, no errors/warnings. The dts shows the node with `hold-ms = < 0x5dc >`, `host1` with `key-positions = < 0x1f 0x1 >`, `host2` with `< 0x1f 0x2 >`, and both `bindings` pointing at the `splmode` phandle. `nm` prints both symbols.

- [ ] **Step 6: Build the other targets and confirm they ignore the node**

```bash
just build halcyon_ferris_dongle_dual -p 2>&1 | grep -E "error|warning" ; echo "dongle exit: ${PIPESTATUS[0]}"
just build halcyon_ferris_right_dual -p 2>&1 | grep -E "error|warning" ; echo "right exit: ${PIPESTATUS[0]}"
just build halcyon_ferris_left -p 2>&1 | grep -E "error|warning" ; echo "old left exit: ${PIPESTATUS[0]}"
nm .build/halcyon_ferris_dongle_dual/zephyr/zephyr.elf | grep -c mode_chord_listener
grep -c "split_mode_chords" .build/halcyon_ferris_left/zephyr/zephyr.dts
```
Expected: all exit 0; the dongle has no `mode_chord_listener` (prints `0`); the old non-dual left has no `split_mode_chords` node (prints `0`, because `HALCYON_DUAL_ROLE` is not defined there).

- [ ] **Step 7: Commit (fork, then workspace)**

```bash
cd zmk && git add app/dts/bindings/zmk,split-mode-chords.yaml app/src/split/mode_chord.c app/src/split/CMakeLists.txt && git commit -q -m "feat(split): offline split-mode chords for a dynamic-role peripheral

Hold a configured raw key chord while no central is connected to run its
&split_mode binding without a keymap, so the half can leave dongle mode when
the dongle is unreachable.

Co-Authored-By: Claude Fable 5.1 <noreply@anthropic.com>" && git log --oneline -1 && cd ..
git add config/halcyon_ferris.keymap && git commit -q -m "feat(halcyon): offline chords LH0+W / LH0+E switch to standalone when the dongle is away

Co-Authored-By: Claude Fable 5.1 <noreply@anthropic.com>" && git log --oneline -1
```

---

### Task 3: Dongle left-first rule

**Files:**
- Create: `zmk/app/include/zmk/split/bluetooth/central.h`
- Modify: `zmk/app/src/split/bluetooth/central.c` (near `confirm_peripheral_slot_conn`, line ~255)
- Modify: `zmk/app/include/zmk/split/central_mode_gate.h`
- Modify: `zmk/app/src/split/central_mode_gate.c`

**Interfaces:**
- Produces: `bool zmk_split_bt_central_peripheral_connected(int slot);` — true when `0 <= slot < ZMK_SPLIT_BLE_PERIPHERAL_COUNT` and `peripherals[slot].state == PERIPHERAL_SLOT_STATE_CONNECTED`. Slot index equals the bond index used by `zmk_ble_peripheral_addr()` (`reserve_peripheral_slot` derives it from `zmk_ble_put_peripheral_addr`).
- Keeps: `zmk_split_central_mode_gate_allows`, `..._enter_standalone`, `..._peripheral_connected` signatures unchanged (callers in `central.c` and the behavior stay as they are).

- [ ] **Step 1: Expose the slot connection state**

Create `zmk/app/include/zmk/split/bluetooth/central.h`:

```c
/*
 * Copyright (c) 2026 The ZMK Contributors
 *
 * SPDX-License-Identifier: MIT
 */

#pragma once

#include <stdbool.h>

/* True while the peripheral in slot (a bond index, see zmk_ble_peripheral_addr) has a confirmed
 * connection to this central. */
bool zmk_split_bt_central_peripheral_connected(int slot);
```

In `zmk/app/src/split/bluetooth/central.c` add `#include <zmk/split/bluetooth/central.h>` next to the other `zmk/split/...` includes, and after `confirm_peripheral_slot_conn()` add:

```c
bool zmk_split_bt_central_peripheral_connected(int slot) {
    if (slot < 0 || slot >= ZMK_SPLIT_BLE_PERIPHERAL_COUNT) {
        return false;
    }
    return peripherals[slot].state == PERIPHERAL_SLOT_STATE_CONNECTED;
}
```

- [ ] **Step 2: Rewrite the gate**

Replace the body of `zmk/app/src/split/central_mode_gate.c` from `#define LEFT_SLOT_UNKNOWN 0xFF` down to (but not including) `SETTINGS_STATIC_HANDLER_DEFINE` with:

```c
#define LEFT_SLOT_UNKNOWN 0xFF

/* Let the forwarded split command reach the peripherals before we drop them. */
#define DISCONNECT_DELAY_MS 500

/* RAM only. Standalone from a &split_mode press until the left slot reconnects; a reboot of the
 * dongle resets it and the left-first rule below alone decides. */
static uint8_t mode = ZMK_SPLIT_MODE_DONGLE;
/* Persisted: which peripheral slot is the dynamic-role (left) half. */
static uint8_t left_slot = LEFT_SLOT_UNKNOWN;

static int persist(void) {
    return settings_save_one("split/left_slot", &left_slot, sizeof(left_slot));
}

bool zmk_split_central_mode_gate_allows(const bt_addr_le_t *addr) {
    if (left_slot == LEFT_SLOT_UNKNOWN) {
        /* Never saw a switch: nothing to gate on. */
        return true;
    }

    const bt_addr_le_t *left = zmk_ble_peripheral_addr(left_slot);
    if (left == NULL || bt_addr_le_cmp(left, BT_ADDR_LE_ANY) == 0) {
        /* Slot address unknown (e.g. bonds cleared): do not lock everyone out. */
        return true;
    }
    if (bt_addr_le_cmp(addr, left) == 0) {
        return true;
    }

    /* Left-first: another peripheral is only taken while the left half is with us. In standalone
     * mode the left half never connects to the dongle, so this refuses the right half without
     * the dongle ever having to see the switch. */
    if (mode == ZMK_SPLIT_MODE_STANDALONE) {
        return false;
    }
    return zmk_split_bt_central_peripheral_connected(left_slot);
}

static void disconnect_peripheral(struct bt_conn *conn, void *data) {
    struct bt_conn_info info;

    if (bt_conn_get_info(conn, &info) == 0 && info.role == BT_CONN_ROLE_CENTRAL) {
        bt_conn_disconnect(conn, BT_HCI_ERR_REMOTE_USER_TERM_CONN);
    }
}

static void disconnect_work_cb(struct k_work *work) {
    bt_conn_foreach(BT_CONN_TYPE_LE, disconnect_peripheral, NULL);
}

static K_WORK_DELAYABLE_DEFINE(disconnect_work, disconnect_work_cb);

int zmk_split_central_mode_gate_enter_standalone(uint8_t slot) {
    mode = ZMK_SPLIT_MODE_STANDALONE;
    left_slot = slot;

    /* Runtime state is authoritative for this session; a failed persist only loses the slot for
     * the next boot, which reopens the gate. */
    int err = persist();
    if (err) {
        LOG_ERR("Failed to persist the standalone slot (%d)", err);
    }

    LOG_INF("Peripheral in slot %d goes standalone; releasing peripherals", slot);
    k_work_schedule(&disconnect_work, K_MSEC(DISCONNECT_DELAY_MS));
    return err;
}

void zmk_split_central_mode_gate_peripheral_connected(int slot) {
    if (k_work_delayable_is_pending(&disconnect_work)) {
        /* The standalone half re-advertised to us while we were still dropping links; a
         * reconnect now does not mean it came back. Repeated SM_HOST presses also land here. */
        LOG_DBG("Ignoring peripheral reconnect during the switch to standalone");
        return;
    }

    if (mode == ZMK_SPLIT_MODE_STANDALONE && slot >= 0 && slot == left_slot) {
        mode = ZMK_SPLIT_MODE_DONGLE;
        LOG_INF("Standalone peripheral is back; dongle mode");
    }
}

static int gate_settings_set(const char *name, size_t len, settings_read_cb read_cb,
                             void *cb_arg) {
    const char *next;

    if (settings_name_steq(name, "left_slot", &next) && !next) {
        if (len != sizeof(left_slot)) {
            return -EINVAL;
        }
        int rc = read_cb(cb_arg, &left_slot, sizeof(left_slot));
        if (rc < 0) {
            return rc;
        }
    }
    /* A "mode" key written by older firmware is ignored; the mode is runtime-only now. */

    return 0;
}
```

Add `#include <zmk/split/bluetooth/central.h>` to the include block of `central_mode_gate.c`.

- [ ] **Step 3: Update the header comments**

Replace the three comments in `zmk/app/include/zmk/split/central_mode_gate.h` so the file reads:

```c
/*
 * Copyright (c) 2026 The ZMK Contributors
 *
 * SPDX-License-Identifier: MIT
 */

#pragma once

#include <stdbool.h>
#include <stdint.h>
#include <zephyr/bluetooth/addr.h>

/* True when the central may connect to a peripheral advertising from addr. The dynamic-role
 * (left) half is always allowed; any other peripheral only while the left half is connected to
 * this central and no switch to standalone is in flight ("left-first"). */
bool zmk_split_central_mode_gate_allows(const bt_addr_le_t *addr);

/* The peripheral in slot left_slot asked to become standalone: remember the slot (persisted),
 * mark the session standalone and drop every peripheral. */
int zmk_split_central_mode_gate_enter_standalone(uint8_t left_slot);

/* A peripheral connected into slot; if it is the left half, the session is back in dongle mode. */
void zmk_split_central_mode_gate_peripheral_connected(int slot);
```

- [ ] **Step 4: Build the dongle targets**

```bash
cd /Users/pfilipp/Projects/private/zmk-workspace
just build halcyon_ferris_dongle_dual -p 2>&1 | grep -E "error|warning|FLASH:" ; echo "dongle_dual exit: ${PIPESTATUS[0]}"
just build halcyon_ferris_dongle -p 2>&1 | grep -E "error|warning" ; echo "dongle exit: ${PIPESTATUS[0]}"
nm .build/halcyon_ferris_dongle_dual/zephyr/zephyr.elf | grep -E "zmk_split_bt_central_peripheral_connected|zmk_split_central_mode_gate_allows"
nm .build/halcyon_ferris_dongle/zephyr/zephyr.elf | grep -c zmk_split_central_mode_gate_allows
strings .build/halcyon_ferris_dongle_dual/zephyr/zephyr.elf | grep -c "split/mode"
```
Expected: both exit 0, no errors/warnings. `nm` on dongle_dual lists both symbols; the plain dongle has `0` gate symbols; the `split/mode` string count on dongle_dual is `0` (the gate no longer writes that key — the only other user of `split/mode` is the left half's `role.c`, which is not in the dongle image).

- [ ] **Step 5: Commit (fork)**

```bash
cd zmk && git add app/include/zmk/split/bluetooth/central.h app/src/split/bluetooth/central.c app/include/zmk/split/central_mode_gate.h app/src/split/central_mode_gate.c && git commit -q -m "feat(split): left-first dongle gate, mode kept in RAM only

Accept a non-left peripheral only while the left half is connected, so a
standalone switch the dongle never saw still keeps it off the right half.

Co-Authored-By: Claude Fable 5.1 <noreply@anthropic.com>" && git log --oneline -1 && cd ..
```

---

### Task 4: Push, full build, old-target check, hardware checklist

**Files:**
- Modify: `docs/spec/split-dual-role/hardware-checklist.md`
- Modify: `docs/spec/split-dual-role/design.md` (status line only)

- [ ] **Step 1: Push the fork branch (plain push)**

```bash
cd /Users/pfilipp/Projects/private/zmk-workspace/zmk && git status --short | head && git log --oneline pfilipp/split-dual-role..HEAD && git push pfilipp split-dual-role && cd ..
```
Expected: three new commits listed (Tasks 1–3), push succeeds as a fast-forward. If `git status` shows files you did not touch, do not add them. `west.yml` already points at `split-dual-role`, so no manifest change.

- [ ] **Step 2: Build everything**

```bash
cd /Users/pfilipp/Projects/private/zmk-workspace
just build all -p 2>&1 | grep -E "Building firmware|FLASH:|error|warning: .*(split|chord|gate)" ; echo "exit: ${PIPESTATUS[0]}"
ls firmware/
```
Expected: exit 0; nine artifacts (`splitkb_aurora_sweep_left/right`, `halcyon_ferris_dongle`, `halcyon_ferris_left`, `halcyon_ferris_right`, `halcyon_ferris_left_standalone`, `halcyon_ferris_left_dual`, `halcyon_ferris_right_dual`, `halcyon_ferris_dongle_dual`); no errors; no warnings from the touched files.

- [ ] **Step 3: Old targets unchanged**

```bash
for t in halcyon_ferris_left halcyon_ferris_right halcyon_ferris_dongle halcyon_ferris_left_standalone; do
  echo "== $t"
  grep -E "^CONFIG_ZMK_SPLIT_ROLE_DYNAMIC|^CONFIG_ZMK_SPLIT_CENTRAL_MODE_GATE" .build/$t/zephyr/.config
  nm .build/$t/zephyr/zephyr.elf | grep -cE "mode_chord_listener|zmk_split_role_request_mode|zmk_split_central_mode_gate_allows"
done
```
Expected: no `CONFIG_` lines printed for any old target, and `0` symbols for each.

- [ ] **Step 4: Update the hardware checklist**

In `docs/spec/split-dual-role/hardware-checklist.md`:

Replace row 7 with:

```markdown
| 7 | Dongle unplugged during a switch to standalone, replugged later with the right half asleep; wake the right half alone | Dongle log shows the right refused (left not connected); right half connects to the left; dongle does not type from the right | |
```

Replace row 11 with:

```markdown
| 11 | Dongle off/out of range, left in dongle mode: hold inner left thumb + W for 1.5 s | Left reboots into standalone on profile 1; right follows; Vision Pro connects | |
```

Append rows:

```markdown
| 15 | Dongle off, left in dongle mode: hold inner left thumb + E for 1.5 s | Standalone on profile 2 (Mac) | |
| 16 | Dongle off: hold thumb + W for 1 s and release | Nothing happens | |
| 17 | Dongle off: hold thumb + W, press a third key before 1.5 s | Nothing happens; release all, hold thumb + W again for 1.5 s → switches | |
| 18 | Dongle connected: hold thumb + W for 3 s | Behaves as the keymap's hold (LOWER layer + its W binding); no reboot | |
| 19 | Dongle mode, both halves asleep (30 min): press a right-half key only | Right half does not type until a left-half key is pressed, then both reconnect within ~2 s | |
| 20 | Standalone via chord, then plug the dongle in with the laptop on | Dongle holds no peripheral; typing stays on the standalone host | |
| 21 | After 20: press key 1 (dongle mode) on the left | Left reboots into dongle mode; dongle takes left, then right | |
| 22 | Dongle power-cycled while the left is standalone | Dongle still refuses the right half (left-first rule works without RAM state) | |
```

Change the title line's status in `docs/spec/split-dual-role/design.md` from `Amendment 1 (2026-10-13): offline switch` to `Amendment 1 (2026-10-13, implemented): offline switch`.

- [ ] **Step 5: Commit the workspace**

```bash
git add docs/spec/split-dual-role/hardware-checklist.md docs/spec/split-dual-role/design.md docs/spec/split-dual-role/plan-amendment-1.md
git commit -q -m "docs(spec): split dual-role amendment 1 — offline chord and left-first dongle rule, checklist rows

Co-Authored-By: Claude Fable 5.1 <noreply@anthropic.com>"
git log --oneline -3
```

- [ ] **Step 6: Report**

State plainly in the final report: all nine targets build; the old four Halcyon and two Sweep targets contain none of the new symbols; no unit tests ran (native_sim not available on this host); the hardware checklist rows 7, 11, 15–22 are pending the user's run. List the three fork commit hashes and the two workspace commit hashes.

---

## Self-review notes

- Spec coverage: chord component → Task 2; shared entry point → Task 1; left-first gate, RAM-only mode, left_slot persistence → Task 3; keymap node with `LH0 LT3`/`LH0 LT2` → Task 2 step 4; checklist → Task 4. The spec line "`SM_DONGLE` is accepted but pointless" is honored by `chord_work_cb`'s "requests the current mode" check.
- Type consistency: `zmk_split_role_request_mode(enum zmk_split_mode, bool, uint8_t)` declared in Task 1, used in Task 1 (behavior) and Task 2 (`chord_work_cb`). `zmk_split_bt_central_peripheral_connected(int)` declared and used in Task 3 only.
- Review Focus items 1, 2, 5 are exercised by checklist rows 17, 18 and the `chord_work_cb`/`guards_block` code; items 3, 4 by rows 19 and 22.
- Known gap carried from the spec: a dongle that never processed a `&split_mode` press has no `left_slot` and stays ungated. The user's dongle already has one (the online switch works today).
