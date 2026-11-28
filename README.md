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
<b>Window_open_and_Heating_Protection.yaml (deprecated)</b>

    Turns off thermostat(s) when a window is opened or tilted and restores their
    previous settings once the window is fully closed again. Optionally sends a
    notification if the window stays open while it is cold outside.


<br>
<b>Window_open_and_Heating_Protection_v12.yaml</b>

    Turns off thermostat(s) when a window is opened or tilted and restores their
    previous settings once the window is fully closed again. Optional delays
    avoid reacting to short airing. If the window stays open while it is cold
    outside, a notification is sent, followed by repeat reminders with action
    buttons (turn heating back on / snooze). Notifications are dismissed when
    the window closes.

