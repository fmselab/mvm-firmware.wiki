# Structure of the (JSON|YAML) scenario description file.

## General, common attributes.
These can, and in some cases should, be defined at the top level of the configuration object:
<table>
<tr><td><b>Conf attribute name</b></td><td><b>Default value</b><td><b>Description</b></td></tr>
<tr><td><code>include</code></td><td>No default.</td><td>Assign to a filename to include all definitions from another YAML/JSON file. Definitions from the included file will have lower precedence than the ones in the local file.</td></tr>  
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
<tr><td><code>end_tick</code></td><td>1000000. (One million).</td><td>Duration of the test in state machine clock ticks. The test will stop when either <code>end_ms</code> or <code>end_tick</code> is reached, whichever comes first. Using only <code>end_tick</code> prevents debugger runs from stopping too early.</td></tr>
<tr><td><code>start_tick</code></td><td>Zero.</td><td>Optional: set in case the state machine tick count should not start from zero.</td>
<tr><td><code>initial_battery_charge</code></td><td>100 &perc;.</td><td>Battery charge status at the start of the simulation (as percentage, 0.0-100.0).</td></tr>
<tr><td><code>PV1_init</code></td><td>Zero (valve closed).</td><td>State of the input valve at start of simulation. 0 is closed, 65535 is fully open.</td></tr>
<tr><td><code>GPIO_init</code></td><td>Zero (all bits are off).</td><td>Bitmask of the GPIO register at the start of simulation. Bit definition is (MSB to LSB): |ALARM_RELAY|ALARM_LED| |BUZZER|OUT_VALVE|BREATHE|.</td></tr>
<tr><td><code>venturi_flow_at _1_psi_drop</code></td><td>33.7</td><td>Simplified linear calibration of the Venturi tube. This is fed into the 'Custom' calibration used in the firmware and used to generate the readings. This represents the first-order approximation of the flow in liters/minute that generates a 1 PSI drop across the tube.</td></tr>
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
This section of the config file describes a list of stimuli/waveforms that generate the state of all external sensors for a given scenario (either successful operation or failure). The <code>qtl_timelines</code> is an array of hashes. Each hash <i>must</i> contain a <code>name</code> key (or an <code>include</code> key - in that case the <code>qtl_timelines</code> definitions in another YAML/JSON file will be included), and a few more keys that determine the value and time variation of the named quantity (see below). A list of possible <code>name</code> keys is found in the following table. The complete and authoritative list of supported keys is found in the code (look for any usage of the <code>FW_TEST_qtl_double</code> global object) - this page will be updated on a best effort basis.

When <i>&lt;I<sup>2</sup>C&nbsp;device&nbsp;name&gt;</i> appears in the following table, this can be replaced by the name of one of these configured devices:
<table>
<tr><td><i>&lt;I<sup>2</sup>C&nbsp;device&nbsp;name&gt;</i></td><td>Device description</td></tr>
<tr><td>PI1</td><td>Pressure transducer (TE Conn. MS5525DSO) for the patient-side Venturi flow-meter.</td></tr>
<tr><td>PI2</td><td>Transducer (TE Conn. MS5525DSO) for the patient-side pressure sensor.</td></tr>
<tr><td>PI3</td><td>Transducer (TE Conn. MS5525DSO) for main ventilation loop pressure sensor.</td></tr>
<tr><td>MUX0</td><td>I<sup>2</sup>C Multiplexer (TI TCA9548A or equivalent).</td></tr>
<tr><td>FLOW1</td><td>Sensirion SFM3019 flow sensor.</td></tr>
<tr><td>ADC0</td><td>TI ADS1115 ADC (O<sup>2</sup> concentration and supply voltage readings).</td></tr>
<tr><td>SUPER</td><td>Supervisor chip (if any).</td></tr>
</table>

When <i>&lt;GPIO&nbsp;register&gt;</i> appears in the following table, it can be replaced by the name of one of these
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

