# Structure of the (JSON|YAML) scenario description file.

## General, common attributes.
These can, and in some cases should, be defined at the top level of the configuration object:
<table>
<tr><td><b>Conf attribute name</b></td><td><b>Default value</b><td><b>Description</b></td></tr>
<tr><td><code>scenario_id</code></td><td>Empty string. (Scenario verification will fail if missing).</td><td>ID of the scenario from the unit test document. E.g. <b><code>NBC_001</code></b></td></tr>
<tr><td><code>scenario_descr</code></td><td>Empty string.</td><td>Brief text describing the scenario. Possibly the same as in the unit test document.</td></tr>
<tr><td><code>scenario_ref_req</code></td><td>Empty string.</td><td>Covered requirements from the Software Requirement Specification document (e.g. <code>PCV.1, PCV.2</code>).</td></tr>
<tr><td><code>SerialTTY</code></td><td>No default - must be specified.</td><td>File where the main Serial/UART I/O of the code will be redirected. Can be a TTY, a pseudo terminal, or a regular file (e.g. <code>scenario_nbc_001.out</code>).</td></tr>
<tr><td><code>serial_port_timeout</code></td><td>Zero (= don't wait if no data is available)</td><td>Poll timeout (in milliseconds) that will be spent (on POSIX systems) waiting for serial line activity.</td></tr>
<tr><td><code>LogFile</code></td><td>Empty string. (File will not be written).</td><td>File where extra, out-of-band messages will be written (e.g. <code>scenario_nbc_001.log</code>,</td></tr>
<tr><td><code>debug_level</code></td><td>Zero (no debug messages - clean TTY communication with the GUI)</td><td>Verbosity level of the firmware debug logging (sent to the UART/TTY). Should be 4 or 5 for automated scenario testing.</td></tr>
<tr><td><code>ms_scale_factor</code></td><td>1. (Execution in real time)</td><td>Scale factor for the master real-time clock to accelerate automatic tests.</td></tr>
<tr><td><code>us_wait_per_tick</code></td><td>1000.</td><td>OS wait between state-machine ticks (in microseconds - minimum value). Will be scaled by <code>ms_scale_factor</code>.</td></tr>
<tr><td><code>end_ms</code></td><td>No default (will stop after 1000000 ticks).</td><td>Duration of the test in (scaled) milliseconds.</td></tr>
<tr><td><code>end_tick</code></td><td>1000000. (One million).</td><td>Duration of the test in state machine clock ticks. The test will stop when either <code>end_ms</code> or <code>end_tick</code> is reached, whichever comes first. <code>end_tick</code> prevents debugger runs from stopping too early.</td></tr>
<tr><td><code>start_tick</code></td><td>Zero.</td><td>Optional: set in case the state machine tick count should not start from zero.</td>
<tr><td><code>initial_battery_charge</code></td><td>100 &perc;.</td><td>Battery charge status at the start of the simulation (as percentage, 0.0-100.0).</td></tr>
<tr><td><code>PV1_init</code></td><td>Zero (valve closed).</td><td>State of the input valve at start of simulation. 0 is closed, 65535 is fully open.</td></tr>
<tr><td><code>GPIO_init</code></td><td>Zero (all bits are off).</td><td>Bitmask of the GPIO register at the start of simulation. Bit definition is (MSB to LSB): |ALARM_RELAY|ALARM_LED|BUZZER|OUT_VALVE|BREATHE|.</td></tr>
<tr><td><code>venturi_flow_at_1_psi_drop</code></td><td>33.7</td><td>Simplified linear calibration of the Venturi tube. This is fed into the 'Custom' calibration used in the firmware and used to generate the readings. This represents the first-order approximation of the flow in liters/minute that generates a 1 PSI drop across the tube.</td></tr>
<tr><td><code>o2_sensor_calib_q</code></td><td>0.00452689</td><td>Angular coefficient (sic) of the O<sup>2</sup> sensor linear calibration.</td></tr>
<tr><td><code>o2_sensor_calib_m</code></td><td>-1.63</td><td>Intercept (sic) of the O<sup>2</sup> sensor linear calibration.</td></tr>
<tr><td><code>PI[1-3]_prom</code></td><td>Datasheet reference values: 0xbac0, 0x8e32, 0x9a31, 0x9dc9, 0x7353, 0x749e, 0x559d, CRC.</td><td>Array of values containing the factory calibration of the TE MS5525DSO devices.</td></tr>
</table>

The operation of the MVM firmware will quickly stop, and alarms will be generated, if the values of external sensor fall out of acceptable and self-consistent ranges. To facilitate the establishment of "normal operation" conditions, (over which anomalies and failures can be triggered or superimposed) and also the simulation of adverse environmental conditions (temperature shifts affecting the sensor interval corrections, environmental pressure shifts, overheating, etc.) that may turn useful for regression testing, an <i>extremely crude and
simplified</i>, finite-difference model of the pressure and flow conditions inside and around the device was added (the 'pflow' model). These are the current global config parameters that affect the 'pflow' model:    
<table>
<tr><td><b>Conf attribute name</b></td><td><b>Default value</b></td><td><b>Description</b></td></tr>
<tr><td><code>peep_setting</code></td><td>8 cmH<sub>2</sub>O.</td><td>Setting of the outlet PEEP valve.</td></tr>
<tr><td><code>overpressure_valve_setting</code></td><td>80 cmH<sub>2</sub>O.</td><td>Intervention threshold of the overpressure valve.</td></tr>
<tr><td><code>pflow_capacity</code></td><td>3 liters (for no researched reason - may change).</td><td>Total base volume of the fluid system - including the patient lungs but exclusing their expansion capacity.</td></tr>
<tr><td><code>pflow_lung_k</code></td><td>1/50 (for no researched reason - may change).</td><td>Linear elastic constant for the forced patient lung expansion (not used if <code>patient_capacity</code> is set generate autonomous breathing, see below).</td></tr>
<tr><td><code>pflow_lung_max_capacity</code></td><td>0.6 liters.</td><td>Maximum additional volume or the forced patient lung expansion (not used if <code>patient_capacity</code> is set generate autonomous breathing, see below).</td></tr>
<tr><td><code>pflow_in_valve_resistance</code></td><td>0.6 cmH<sub>2</sub>O/gas moles - (empirical value - may change)</td><td>Transmission line resistance at the input valve.</td></tr>
<tr><td><code>pflow_out_valve_resistance</code></td><td>0.003 cmH<sub>2</sub>O/gas moles - (empirical value - may change)</td><td>Transmission line resistance at the output valves (including relief and overpressure).</td></tr>
<tr><td><code>pflow_mouth_resistance</code></td><td>1. cmH<sub>2</sub>O/gas moles - (empirical value - may change)</td><td>Transmission line resistance at the patient mask.</td></tr>
</table>

## qtl_timelines
This section of the config file describes a list of stimuli/waveforms that generate the state of all external sensors for a given scenario (either successful operation or failure). The <code>qtl_timelines</code> is an array of hashes. Each hash <i>must</i> contain a <code>name</code> key, and a few more keys that determine the value and time variation of the named quantity. A list of possible <code>name</code> keys is found in the following table. The complete and authoritative list of supported keys is found in the code (look for any usage of the <code>FW_TEST_qtl_double</code> global object) - this page will be updated on a best effort basis.

When <i>&lt;I2C device name&gt;</i> appears in the following table, this can be replaced by the name of one of these configured devices:
<table>
<tr><td><i>&lt;I2C&nbsp;device&nbsp;name&gt;</i></td><td>Device description</td></tr>
<tr><td>PI1</td><td>Pressure transducer (TE Conn. MS5525DSO) for the patient-side Venturi flow-meter.</td></tr>
<tr><td>PI2</td><td>Transducer (TE Conn. MS5525DSO) for the patient-side pressure sensor.</td></tr>
<tr><td>PI3</td><td>Transducer (TE Conn. MS5525DSO) for main ventilation loop pressure sensor.</td></tr>
<tr><td>MUX0</td><td>I2C Multiplexer (TI TCA9548A or equivalent).</td></tr>
<tr><td>FLOW1</td><td>Sensirion SFM3019 flow sensor.</td></tr>
<tr><td>ADC0</td><td>TI ADS1115 ADC (O<sup>2</sup> concentration and supply voltage readings).</td></tr>
<tr><td>SUPER</td><td>Supervisor chip (if any).</td></tr>
</table>

When <i>&lt;GPIO register&gt;</i> appears in the following table, it can be replaced by the name of one of these
configured registers:
<table>
<tr><td><i>&lt;GPIO&nbsp;register&gt;</i></td><td>register description</td></tr>
<tr><td>PV1</td><td>Input valve opening. 16-bit unsigned integer. 0 is <i>closed</i>, 65535 is </i>fully open</i>.</td></tr>
<tr><td>BREATHE</td><td>Signal sent to the supervisor when the input valve is opened or closed. Its usage is unknown. May go away with the supervisor.</td></tr>
<tr><td>OUT_VALVE</td><td>Open/close state for the output valve. <code>true/1</code> is <i>closed</i> and <code>false/0</code> is <i>open</i>.</td></tr>
<tr><td>BUZZER</td><td>Activates the warning buzzer when non-zero.</td></tr>
<tr><td>ALARM_LED</td><td>Activates the (red ?) error LED when non-zero.</td></tr>
<tr><td>ALARM_RELAY</td><td>Energizes the warning relay for the hospital alert system when non-zero.</td></tr>
</table>

<table>
<tr><td><b>Key (<code>name</code> attribute)</b></td><td><b>Meaning</b></td></tr>
<tr><td><code>env_temperature</code></td><td></td></tr>
<tr><td><code>env_pressure</code></td><td></td></tr>
<tr><td><code>input_line_pressure</code></td><td></td></tr>
<tr><td><code>supervisor_pin</code></td><td></td></tr>
<tr><td><code>o2_concentration</code></td><td></td></tr>
<tr><td><code>patient_capacity</code></td><td></td></tr>
<tr><td><code>wall_power</code></td><td></td></tr>
<tr><td><code>charge_current</code></td><td></td></tr>
<tr><td><code>discharge_current</code></td><td></td></tr>
<tr><td><code>voltage_ref</code></td><td></td></tr>
<tr><td><code>voltage_12v</code></td><td></td></tr>
<tr><td><code>voltage_5v</code></td><td></td></tr>
<tr><td><code><i>&lt;I2C device name&gt;</i>_temperature</code></td><td></td></tr>
<tr><td><code><i>&lt;I2C device name&gt;</i>_enable</code></td><td></td></tr>
<tr><td><code><i>&lt;I2C device name&gt;</i>_override</code></td><td></td></tr>
<tr><td><code>in_flow_enable</code></td><td></td></tr>
<tr><td><code>in_flow_override</code></td><td></td></tr>
<tr><td><code>venturi_flow_enable</code></td><td></td></tr>
<tr><td><code>venturi_flow_override</code></td><td></td></tr>
<tr><td><code><i>&lt;GPIO register&gt;</i>_enable</code></td><td></td></tr>
<tr><td><code><i>&lt;GPIO register&gt;</i>_override</code></td><td></td></tr>
<tr><td><code></code></td><td></td></tr>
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

