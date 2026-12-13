# hass_blueprints
Home Assistant blueprints

<br>
<b>3d_printer_print_job_notifications.yaml</b>

    Sends a mobile notification when a print job starts (with a camera snapshot),
    when it finishes (with the print duration), and when it ends abnormally
    (error, stopped, cancelled, ...). All notifications share one tag/group so
    each new one replaces the previous one. Originally built for the Prusa
    CORE One, but works with any printer exposing a status sensor.

    
<br>
<b>appliance_status_en.yaml</b>

    Monitors the power draw of a smart plug/sensor and sets an input_select
    to "aus" (off), "ein" (running) or "done". Works for washing machines,
    dryers, dishwashers, etc. Optionally adds built-in mobile notifications
    (several devices, message presets), your own custom actions, run-time
    statistics, a plausibility check and a reminder in case the laundry is
    forgotten.

    
<br>
<b>avm_thermostats_temperature_schedule.yaml</b>

    Sets one or more AVM FRITZ!DECT thermostats (FRITZ!Box integration) to
    different target temperatures at up to four times per day. Each time slot
    has its own weekdays, e.g. 06:00 on workdays and 08:00 on weekends.

    Enable only the time slots you need. Slot 1 is on by default
    (06:00 → 21 °C); slots 2–4 are off.
    

<br>
<b>calendar_heating.yaml</b>

    Turns on heating when a calendar event starts, with an optional time
    offset (e.g. 30 minutes before). Heating is only turned on if all
    selected windows are closed and (optionally) someone is home. Can turn
    the heating off again after the event, and send notifications - with
    action buttons for the Home Assistant Companion app.


<br>
<b>doorbird_two_button_ring_snapshot_to_phone.yaml</b>

    Fires when either ring button of a DoorBird intercom is pressed, saves a
    camera snapshot, and sends it to one or more phones via the Home Assistant
    Companion app. Every button has its own notification settings (target
    phones, title, message, tap action, urgency, Android channel and an
    optional "Open door" action button).


    Features: per-button cooldown, fallback camera if the main camera is
    unavailable, and the notification is still delivered if the snapshot
    fails.


    Requires the core DoorBird integration (event entities, HA 2024.x or newer).
    Snapshots are written to /config/www/doorbird/ and served via /local/doorbird/.
    Create the /config/www folder once (and restart HA) if it does not exist yet.
    Every ring creates a new, timestamped JPEG there; delete old ones from time
    to time.


<br>
<b>Heating - Home Office detection via PC power.yaml</b>

    Detects that a PC is in use (power draw stays above a threshold) and
    raises the target temperature of one or more climate entities, but only
    within a time window and only if the room's current setpoint is below a
    limit.


<br>
<b>Motion-activated light++_v0.8.yaml</b>

    Turns on light(s) when any of the selected motion or presence sensors
    detects something and turns them off again once ALL selected sensors have
    reported nothing for a configurable time. Motion sensors, presence
    (mmWave) sensors and occupancy sensors can be mixed freely.

    Features: optional darkness condition (lux sensor or sun), optional
    pre-off warning (dims the light before switching it off), optional time
    window, optional "skip if light is already on", manual-off detection (if
    someone switches the light off by hand while there is still motion or
    presence, it stays off until the sensors have cleared), and a cool-down
    after the light has been turned off.


<br>
<b>Window_open_and_Heating_Protection_v12.yaml</b>

    Turns off thermostat(s) when a window is opened or tilted and restores their
    previous settings once the window is fully closed again. Optional delays
    avoid reacting to short airing. If the window stays open while it is cold
    outside, a notification is sent, followed by repeat reminders with action
    buttons (turn heating back on / snooze). Notifications are dismissed when
    the window closes.

