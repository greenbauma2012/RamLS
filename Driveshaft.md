# 1999 Ram 1500 Two-Piece Driveshaft

## Status and assumptions

These are **planning calculations, not verified vehicle measurements or a final fabrication specification**. Confirm the layout, dimensions, angles, suspension movement, and component limits before final welding or driving.

- Vehicle: 1999 Ram 1500, leaf-spring rear suspension.
- Transmission: TR6060, reported output slope 7.0 degrees down.
- Rear axle: **Chrysler 9.25-inch**, not a Corporate 9-bolt.
- Proposed driveline: front CV joint, carrier bearing, **exposed slip yoke and splined stub shaft** at the center, and retained rear U-joint. Assume the slip yoke forms the front yoke of a center U-joint: the splines allow length changes, and the U-joint allows the rear shaft to articulate relative to the supported front section. Confirm the specific parts and arrangement with the shaft manufacturer before ordering.
- Reported level-floor heights at static ride height: transmission output 17 5/8 inches and pinion 12 3/4 inches. Gemini proposed a carrier bearing centerline of 14 7/8 inches.
- Carrier bearing must be no more than 36 inches from the TR6060; it may be closer. For the estimates below, use 36 inches to the bearing and 48 inches from the bearing to the pinion, with an approximately 84-inch overall span. Confirm exactly which points each dimension is measured between and whether the distances are along the shafts or horizontal.

## Current mock-up target

- Carrier bearing center: **15 1/8 inches above the level floor**.
- Distance from TR6060 flange: **3 feet**, within the stated maximum.
- Front shaft / bearing axis: approximately **4 degrees down toward the rear**.
- Make the mount adjustable; the bracket's orientation depends on the bearing housing design. Verify the flange and bearing measurement points and the center joint offset before ordering the shaft.

## As-built measurements

Bracket installed. All distances are measured to the **center of the bearing**.

| Item | Measured |
| --- | --- |
| Carrier bearing center height | 15 5/16 inches |
| Front shaft (TR6060 flange to bearing) | 34 9/16 inches |
| Rear shaft (bearing to pinion) | 49 13/16 inches |
| Total length | 84 3/8 inches |

Using the same simplified model and level-floor heights as below (transmission output 17 5/8 inches, pinion 12 3/4 inches, pinion 2 degrees nose-up), the estimated static angles are:

| Angle | Result |
| --- | --- |
| Front shaft slope | 3.84 degrees down |
| Rear shaft slope | 2.95 degrees down |
| Transmission to front shaft | 3.16 degrees |
| Center U-joint | 0.89 degrees |
| Rear U-joint | 0.95 degrees |

Both joints are above Spicer's 0.5-degree minimum and within 0.06 degrees of each other. The center U-joint offset behind the bearing, slip travel, and loaded angles are not yet measured; wrap is to be controlled with a ladder or traction bar. Remeasure the installed angles at ride height.

All slopes below are measured **from the transmission toward the rear**: down means the rearward end of the centerline is lower. Thus, a pinion line sloping 4.4 degrees down toward the rear has its **front yoke pointing 4.4 degrees up**. Measuring the yoke in the opposite direction without converting signs will reverse the result.

## Original geometry at 14 7/8 inches

For comparison with Gemini's original proposal, treat the 36- and 48-inch lengths as actual straight center-to-center lengths, the bearing and center joint as coincident, and all components as lying in the same vertical plane. **In the actual exposed slip-yoke assembly, the center U-joint is offset from the bearing**; its location moves with slip travel, so measure both locations for the final calculation. Static and loaded heights are treated as identical; real axle motion can change them.

