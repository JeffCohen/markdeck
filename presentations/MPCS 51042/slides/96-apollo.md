# Lessons from Apollo

<div class="cols">

### Apollo 11, 1969

During the Moon landing, the computer flashed **1202** alarms: overloaded.

It dropped its low-priority jobs and kept the landing going.

<span class="accent">Design for what goes wrong.</span>

<!-- col -->

### Apollo 8, 1968

An astronaut started the pre-launch program mid-flight and erased the navigation data.

The team had seen it happen in simulation, and been told astronauts wouldn't do that.

<span class="accent">If it can happen, test it.</span>

</div>

<!-- notes -->
Margaret Hamilton led the onboard flight software team at MIT's Instrumentation Laboratory, and is credited with popularizing the term "software engineering": she wanted software treated with the same rigor as the hardware.
Apollo 11: during the descent, the guidance computer raised 1202 and 1201 alarms, meaning it had more work than time. A radar left in a setting that generated extra work was one cause. The software had been designed to restart, drop the low-priority jobs, and keep the essential ones (steering, the landing display) running. Mission Control said "go", and they landed. The design anticipated overload instead of assuming it couldn't happen.
Apollo 8: astronaut Jim Lovell accidentally selected P01, the pre-launch program, in flight, wiping navigation data. Hamilton had seen the same thing in a simulator (her young daughter triggered it while playing) and wanted a safeguard; the answer was that astronauts were trained not to make that mistake. The crew and ground re-entered the data and the mission was fine. Afterward, the protection went in.
Connections to the course: errors are behavior, and you test them (pytest.raises). Testing in simulation is what our fixtures do: a fake, repeatable world instead of the real one. Small modules with clear jobs (encapsulation) made the software testable at all.
Ask: what's the "astronauts won't do that" in your own code? (Usually: "users won't type that.")
