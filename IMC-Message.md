The bottomUpSearch IMC Message has the following structure

<div class="section" id="bottom-up-search-maneuver">
<span id="bottomupsearch"></span><h2>Bottom Up Search Maneuver<a class="headerlink" href="#bottom-up-search-maneuver" title="Permalink to this headline">¶</a></h2>
<p>Bottom Up Search</p>
<ul class="simple">
<li>Abbreviation: BottomUpSearch</li>
<li>Identification Number: 497</li>
<li>Payload Size: 80+  bytes</li>
<li>Message Size: 102+  bytes</li>
</ul>
<table border="1" class="docutils">
<colgroup>
<col width="12%" />
<col width="8%" />
<col width="11%" />
<col width="4%" />
<col width="55%" />
<col width="11%" />
</colgroup>
<thead valign="bottom">
<tr class="row-odd"><th class="head">Name</th>
<th class="head">Abbreviation</th>
<th class="head">Unit</th>
<th class="head">Type</th>
<th class="head">Description</th>
<th class="head">Range</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td>Timeout</td>
<td>timeout</td>
<td><em>s</em></td>
<td>uint16_t</td>
<td>The amount of time the maneuver is allowed to run.</td>
<td>Same as field type</td>
</tr>
<tr class="row-odd"><td>Latitude WGS-84</td>
<td>lat</td>
<td><em>rad</em></td>
<td>fp64_t</td>
<td>WGS-84 Latitude of target waypoint.</td>
<td>min=-1.5707963267948966,
max=1.5707963267948966</td>
</tr>
<tr class="row-even"><td>Longitude WGS-84</td>
<td>lon</td>
<td><em>rad</em></td>
<td>fp64_t</td>
<td>WGS-84 Longitude of target waypoint.</td>
<td>min=-3.141592653589793,
max=3.141592653589793</td>
</tr>
<tr class="row-odd"><td>Z Reference</td>
<td>z</td>
<td><em>m</em></td>
<td>fp32_t</td>
<td>Target reference in the z axis. Use z_units to specify
whether z represents depth, altitude or other.</td>
<td>Same as field type</td>
</tr>
<tr class="row-even"><td>Z Units</td>
<td>z_units</td>
<td><em>Enumerated</em>
(<a class="reference internal" href="Message Format.html#enum-zunits"><span class="std std-ref">Enum Z Units</span></a>)</td>
<td>uint8_t</td>
<td>Units of the z reference.</td>
<td>Same as field type</td>
</tr>
<tr class="row-odd"><td>Speed</td>
<td>speed</td>
<td><em>-</em></td>
<td>fp32_t</td>
<td>Maneuver speed reference.</td>
<td>Same as field type</td>
</tr>
<tr class="row-even"><td>Speed Units</td>
<td>speed_units</td>
<td><em>Enumerated</em>
(<a class="reference internal" href="Message Format.html#enum-speedunits"><span class="std std-ref">Enum Speed Units</span></a>)</td>
<td>uint8_t</td>
<td>Speed units.</td>
<td>Same as field type</td>
</tr>
<tr class="row-odd"><td>Roll</td>
<td>roll</td>
<td><em>rad</em></td>
<td>fp64_t</td>
<td>The phi Euler angle in which the vehicle should set its
attitude. Use ‘-1’ for this field to be
unconsidered. Otherwise the value spans from 0 to 2 Pi.</td>
<td>min=-1,
max=6.283185307179586</td>
</tr>
<tr class="row-even"><td>Pitch</td>
<td>pitch</td>
<td><em>rad</em></td>
<td>fp64_t</td>
<td>The theta Euler angle in which the vehicle should set its
attitude. Use ‘-1’ for this field to be
disconcerted. Otherwise the value spans from 0 to 2 Pi.</td>
<td>min=-1,
max=6.283185307179586</td>
</tr>
<tr class="row-odd"><td>Yaw</td>
<td>yaw</td>
<td><em>rad</em></td>
<td>fp64_t</td>
<td>The psi Euler angle in which the vehicle should set its
attitude. Use ‘-1’ for this field to be considered. Otherwise
the value spans from 0 to 2 Pi.</td>
<td>min=-1,
max=6.283185307179586</td>
</tr>
<tr class="row-even"><td>Desired Pitch</td>
<td>desired_pitch</td>
<td><em>rad</em></td>
<td>fp64_t</td>
<td>The theha Euler angle reference for which the task should
set the pitch control loop while floating to the surface. Use ‘-1’ for this field for no pitch control.
Otherwize the value spans from 0 to 2 Pi.</td>
<td>min=-1,
max=6.283185307179586</td>
</tr>
<tr class="row-odd"><td>Surface Threshold</td>
<td>surface_threshold</td>
<td><em>m</em></td>
<td>fp32_t</td>
<td>The target depth value for which the task is considered complete.</td>
<td>Same as field type</td>
</tr>
<tr class="row-even"><td>Thrust Duration</td>
<td>thrust_duration</td>
<td><em>s</em></td>
<td>uint16_t</td>
<td>The duration for which thrust should be enabled once the vehicle pitch falls below the pitch threshold.</td>
<td>Same as field type</td>
</tr>
<tr class="row-odd"><td>Pitch Threshold</td>
<td>pitch_threshold</td>
<td><em>rad</em></td>
<td>fp64_t</td>
<td>The lower pitch threshold for enabling thrust. When the vehicle pitch falls below this value, a set length thrust burst is activated.</td>
<td>min=0,
max=6.283185307179586</td>
</tr>
<tr class="row-even"><td>Burst RPM</td>
<td>burst_rpm</td>
<td><em>-</em></td>
<td>fp32_t</td>
<td>The RPM value for thrust bursts.</td>
<td>min=0,
max=1000</td>
</tr>
<tr class="row-odd"><td>Custom settings for maneuver</td>
<td>custom</td>
<td><em>TupleList</em></td>
<td>plaintext</td>
<td>Custom settings for maneuver.</td>
<td>Same as field type</td>
</tr>
</tbody>
</table>