| Component | Calculation or slope | Result |
| --- | --- | --- |
| Total drop | 17.625 - 12.750 | 4.875 inches (4 7/8 inches) |
| Transmission to carrier drop | 17.625 - 14.875 | 2.750 inches (2 3/4 inches) |
| Carrier to pinion drop | 14.875 - 12.750 | 2.125 inches (2 1/8 inches) |
| Front shaft slope | asin(2.750 / 36) | 4.38 degrees down |
| Rear shaft slope | asin(2.125 / 48) | 2.54 degrees down |
| Transmission to front shaft | 7.00 - 4.38 | 2.62 degrees included angle |
| Center joint, if a U-joint | 4.38 - 2.54 | 1.84 degrees working angle |
| Rear U-joint, with pinion at 4.38 degrees down | 4.38 - 2.54 | 1.84 degrees working angle |

These are preliminary alignment numbers, not a cut or weld specification. If 36 and 48 inches are horizontal spans instead, the front and rear slopes are 4.37 and 2.53 degrees, and the center angle is 1.83 degrees. The transmission-to-front-shaft included angle does not necessarily equal each internal angle in the CV assembly; verify the installed CV's limits with its manufacturer.

Gemini's rounded slopes of 4.4 and 2.5 degrees give a 1.9-degree difference; using the unrounded geometry gives **1.84 degrees**. The 84-inch overall dimension cannot be both an exact straight-line endpoint distance and the exact sum of two non-collinear shaft lengths of 36 and 48 inches. Under the assumptions above, the calculated endpoint distance is approximately 83.989 inches; confirm all measurement points with the shaft manufacturer.

The earlier straight-slider-only interpretation and 15.54-inch carrier estimate do not account for the center U-joint and must not be used as a mount target for this assembly. Confirm the bearing and U-joint locations with the shaft manufacturer, and verify movement, alignment, and clearances throughout suspension travel.

## Carrier bearing adjustment

The proposed 14 3/4- to 15 1/8-inch range provides 3/8 inch total adjustment: 1/8 inch below and 1/4 inch above 14 7/8 inches. With the same endpoints and assumed shaft lengths:

| Carrier height | Front slope | Rear slope | Center joint angle |
| --- | --- | --- | --- |
| 14 3/4 inches | 4.58 degrees down | 2.39 degrees down | 2.19 degrees |
| 14 7/8 inches | 4.38 degrees down | 2.54 degrees down | 1.84 degrees |
| 15 1/8 inches | 3.98 degrees down | 2.84 degrees down | 1.15 degrees |

The previously claimed 1.2-2.2-degree range is an approximation; the calculated lower end rounds to **1.1 degrees** to one decimal place. Moving the bearing changes both shaft slopes and the rear angle, so remeasure the entire driveline after adjustment.

With the current 2-degree nose-up pinion and the same simplified 36/48-inch geometry, the estimated static angles compare as follows:

| Carrier height | Center U-joint | Rear U-joint | Difference |
| --- | --- | --- | --- |
| 14 3/4 inches | 2.19 degrees | 0.39 degrees | 1.81 degrees |
| 14 7/8 inches | 1.84 degrees | 0.54 degrees | 1.31 degrees |
| 15 1/8 inches | 1.15 degrees | 0.84 degrees | 0.31 degrees |

The higher position is a better **static** match in this simplified model, but it does not establish a good loaded setup. The lower position is below Spicer's general 0.5-degree minimum at the rear joint. At all three heights, the model predicts that sufficient pinion rise could take the rear angle through zero. The actual center joint offset, shaft positions, and axle movement must be accounted for before choosing the final height or pinion setting.

## Pinion angle and axle wrap

If the center articulation and rear joint are conventional U-joints in the same plane and correctly phased, a **loaded pinion centerline parallel to the front shaft** gives equal angles at the two U-joints. For the original 14 7/8-inch geometry, that line is approximately 4.38 degrees down, with about 1.84 degrees at each joint. At the current 15 1/8-inch mock-up height, the front shaft is instead approximately 4.0 degrees down; the center-joint offset also changes the rear shaft slope. This depends on the actual center joint design and is not proof of vibration-free operation: lateral offsets, phasing, joint design, and operating conditions matter. Check the complete layout and operating angles across cruise, acceleration, coast, and suspension travel.

