# Structure of the (JSON|YAML) scenario description file.

## General, common attributes.

<table>
<tr><td><code>scenario_id</code></td><td>ID of the scenario from the unit test document. E.g. <b><code>NBC_001</code></b></td></tr>
<tr><td><code>scenario_descr</code></td><td>Brief text describing the scenario. Possibly the same as in the unit test document.</td></tr>
<tr><td><code>scenario_ref_req</code></td><td>Covered requirements from the Software Requirement Specification document (e.g. <code>PCV.1, PCV.2</code>).</td></tr>
<tr><td><code>SerialTTY</code></td><td>File where the main Serial/UART I/O of the code will be redirected. Can be a TTY, a pseudo terminal, or a regular file (e.g. <code>scenario_nbc_001.out</code>).</td></tr>
<tr><td><code>LogFile</code></td><td>File where extra, out-of-band messages will be written (e.g. <code>scenario_nbc_001.log</code>,</td></tr>
<tr><td><code>debug_level</code></td><td>Verbosity level of the firmware debug logging (sent to the UART/TTY). Should be 4 or 5 for automated testing.</td></tr>
<tr><td><code>ms_scale_factor</code></td><td>Scale factor for the master real-time clock to accelerate automatic tests.</td></tr>
<tr><td><code>us_wait_per_tick</code></td><td>OS wait between state-machine ticks (in microseconds - minimum value).</td></tr>
<tr><td><code>end_ms</code></td><td>Duration of the test in (scaled) milliseconds.</td></tr>
<tr><td><code>end_tick</code></td><td>Duration of the test in state machine clock ticks. The test will stop when either <code>end_ms</code> or <code>end_tick</code> is reached, whichever comes first. <code>end_tick</code> prevents debugger runs from stopping too early.</td></tr>
<tr><td><code>initial_battery_charge</code></td><td>Battery charge status at the start of the simulation (as percentage, 0.0-100.0).</td></tr>
</table>

## qtl_timelines
This section describes a list of stimuli/waveforms that generate the state of all external sensors for a
given successful operation or failure scenario. The complete and authoritative list of supported keys is found in the code. This page will be updated on a best effort basis.

<table>
<tr><td><b>Key (<code>name</code> attribute)</b></td><td><b>Meaning</b></td></tr>
</table>

## command_timeline

## oracle_checks
This last blob describes a collection of automated tests to be performed on the resulting log files.



* <code>event</code> key: must be there, and point to one of the parsed log events.
  These are the events that are <i>currently</i> detected (this list will most likely change):
  <table>
  <tr><td><b><code>command</code></b></td>
      <td>The test program sent a command on the serial line.
          The event attributes vary:
          <ul>
          <li><code>t_command</code> contains the set or get command that was sent.</li>
          <li><code>t_failed</code> is false if the command succeeded.</li>
          <li><code>t_set</code> is <code>true</code> for a <code>set</code> command,
              <code>false</code> otherwise.</li>
          <li>A <code>get</code> command event will contain 
              one or more of these attributes as appropriate
              (many of them will be defined for a <code>get all</code>):
              <code>g_ppatient, g_flux, g_o2, g_bpm, g_tidal, g_peep,
                    g_batterypowered, g_batterycharge, g_ppeak,
                    g_tv_insp, g_tv_esp, g_currentvm, g_flow, g_ptarget,
                    g_psupport, g_run.</code></li>
          </ul>
   </td></tr>
   <tr><td><b><code>valves_closed</code></b></td>
       <td>The test program detected a condition when both inlet and outlet valves are closed.</td></tr>
   <tr><td><b><code>valves_ok</code></b></td>
       <td>The 'valves_closed' condition above was cleared.</td></tr>
  <tr><td><b><code>out_valve</code></b></td>
       <td>Output valve state change. See <code>value</code> attribute.</td></tr>
  <tr><td><b><code>breathe</code></b></td>
       <td>'breathe' bit (misspelled as 'breethe' in the FW) GPIO bit. Used to set some state
           in the supervisor at the same time as the inlet valve opening/closing.</td></tr>
  <tr><td><b><code>buzzer</code></b></td>
      <td>'buzzer' GPIO bit state change. See <code>value</code> attribute.</td></tr>
  <tr><td><b><code>alarm_led</code></b></td>
      <td>Alarm LED state change. See <code>value</code> attribute.</td></tr>
  <tr><td><b><code>alarm_relay</code></b></td>
      <td>Alarm relay state change. See <code>value</code> attribute.</td></tr>
  <tr><td><b><code>pv1</code></b></td>
      <td>Input valve opening change. See <code>pv1</code> attribute.</td></tr>
  <tr><td><b><code>pi3</code></b></td>
      <td>The 'loop' pressure sensor was read. See <code>pressure</code> attribute.</td></tr>
  <tr><td><b><code>pi2</code></b></td>
      <td>The 'patient' pressure sensor was read. See <code>pressure</code> attribute.</td></tr>
  <tr><td><b><code>pi1</code></b></td>
      <td>The 'Venturi' differential pressure was read. See <code>pressure</code> attribute.</td></tr>
</table>
All events contain, if found in the log, three timestamps:
<table>
<tr><td><code>t_abs</code>, also <code>abstime</code></td><td>Absolute time from Unix epoch, with milliseconds decimals.</td></tr>
<tr><td><code>t_ms</code>, also <code>ms</code></td><td>Milliseconds since test start - master time.</td></tr>
<tr><td><code>t_tick</code></td><td>State machine ticks since test start.</td></tr>
</table>

GPIO bit events contain a t_value (a.k.a. "value") attribute, while
t_pressure ("pressure") and t_temperature ("temperature") values are
present where appropriate. The 'pv1' event value is stored in t_pv1 (or "pv1").


* time specification: "before" and "after": you can have one of these only (just "before" will select the last event before the timestamp, just "after" will select the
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

