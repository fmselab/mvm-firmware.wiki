Welcome to the mvm-firmware wiki!

"event" key: must be there, and point to one of te parsed log events.
These are event that are *currently* detected (this list will most likely change):

## qtl_timelines

sensors reading PS1 ... directly
o2_concentration

some env quantities like:
env_pressure


## command_timeline

   command      | The test program sent a command on the serial line.
                | The event attributes vary: 't_command' contains
                | the set or get command, 't_failed' is false if the
                | command succeeded, 't_set' is true for a 'set' command,
                | otherwise, one or more of these attributes will be
                |Â define dand contain the 'get' command results
                | (many of them will be defined for a 'get all'):
                | g_ppatient, g_flux, g_o2, g_bpm, g_tidal, g_peep
                | g_batterypowered, g_batterycharge, g_ppeak
                | g_tv_insp g_tv_esp g_currentvm g_flow g_ptarget
                | g_psupport g_run


 valves_closed  | the test program detected a condition when both valves
                | are closed

 valves_ok      | the 'valves_closed' condition was cleared

 out_valve      | output valve state change

 breathe        | 'breathe' bit ('breethe' in the FW) GPIO bit. I don't
                | know what this does to the input valve, if anything

 buzzer         | 'buzzer' GPIO bit state change

 alarm_led      | Alarm LED state change

 alarm_relay    | Alarm relay state change

 pv1            | New input valve change

 ps0            | 'loop' pressure sensor was read

 ps1            | 'patient' pressure sensor was read

 ps2            | 'venturi' differential pressure was read

All events contain, if found in the log, three timestamps:
t_abs or 'abstime': Absolute time from Unix epoch
t_ms or 'ms' : Milliseconds since test start - master time
t_tick       : State machine ticks since test start

GPIO bit events contain a t_value (a.k.a. "value") attribute, while
t_pressure ("pressure") and t_temperature ("temperature") values are
present where appropriate. The 'pv1' event value is stored in t_pv1 (or "pv1").

## oracle_checks

"before" and "after": you can have one of these only (just "before" will select the last event before the timestamp, just "after" will select the
first event after the timestamp), or both (in that case you will get the
first event in the required interval), or  none (you'll get the first
event in the log.

If you add a "min": "attribute_name" or "max": "attribute_name"
you will select the event in the requested time interval where the
value of "attribute_name" is either lowest or hightest. (Say, find the
highest reading of PS1 ever: { "event": "ps1", "max": "t_pressure" }).

If you add a "never" : true, the test fails if the given event is found
in the log.

Once -one- event is selected with the above criteria, multiple
checks can be done on the values of its attributes.
Each object in 'reqs' should contain at least "attr": "attribute_name"
(the attribute to check - test will fail if it doesn't exist),
then either:

  "eq": value - test for equality.
  If "tolerance" : value is added (optional) the test will be for
                  attribute_name == value ± tolerance.

  "ge"/"le": value: greather or equal/less or equal to value

  "andon": bitmask. (value & bitmask) is nonzero (can be used to test the
                    alarm/warning bits).

  "andoff": bitmask. (value & bitmask) is zero.