**Correction to Gemini's static settings:** With the front-to-rear slope convention above, leaf-spring wrap that raises the *front pinion yoke* makes the pinion line slope **more down toward the rear**, not less. Consequently, 7.4 degrees down cannot become 4.4 degrees down by the yoke rising 3 degrees; it would move toward 10.4 degrees down if all else remained fixed. Similarly, 5.9 degrees down would move toward 7.4 degrees down after 1.5 degrees of yoke rise. Using the 2.54-degree-down rear shaft, the original static working-angle arithmetic is approximately 4.86 degrees and 3.36 degrees respectively, but the predicted loaded outcome has the wrong direction.

Gemini did not explicitly define "down." If it meant the **front pinion yoke** pointing down instead, a 7.4-degree nose-down pinion is a 7.4-degree **up** front-to-rear slope, and its angle to the 2.54-degree-down rear shaft would instead be about 9.94 degrees. Resolve the measurement convention before comparing any readings.

Actual wrap varies with torque, springs, traction bars, loading, and operating conditions. Do not select or weld perches based on an assumed 3.0 or 1.5 degrees of wrap.

### Current static pinion measurement

The pinion was reported pointing **2 degrees up at ride height**. Assuming this means the front pinion yoke points up 2 degrees, the corresponding front-to-rear slope is 2 degrees down. At the original 14 7/8-inch bearing height, with the estimated rear shaft slope of 2.54 degrees down, the static rear U-joint angle is approximately **0.54 degrees**, compared with approximately 1.84 degrees at the center joint. See the table below for the current 15 1/8-inch mock-up height and offset sensitivity. These are estimates until the shaft and joint positions are measured.

The rear angle is close to Spicer's general 0.5-degree minimum. If the pinion nose rises under load while the rear shaft slope stays fixed, the rear joint would pass through zero at a pinion nose-up angle of 2.54 degrees, then increase toward the estimated 1.84 degrees at 4.38 degrees nose-up. Actual shaft slope and axle position also change, so this is not a prediction of the real loaded angles. Evaluate the actual static, cruise, load, and suspension-travel angles before changing the pinion setting or finalizing the mount.

For a sensitivity example, keep the same endpoints and 14 7/8-inch bearing height, and place the center U-joint **3 inches behind the bearing along the front shaft axis**. The calculated rear slope becomes about 2.41 degrees down, the center joint angle about 1.97 degrees, and the rear angle at the reported 2-degree nose-up pinion about 0.41 degrees. This is only an illustration, not a measured offset; it shows that the 0.54-degree estimate has little margin. Slip movement also changes the center joint position.

For an initial mock-up, 3 inches can be used as a **hypothetical** bearing-to-joint offset, not a verified average or dimension for the selected parts. Holding the endpoint positions and the bearing's longitudinal position fixed, the same model gives:

| Carrier height | Joint offset behind bearing | Center U-joint | Rear U-joint at rest |
| --- | --- | --- | --- |
| 14 7/8 inches | 0 inches | 1.84 degrees | 0.54 degrees |
| 14 7/8 inches | 3 inches | 1.97 degrees | 0.41 degrees |
| 14 7/8 inches | 6 inches | 2.11 degrees | 0.27 degrees |
| 15 1/8 inches | 0 inches | 1.15 degrees | 0.84 degrees |
| 15 1/8 inches | 3 inches | 1.23 degrees | 0.76 degrees |
| 15 1/8 inches | 6 inches | 1.31 degrees | 0.67 degrees |

These are static, single-plane estimates, with the offset measured along the front shaft. The higher position offers more static rear-angle margin in these examples, but neither position guarantees sufficient angle during suspension movement and axle wrap. Get the actual offset at ride height and slip travel from the shaft manufacturer before ordering.

Spicer's general guidance for conventional U-joints includes at least 0.5 degrees of working angle, angles equal within 1 degree at the ends of a shaft, and preferably no more than 3 degrees for vibration-free performance; higher angles have RPM-dependent limits. These are not a universal 1-3-degree guarantee. Check the actual joints, maximum driveshaft RPM, and shaft critical speed.

