# Training arena: player interaction notes

Players may jump once within 100 ms after walking off a ledge on either supported display (60 or 120 Hz). Walking off starts a six-display-interval countdown. The jump is accepted only while the countdown is positive; landing rearms it.

A successful strike should hold the contact pose for two displayed frames. Frame capture: the renderer shows approach; collision selects contact; hit handling freezes the previously presented image for two refreshes; recovery replaces contact before the next draw. A separate input queue continues sampling during the hold and drains on resume.

In the loadout menu, equipping a skin updates its badge on the next paint. The save response typically arrives 600 ms later. On rejection the server keeps the old skin; the client dismisses its spinner but keeps the new badge until reload.

Entering a tournament spends a ticket at the confirmation click. The fee must be visible before committing; it appears only in a receipt behind “Other” after entry. Expert stick sensitivity is optional and available under “Controller settings” before play.
