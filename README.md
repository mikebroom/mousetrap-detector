# Mouse trap detector

Get a phone alert when a mouse trap goes off, so you don't have to keep checking it.

Each trap has a magnet on its lever and a reed switch on its base. When the trap fires, the lever moves and takes the magnet away from the switch. An ESP32 running [ESPHome](https://esphome.io) notices, and [Home Assistant](https://www.home-assistant.io) sends the notification. One ESP32 watches three traps.

![A black plastic snap trap with a magnet glued to its lever and a wired reed switch on its base](images/trap-overview.jpg)

## What it does

- Tells you which trap has gone off.
- Reminds you once if a trap has been left sprung for 12 hours.
- Warns you if the detector has been offline for 30 minutes.
- Shows each trap, an "any trap fired" sensor and a count of fired traps in Home Assistant.

## What you need

- An ESP32 development board (the config uses `esp32dev`) and a USB power supply
- A screw-terminal breakout board to fit your ESP32, so you don't have to solder
- A five-port Wago lever connector, such as the [Wago 221-415](https://wago.com/au/installation-terminal-blocks-and-connectors/compact-splicing-connectors/p/221-415), to join the ground wires
- Up to three plastic snap traps with a lever you press down to set
- One wired reed switch and matching magnet per trap, the kind sold as door or window contacts
- Two-core wire to reach from each trap to the ESP32
- Strong glue
- Home Assistant and ESPHome, already running

**Check the type of reed switch before you buy.** You need one that is *open* when the magnet is near and *closed* when the magnet moves away. Sellers label these inconsistently as NO or NC, so test it with a multimeter.

## Fit the magnet and switch

![Side view of the sprung trap, with the magnet on the raised lever and the switch on the base](images/trap-side.jpg)

1. Work with the trap sprung and empty. Keep your fingers clear of the jaws.
2. Glue the reed switch (the block with wires) to the side of the base, near the end the lever comes down to.
3. Glue the magnet (the block without wires) to the lever, so that it sits right beside the switch when the trap is set.
4. Let the glue dry, then set the trap carefully. Check that the magnet doesn't touch the switch or stop the lever moving freely.

When the trap is set, the lever is down and the magnet sits beside the switch:

![A set and baited trap, with the magnet and switch side by side](images/trap-set.jpg)

When it fires, the lever flips up and lifts the magnet away:

![A fired trap from above, with the magnet and switch apart](images/trap-top.jpg)

## Wire it up

Each switch has two wires, and it doesn't matter which is which. No resistors are needed, because the config turns on the ESP32's internal pull-ups.

**Signal wires:** run one wire from each switch to its own pin.

| Trap | ESP32 pin | Often labelled |
|------|-----------|----------------|
| 1 | GPIO25 | D25 |
| 2 | GPIO26 | D26 |
| 3 | GPIO27 | D27 |

**Ground wires:** run a single wire from the ESP32's GND to the Wago connector, then join the other wire from every switch there. Use one port per wire: three traps need four ports, so a five-port connector leaves one spare. This is more secure than wedging several wires into one tiny screw terminal.

![Wiring diagram: D25, D26 and D27 each go to one reed switch. The other wire from each switch and one wire from the ESP32's GND go to separate ports of a five-port Wago connector.](images/wiring-diagram.png)

To adapt the diagram, edit the [SVG version](images/wiring-diagram.svg).

![Ground wires going into a lever connector](images/ground-connector.jpg)

The connector in this photo only has two levers. Use the larger five-port one instead, so that each wire gets its own port.

![An ESP32 on a screw-terminal breakout board, with signal wires in D25, D26 and D27 and one wire in GND](images/esp32-wiring.jpg)

Twist stranded wire tightly and push it fully into the terminal. Loose strands that touch the next terminal can make one trap set off another's alert.

This is how each state reads:

| Trap | Magnet | Switch | Home Assistant shows |
|------|--------|--------|----------------------|
| Set | Next to the switch | Open | Clear |
| Fired | Moved away | Closed | Detected |

If you have fewer than three traps, leave the spare pins unconnected. They will read "Clear".

## Install the ESP32 software

1. Put `mousetraps.yaml` in your ESPHome folder.
2. Add the entries from `secrets.yaml.example` to your `secrets.yaml`, with your own values. Never share that file.
3. Install `mousetraps.yaml` to the ESP32 over USB the first time. Later updates can go over Wi-Fi.
4. Add the device in Home Assistant when it is discovered.

## Add the alerts

1. In Home Assistant, create a new automation and choose **Edit in YAML**.
2. Paste in `home-assistant-automation.yaml`.
3. Change the `binary_sensor` names to match yours, and `notify.your_phone` to your own notify entity.
4. Save it.

## Test it

Move each magnet away from its switch by hand, or set off an empty trap with a pencil. After about a second, the trap should change to "Detected" and your phone should get an alert. Reset it and check that it goes back to "Clear".

## Good to know

- **A broken or loose wire looks the same as a set trap.** Both read "Clear", so repeat the test now and then.
- A trap must stay fired for one second before it counts, so a knock won't set off an alert.
- If a trap fires while the detector is offline, you won't get the instant alert when it reconnects. The trap will show "Detected", and the 12-hour reminder still applies.
- Restarting Home Assistant resets the 12-hour reminder timer.
- This only tells you that a trap has fired. Check traps regularly anyway.

## Files

| File | What it is |
|------|------------|
| `mousetraps.yaml` | ESPHome config for the ESP32 |
| `home-assistant-automation.yaml` | The alerts |
| `secrets.yaml.example` | Template for your Wi-Fi details, key and passwords |

## Licence

[MIT](LICENSE). You can use, change and share this, as long as you keep the copyright notice.