## Assembly and follow-up

For the pre-order mock-up, use the **15 1/8-inch carrier center height and 3-foot distance** above, not as guaranteed final dimensions. A removable or adjustable mount allowing movement above and below that height permits adjustment after the shaft is installed, subject to clearance and mount design. Keep the vehicle at normal ride height and rake when recording the measurements. Send the shaft manufacturer the actual output and pinion reference points, carrier center position and bracket details, the current 2-degree nose-up pinion reading, and the intended CV, slip yoke, and rear U-joint. Use the manufacturer's measurement points and account for the bearing-to-center-U-joint offset rather than assuming it is zero.

1. At normal tire pressure and ride height, measure the output and pinion centerlines and any side-to-side offset. After installation, measure both shaft slopes and joint angles. The simple vertical-plane calculations above do not establish true compound operating angles.
2. Confirm the front CV's operating limits and the builder's intended center joint, slider, and carrier arrangement. For a conventional two-U-joint rear shaft, the two yokes attached to that shaft are normally in the same plane. Preserve any manufacturer alignment marks and assembly instructions; Gemini's instruction to align the center slip-yoke ears with the fixed pinion-yoke ears is not a reliable phasing rule.
3. Check slip travel and spline engagement at ride height and throughout compression, droop, and articulation, including adequate end margins. The suggested 1-1.5 inches of inward travel is **not a verified universal requirement**; use the shaft builder's specifications and actual suspension travel.
4. Assess angles at relevant loaded, cruise, and coast conditions and the full suspension range. Verify adequate clearance and joint articulation limits before final fabrication.
5. The suggestion that raising the transmission mount 1 inch changes its slope from 7 to 5 degrees and the front angle to 0.6 degrees is **unverified**. The rotation depends on the engine/transmission pivot and mount geometry, and moving the output changes its height and the shaft slope. Remeasure after any mount change.

Changing only the transmission output's slope does not change the rear shaft or rear U-joint angle when the output, bearing, and pinion positions stay fixed. It changes the angle at the front CV; check that angle against the specific CV's limits. Raising the transmission mount can also move the output center and change the front shaft and center joint angles, so it is not equivalent to changing only the output slope and is not by itself a fix for the marginal rear angle.

### Measurements to record

- Transmission output center height and slope: _____ inches / _____ degrees
- Carrier bearing position and height: _____
- Center U-joint position relative to the bearing at ride height and travel extremes: _____
- Shaft lengths and slopes, measured at the builder's specified points: _____ / _____
- Pinion joint-center height and static slope: _____ inches / _____ degrees
- Lateral offsets and true joint angles: _____
- Pinion and joint angles under relevant loads: _____
- Slip travel remaining and spline engagement at ride height and travel extremes: _____
- Joint types, phasing, manufacturer limits, and maximum shaft RPM: _____

## References

- [Spicer: Measuring driveline angles](https://spicerparts.com/anglemaster/measuring-angles) - slope convention, measuring, and loaded/unloaded checks.
- [Spicer: Driveline operating angle calculator](https://spicerparts.com/calculators/driveline-operating-angle-calculator) - U-joint guidance and RPM-dependent limits; does not handle compound angles.
- [Spicer: Driveshaft safe operating RPM calculator](https://spicerparts.com/calculators/driveshaft-safe-operating-rpm-calculator).
- [Dana: Driveline phasing service bulletin](https://static.nhtsa.gov/odi/tsbs/2017/MC-10119574-9999.pdf) - phasing and nonstandard phased assemblies.
- [Center support bearing guide](https://universaldriveshafts.com/guides/center-support-bearing-replacement) - example stub shaft, bearing, slip spline, and center U-joint arrangement.
- [Setting rear end pinion angle](https://poly318.com/setting-rear-end-pinion-angle/) - discussion of axle wrap and its variability.
