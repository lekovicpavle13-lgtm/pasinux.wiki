<html><body>
<!--StartFragment--><html><head></head><body><h1>Desktop / TUI Window Manager</h1>
<p>pasinux boots into a real overlapping text-mode desktop, not just a flat shell. This page documents the actual implementation — verified against source, not just the original design doc.</p>
<p><img src="newer_qemu.png" alt="pasinux v0.1 desktop: taskbar, overlapping About/Clock windows, Shell as a window"></p>
<hr>
<h2>Modules</h2>

File | Role
-- | --
tui/tui_core.c/h | Cell/surface types, the 80×25 compositor, cursor overlay, color theme
tui/tui_wm.c/h | Window lifecycle, z-order, focus, the tui_run() event loop, keyboard/mouse chord handling
tui/widgets.c/h | tui_readline widget — prompt, cursor movement, Up/Down history recall
tui/shell.c/h | The interactive shell, rebuilt to run as a window instead of owning the whole screen
drivers/ps2mouse.c/h | PS/2 mouse driver (IRQ12)
drivers/rtc.c/h | CMOS RTC wall-clock reader, backing the Clock window


<p>Anything else goes to the focused window's <code>on_key</code> callback — this is how the Shell window gets ordinary keystrokes.</p>
<h3>Mouse</h3>
<ul>
<li>Left-click hit-tests the topmost window under the cursor (<code>win_at()</code>) and focuses it.</li>
<li>Click-and-hold on a window's title row (not on <code>pinned_bottom</code> windows) starts a drag; subsequent mouse-down events move the window to follow the cursor, clamped so it can't go off-screen.</li>
<li>Everything is logged over serial (<code>[WM] mouse-down at row,col -&gt; title</code>, <code>[WM] drag start</code>), which is genuinely useful for debugging window-manager behavior without a way to screenshot mid-drag.</li>
</ul>
<h3>Event queue overflow</h3>
<p><code>tui_wm.c</code> tracks a <code>g_queue_overflow</code> counter, incremented whenever the keyboard or mouse event queue is full when a new event arrives, and readable via <code>tui_wm_queue_overflow()</code>. This means a slow frame (e.g. mid-composite) that drops an input event is observable instead of silently lost.</p>
<hr>
<h2>PS/2 mouse driver</h2>
<p>IRQ12 (the secondary PIC's mouse line). Two things worth knowing if you're touching this code:</p>
<ul>
<li><strong>Packet resync:</strong> the driver checks bit 3 of the first packet byte (<code>data &amp; 0x08</code>) before accepting a byte as the start of a new 3-byte packet — the standard PS/2 mouse alignment-recovery trick. Without this, a single dropped or spurious byte permanently misaligns every subsequent packet and the cursor jumps around unpredictably.</li>
<li><strong>IRQ2/IRQ12 unmasking:</strong> <code>arch/idt.c</code> now exposes <code>pic_unmask_irq(uint8_t irq)</code>, used to unmask both the master PIC's cascade line (IRQ2) and the slave's IRQ12 — both are masked by default after <code>pic_remap()</code>, and IRQ12 is physically unreachable from the CPU without unmasking the cascade line too.</li>
</ul>
<hr>
<h2>RTC driver</h2>
<p>Reads via CMOS ports <code>0x70</code>/<code>0x71</code>, polling status register A's update-in-progress bit (<code>0x80</code>) before taking a reading to avoid a torn read, then converts BCD to binary (<code>bcd_to_bin()</code>). Backs the Clock window's real wall-clock display (not an uptime counter).</p>
<hr>
<h2>Known gaps</h2>
<p>Carried over from the original design doc's explicit out-of-scope list, still true:</p>
<ul>
<li>No wheel scrolling, per-window resize handles, or drag-and-drop <em>between</em> windows</li>
<li>No persistent readline history across reboots</li>
<li>Graphics/bitmap mode, custom fonts, and image windows are out of scope — this is text mode only</li>
<li>The notepad app itself isn't part of this toolkit; it's a planned consumer of it</li>
</ul>
<hr>
<p><a>← Back to Home</a></p></body></html><!--EndFragment-->
</body>
</html>