Note: all values are currently interpreted as double-precision floats (template for other types can be
instantiated but it wasn't deemed worth for this case). 
<table>
<tr><td><b>Key (<code>name</code> attribute)</b></td><td><b>Meaning</b></td></tr>
<tr><td><code>env_temperature</code></td><td>Environment temperature, expressed in degrees Celsius. Will also be used when no more-specific temperatures are provided for I<sup>2</sup>C devices, see below.</td></tr>
<tr><td><code>env_pressure</code></td><td>Environment pressure, expressed in cmH<sub>2</sub>O (standard pressure at sea level is 1034 cmH<sub>2</sub>O).</td></tr>
<tr><td><code>input_line_pressure</code></td><td>Pressure of the input gas line, expressed in cmH<sub>2</sub>O. Note: an alarm is triggered if this value falls below 3000.</td></tr>
<tr><td><code>supervisor_pin</code></td><td>Input line pressure as read by the supervisor. Defaults to <code>input_line_pressure</code> if it's not specified.</td></tr>
<tr><td><code>o2_concentration</code></td><td>O<sub>2</sub> concentration, expressed in percentage (0-100).</td></tr>
<tr><td><code>patient_capacity</code></td><td>Volume of the patient lungs at a given time, expressed in liters. Used to simulate patient forced breathing.</td></tr>
<tr><td><code>wall_power</code></td><td>Numeric value interpreted as a boolean. When non-zero the wall power supply is present.</td></tr>
<tr><td><code>charge_current</code></td><td>Battery charge current when wall power is on (non-physical: percentage of charge per second).</td></tr>
<tr><td><code>discharge_current</code></td><td>Battery discharge current when wall power is off (non-physical: percentage of discharge per second).</td></tr>
<tr><td><code>voltage_ref</code></td><td>Actual value of the 2.5 V voltage reference used to measure the other supply voltages. Note: alarms will be triggered if this fluctuates too much.</td></tr>
<tr><td><code>voltage_12v</code></td><td>Actual voltage on the 12V supply rail.</td></tr>
<tr><td><code>voltage_5v</code></td><td>Actual voltage on the 5V supply rail.</td></tr>
<tr><td><code><i>&lt;I<sup>2</sup>C&nbsp;device&nbsp;name&gt;</i>_temperature</code></td><td>Local temperature (C) at the given I<sup>2</sup>C device. <code>env_temperature</code> will be used if this value is missing.</td></tr>
<tr><td><code><i>&lt;I<sup>2</sup>C&nbsp;device&nbsp;name&gt;</i>_enable</code></td><td>Value interpreted as a boolean. When defined and zero, the selected I<sup>2</sup>C device will stop responding/disappear/"break".</td></tr>
<tr><td><code><i>&lt;I<sup>2</sup>C&nbsp;device&nbsp;name&gt;</i>_override</code></td><td>Force a pressure reading (in cmH<sub>2</sub>O) for the given I<sup>2</sup>C <i>pressure sensor</i> (undefined for other devices). This allows to specify values outside the 'pflow' model (see above).</td></tr>
<tr><td><code>in_flow_enable</code></td><td>Value interpreted as a boolean. When defined and zero, the input gas flow meter will stop responding/disappear/"break".</td></tr>
<tr><td><code>in_flow_override</code></td><td>Force a flow reading (in liters/minute) for the input flow meter. This allows to specify flow values outside the 'pflow' model (see above).</td></tr>
<tr><td><code>venturi_flow_enable</code></td><td>Value interpreted as a boolean. When defined and zero, the venturi gas flow meter will stop responding/disappear/"break", with similar effects as <code>PI1_enable</code>.</td></tr>
<tr><td><code>venturi_flow_override</code></td><td>Force a flow reading (in liters/minute) for the Venturi flow meter on the patient mask. This allows to specify flow values outside the 'pflow' model (see above).</td></tr>
<tr><td><code><i>&lt;GPIO&nbsp;register&gt;</i>_enable</code></td><td>Value interpreted as a boolean. When defined and zero, changing the specified GPIO register will have no effect.</td></tr>
<tr><td><code><i>&lt;GPIO&nbsp;register&gt;</i>_override</code></td><td>Force definition of the given GPIO register (LED pulled on, output valve stuck open or close, etc.).</td></tr>
</table>

### qtl timeline waveform definition.
1. <b>Depth.</b> All waveforms can be specified in "layers" of different <code>depth</code>. <i>Lower</i>
   depth definitions 
   will take precedence, in their range of time validity, over higher depth definitions for the same 
   <code>name</code>.
2. <b>Time range.</b> All waveforms require a <code>start</code> attribute. This determines when (in 
   milliseconds since the beginning of the test) the waveform starts being valid. <code>end</code> is the
   end of validity, always in milliseconds. If a constant <code>value</code> is supplied (see below), 
   <code>end</code>==<code>start</code> means that the constant value is valid forever.
3. <b>Repetition.</b> When the <code>repeat</code> attribute is assigned a boolean true value, the waveform
   id repeated forever. If, in addition to <code>repeat</code>, two timestamps (in milliseconds from
   simulation starts) are supplied in <code>repeat_start</code> and <code>repeat_end</code>, the waveform
   will repeat itself and be valid in the [repeat_start, repeat_end] interval.
4. <b>Value assignment.</b>
   * The <code>value</code> attribute assigns a constant value to the given <code>name</code>.
   * The <code>values</code> attribute assigns to <code>name</code> an array of values (one value per 
     millisecond starting at <code>start</code> - <code>end</code> will be ignored).
   * If a mathematical expression is assigned to <code>expr</code>, the resulting values will be assigned
     to <code>name</code> between <code>start</code> and <code>end</code>. Values are tabulated and filled into
     a constant vector when the config is first loaded. 't' in the expression will evaluate to the current 
     milliseconds master clock, since the start of the simulation. The math expression is interpreted via
     the [Exprtk](https://github.com/ArashPartow/exprtk) library. This includes _many_ math and logical
     operators - see the Github page for extensive documentation. If another <code>name</code> is referred
     to in <code>expr</code> references will be recursively resolved when the config is loaded. Note that
     other referenced named waveforms have to be defined in the time range where the waveform is defined:
     NaN will be returned otherwise.
   * When the <code>compose</code> attribute is present it is interpreted as an array of names pointing
     to other (defined) named waveforms. The current waveform will be composed as a concatenation in time
     of the listed waveforms, each taken between their <code>start</code> and <code>end</code> limits,
     regardless of any configured repetition. The composed waveform will start at <code>start</code> time,
     be valid for the length of the composed waveforms (<code>end</code> is ignored), and can be repeated
     if desired.

### Examples:
1. Constant values.<br />
   Wall power is always connected, except from second 3 to 8 when it's off (lower <code>depth</code> takes precedence):
<pre>
  { "depth": 90, "name": "wall_power",
    "start": 3000, "end": 8000,
    "value": 0
  },
  { "depth": 100, "name": "wall_power",
    "start": 0, "end": 0,
    "value": 1
  }
</pre>
2. Expressions.<br />
   Sinusoidal 50 Hz modulation on the 5V supply line:
<pre>
  { "depth": 100, "name": "voltage_5v",
    "start": 0, "end": 20,
    "expr": "5. + 0.1*sin(t/20*2*pi)", "repeat": true
  }
</pre>
3. Composition.<br />
   Tentative respiratory cycle:
<pre>
  { "depth": 100, "name": "breathe_p1",
    "start": 0, "end": 3000,
    "value": 0.1
  },
  { "depth": 100, "name": "breathe_p2",
    "start": 0, "end": 500,
    "expr": "0.1 + ((0.9-0.1)/500.)*t"
  },
  { "depth": 100, "name": "breathe_p3",
    "start": 0, "end": 500,
    "expr": "0.6 + 0.3*exp(-(t/50.))"
  },
  { "depth": 100, "name": "breathe_p4",
    "start": 0, "end": 1000,
    "value": 0.6
  },
  { "depth": 100, "name": "breathe_p5",
    "start": 0, "end": 500,
    "expr": "0.1 + 0.5*exp(-(t/100))"
  },
  { "depth": 100, "name": "patient_capacity",
    "start": 0,
    "compose": [ "breathe_p1", "breathe_p2", "breathe_p3",
                 "breathe_p4", "breathe_p5" ],
    "repeat": true
  }
</pre>
## command_timeline
An array of hashes with just two keys is expected to be found in this config blob. <code>t</code> is the time (expressed in milliseconds since simulation start - master time) when command <code>c</code> is sent to the MVM firmware via the UART/Serial link. Much faster shown than said:  
<pre>
 "command_timeline": [
  { "t": 1000, "c": "set rate 12" },
  { "t": 1010, "c": "set ratio 0.6666666666666666" },
  { "t": 1020, "c": "set ptarget 14.709975" },
  { "t": 1030, "c": "set pcv_trigger_enable 1" },
  { "t": 1040, "c": "set pcv_trigger 4.903325" },
  { "t": 1050, "c": "set assist_trigger 1.0" },
  { "t": 1060, "c": "set assist_flow_min 30.0" }
 ]
</pre>

## oracle_checks
This last blob describes a collection of automated tests to be performed on the resulting log files.

<ul>
<li><b>Event selection.</b> Either the <code>event</code> or the <code>include</code> keys must be present. <code>include</code> will cause the tests in the <code>oracle_checks</code> part of another config file to be read ad run. <code>event</code> must instead point to one of the parsed log event types. The events that are <i>currently</i> detected by the 'oracle' Ruby scripts are as follows (this list will most likely change):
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
                    g_psupport, g_run, g_mode.</code></li>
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
  <tr><td><b><code>flow1</code></b></td>
      <td>Input flow measurement. Value in <code>flow</code> attribute.</td></tr>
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
GPIO bit events contain a <code>t_value</code> (can be accessed as <code>value</code> as well) attribute, while
<code>t_pressure</code> (or <code>pressure</code>) and <code>t_temperature</code> (<code>temperature</code>) values are present where appropriate. The </code>pv1</code> event value is stored (somewhat inconsistently, just to remember it's a different type) in <code>t_pv1</code> (or <code>pv1</code>).
</li>
<li><b>Time specification.</b> Is achieved via the <code>before</code> and <code>after</code> attributes, assigned to the usual master clock values (milliseconds since simulation start). Only one of them can be present (just <code>before</code> will select the last event before the given timestamp, just <code>after</code> will select the first event after the given timestamp). If both are present, the first event in the required interval will be picked. If none are present, the first occurrence of <code>event</code> in the log will be chosen.
</li>
<li><b>Maximum/minimum values.</b> A <code>"min": "attribute_name"</code> or <code>"max": "attribute_name</code>
  will select the event in the requested time interval where the value of <code>attribute_name</code> in the 
  requested <code>event</code> type is either lowest or highest. (Say, find the highest reading of PI2 ever: 
  <code>{ "event": "pi2", "max": "t_pressure" }</code>).
</li>
<li><b>Value selection.</b> A <code>"select"</code> key pointing to an array of hashes can be added. Each array element has to contain a <code>val</code>key pointing to the name of an event attribute, plus one of the following keys: <code>"eq":value</code>, <code>"ne":value</code>, <code>"ge":value</code>, <code>"le":value</code> requesting the value of the named attribute for events in the chosen interval to be respectively equal, not equal, greater or equal or less or equal to <code>value</code>. 
<li><b>Forbidden events.</b> If a <code>"never" : true</code> is added the test fails if the given event is found anywhere in the log.
</li>
<li><b>Validation of attributes.</b> Once one occurrence of the desired <code>event</code> is selected via the above criteria, multiple checks can be done on the values of its attributes by adding an array of hashes under
the <code>reqs</code> key. Each element in <code>reqs</code> should contain at least the <code>attr</code>
key, defined to the name of the attribute to check. The test will fail if the attribute doesn't exist).
Then one of the following validation tests can be made :
<table>
  <tr><td><code>"eq": value</code></td><td>Test for attribute value equality.</td></tr>
  <tr><td><code>"tolerance" : value</code></td><td>(optional). If this attribute is present the test will be for
                  <code>named attribute == value &plusmn; tolerance</code>.</td></tr>
  <tr><td><code>"ge": value</code></td><td>The named attribute value must be greater or equal to <code>value</code>.</td></tr>
  <tr><td><code>"le": value</code></td><td>The named attribute value must be less or equal to <code>value</code>.</td></tr>
  <tr><td><code>"andon": bitmask</code></td><td> <code>(named attribute & bitmask)</code> must be nonzero (can be used to test the alarm/warning bits).
  <tr><td><code>"andoff": bitmask</code></td><td><code>(named attribute & bitmask)</code> must be zero (can be used to test the alarm/warning bits).</td></tr>
</table>
</li>
<li><b>Example:</b><br />
Translation of the following snippet into carbon-based unit language: check that at the 9 second time mark the output valve was open (0/false). Chech that after the first 2 seconds of setup the alarm buzzer was never triggered. Check that the maximum patient pressure reading (PI2) between 2 and 90 seconds was less that 45 cmH<sub>2</sub>O. Last, check that the first input flow measurement 30 seconds into the test run was at 3.5 &plusmn; 0.3 liters/minute.
<pre>
"oracle_checks": [
  { "event": "out_valve", "before": 9000, "reqs":[{ "attr":"value", "eq": 0 }] },
  { "event": "buzzer", "after": 2000, "never":true },
  { "event": "pi2", "after": 2000, "before": 90000, "max": "pressure", "reqs": [{ "attr":"pressure", "le": 45 }]},
  { "event": "flow1", "after": 30000, "reqs": [{ "attr":"flow", "eq": 3.5, "tolerance": 0.3 }]}
 ]
</pre></li>
</ul>