# Sun-Tracking Solar Panel

```package
fwd-smart-solar=github:Forward-Education/pxt-smart-solar#v2.2.0
```

```template
// Button A moves the panel back to its starting position
input.onButtonPressed(Button.A, function () {
    fwdMotors.setAngle(fwdBase.leftServo, 0)
    power = 0
})
// Work out the power (W) from the Energy Sensor
function calculatePower () {
    current_Amps = fwdSensors.current1.current() / 1000
    power = current_Amps * fwdSensors.voltage1.voltage()
}
let power = 0
let current_Amps = 0
current_Amps = 0
power = 0
fwdMotors.setAngle(fwdBase.leftServo, 0)
// Keep checking the power and decide what the panel should do
basic.forever(function () {
    calculatePower()
    if (power > 0.3) {
        basic.showIcon(IconNames.Diamond)
    } else {
        basic.showIcon(IconNames.SmallDiamond)
        fwdMotors.setAngle(fwdBase.leftServo, fwdMotors.getAngle(fwdBase.leftServo) + 10)
        if (fwdMotors.getAngle(fwdBase.leftServo) > 180) {
            fwdMotors.setAngle(fwdBase.leftServo, 0)
        }
    }
})
```

## Welcome! @showdialog

A solar panel makes the most electricity when it faces the sun. But the sun moves across the sky all day! A **sun-tracking solar panel** turns to find the light.

Today you will use a **sun-tracking solar panel** that searches for a bright light source.

Build your solar panel before you start.

<img src="https://raw.githubusercontent.com/Forward-Education/pxt-smart-solar/main/curriculum/ms-solartracking/render.png" alt="Sun-tracking solar panel" style="display: block; width: 80%; margin:auto;">

## Three Parts @showdialog

This tutorial has three parts:

1. **Use:** Your code is ready. See how your solar panel finds the light.
2. **Modify:** Change the code to make the panel smarter.
3. **Create:** Try your own idea.

You can stop after any part. Your work is saved.

## Get Ready @showdialog

Turn on your Breakout Board. Plug your micro:bit into your computer.

<img src="https://raw.githubusercontent.com/Forward-Education/pxt-smart-solar/main/curriculum/general-assets/pluganim.webp" alt="Plug micro:bit into computer" style="display: block; width: 45%; margin:auto;">

## Pair Your micro:bit @showdialog

Click the three dots beside the `|Download|` button. Click **Connect Device**. Follow the steps to pair your micro:bit.

<img src="https://raw.githubusercontent.com/Forward-Education/pxt-smart-solar/main/curriculum/general-assets/pairmicrobitGIF.webp" alt="Pair your micro:bit" style="display: block; width: 60%; margin:auto;">

## Download

Click `|Download|` to send the code to your micro:bit.

## Part 1: Use @showdialog

Your solar panel code is ready. Let's see what it does!

Click **Tell me more!** for help. Click the lightbulb for help with code.

## Use Step 1

Look at your solar panel. Can you name each part? What does each part do?

~hint Tell me more!
1. The **solar panel** turns sunlight into electricity.
2. The **servo motor** turns the panel to face the light.
3. The **Energy Sensor** measures the **voltage** and **current** the panel makes.
4. The **load** uses the electricity the panel makes.
hint~

![Labelled solar panel](https://raw.githubusercontent.com/Forward-Education/pxt-smart-solar/main/curriculum/ms-solartracking/render-labeled.png)

## Use Step 2

Move away from bright lights and windows. Watch the panel for a minute or two.

How does it move? Do you see a pattern? What does the micro:bit show?

~hint Tell me more!
- The panel turns a little at a time, up to 180°.
- Then it jumps back to 0° and starts again. This is called **sweeping**.
- The micro:bit shows a **small diamond** while it sweeps.
hint~

## Use Step 3

Now turn your project toward a window or a bright light. What changes?

~hint Tell me more!
- The panel keeps sweeping until it faces the bright light.
- Then it **stops** and stays there.
- The micro:bit shows a **big diamond**. The panel has found good light!
hint~

## Use Step 4

A **conditional** decides what the panel does. Find it in the ``||basic:forever||`` loop.

~hint Tell me more!
- **If** the power is more than **0.3 W** (watts), the light is good. Show a big diamond and stay still.
- **Else**, show a small diamond and turn the servo **10°** more.
- If the servo goes past **180°**, it goes back to 0°.
hint~

```blocks
// @hide
function calculatePower () {
    current_Amps = fwdSensors.current1.current() / 1000
    power = current_Amps * fwdSensors.voltage1.voltage()
}
basic.forever(function () {
    calculatePower()
    // @highlight
    if (power > 0.3) {
        basic.showIcon(IconNames.Diamond)
    } else {
        basic.showIcon(IconNames.SmallDiamond)
        fwdMotors.setAngle(fwdBase.leftServo, fwdMotors.getAngle(fwdBase.leftServo) + 10)
        if (fwdMotors.getAngle(fwdBase.leftServo) > 180) {
            fwdMotors.setAngle(fwdBase.leftServo, 0)
        }
    }
})
```

## Use Step 5

What is **power**? The code works it out in a **function** called ``||functions:calculatePower||``.

~hint Tell me more!
- A **function** is a group of blocks with a name that does one job.
- It reads the **current** from ``||fwdSensors:current1 mA||``. Current is in milliamps (mA), so it divides by 1000 to get amps (A).
- Then it multiplies current by **voltage** from ``||fwdSensors:voltage1 V||``.
- **Power (W) = current (A) × voltage (V)**
hint~

```blocks
function calculatePower () {
    current_Amps = fwdSensors.current1.current() / 1000
    power = current_Amps * fwdSensors.voltage1.voltage()
}
```

## Use Step 6

Look at the **simulator** on the left. It shows the **voltage** and **current** from the Energy Sensor while your panel runs.

What happens to the numbers when the panel faces a wall? What about a window or light?

~hint Tell me more!
- Both numbers go **up** when the panel faces bright light.
- More current and more voltage means more **power**.
hint~

![Energy Sensor in the simulator](https://raw.githubusercontent.com/Forward-Education/pxt-smart-solar/main/curriculum/ms-solartracking/energysensor-simulator-demo.gif)

## Use Step 7

A set of steps for solving a problem is called an **algorithm**. Our panel uses a "sweep until it's good enough" algorithm.

What does this algorithm do **well**? What does it **not** do well?

~hint Tell me more!
Does well:
- It's simple, and it searches a wide area.
- It stops as soon as it finds good light.

Doesn't do well:
- It stops at the **first** good spot, even if a brighter spot is a few degrees away.
- If there's no good light at all, it sweeps **forever** and wastes energy.
hint~

## Checkpoint: You Did It! @showdialog

Your solar panel finds the light!

**Think:** Why would a sun-tracking panel make more electricity than a panel that never moves?

You can stop here. Or click **Next** to go on to **Part 2: Modify**.

## Part 2: Modify @showdialog

Now you will change the code to learn how it works.

After each change, click `|Download|` and test your panel.

## Modify Step 1

Find the **+ 10** in the block that turns the servo. Change it to **5**, then try **20**.

How does the sweep change?

~hint Tell me more!
- This number is how many degrees the servo turns each time.
- A **bigger** number sweeps **faster**, but it might jump right past the best spot.
- A **smaller** number sweeps **slower**, but it searches more carefully.
hint~

```blocks
// @hide
function calculatePower () {
    current_Amps = fwdSensors.current1.current() / 1000
    power = current_Amps * fwdSensors.voltage1.voltage()
}
basic.forever(function () {
    calculatePower()
    if (power > 0.3) {
        basic.showIcon(IconNames.Diamond)
    } else {
        basic.showIcon(IconNames.SmallDiamond)
        // @highlight
        fwdMotors.setAngle(fwdBase.leftServo, fwdMotors.getAngle(fwdBase.leftServo) + 20)
        if (fwdMotors.getAngle(fwdBase.leftServo) > 180) {
            fwdMotors.setAngle(fwdBase.leftServo, 0)
        }
    }
})
```

## Modify Step 2

Right now the panel sweeps from 0° to **180°**. Change **180** to **120**.

What changes? When might you want a smaller sweep?

~hint Tell me more!
- The panel now only searches from 0° to 120°.
- The servo can turn from 0° to 270°. Try a few numbers!
- A smaller range is faster if you know where the light will be.
hint~

```blocks
// @hide
function calculatePower () {
    current_Amps = fwdSensors.current1.current() / 1000
    power = current_Amps * fwdSensors.voltage1.voltage()
}
basic.forever(function () {
    calculatePower()
    if (power > 0.3) {
        basic.showIcon(IconNames.Diamond)
    } else {
        basic.showIcon(IconNames.SmallDiamond)
        fwdMotors.setAngle(fwdBase.leftServo, fwdMotors.getAngle(fwdBase.leftServo) + 20)
        // @highlight
        if (fwdMotors.getAngle(fwdBase.leftServo) > 120) {
            fwdMotors.setAngle(fwdBase.leftServo, 0)
        }
    }
})
```

## Modify Step 3

The panel stops when the power is more than **0.3 W**. This number is called the **threshold**.

Change **0.3** to **0.2**. Then try **0.6**. How does the panel act?

~hint Tell me more!
- A **lower** threshold (0.2) stops for dimmer light. It's easier to please!
- A **higher** threshold (0.6) only stops for very bright light. It may sweep for a long time.
- Pick the threshold that works best in your classroom. The rest of this tutorial uses 0.2.
hint~

```blocks
// @hide
function calculatePower () {
    current_Amps = fwdSensors.current1.current() / 1000
    power = current_Amps * fwdSensors.voltage1.voltage()
}
basic.forever(function () {
    calculatePower()
    // @highlight
    if (power > 0.2) {
        basic.showIcon(IconNames.Diamond)
    } else {
        basic.showIcon(IconNames.SmallDiamond)
        fwdMotors.setAngle(fwdBase.leftServo, fwdMotors.getAngle(fwdBase.leftServo) + 20)
        if (fwdMotors.getAngle(fwdBase.leftServo) > 120) {
            fwdMotors.setAngle(fwdBase.leftServo, 0)
        }
    }
})
```

## Challenge Time! @showdialog

**Challenge:** When it's dark, the panel sweeps forever and wastes energy. Let's give it a **sleep mode**!

We want:

- **Good light** (more than 0.2 W): stop and show a big diamond.
- **Some light** (more than 0.01 W): keep sweeping.
- **Dark** (0.01 W or less): go back to 0° and sleep.

## Challenge Step 1

Click the **+** at the bottom of the ``||logic:if then else||`` block. This adds an **else if** section.

```blocks
// @hide
function calculatePower () {
    current_Amps = fwdSensors.current1.current() / 1000
    power = current_Amps * fwdSensors.voltage1.voltage()
}
basic.forever(function () {
    calculatePower()
    if (power > 0.2) {
        basic.showIcon(IconNames.Diamond)
    } else if (false) {

    } else {
        basic.showIcon(IconNames.SmallDiamond)
        fwdMotors.setAngle(fwdBase.leftServo, fwdMotors.getAngle(fwdBase.leftServo) + 20)
        if (fwdMotors.getAngle(fwdBase.leftServo) > 120) {
            fwdMotors.setAngle(fwdBase.leftServo, 0)
        }
    }
})
```

## Challenge Step 2

Make the **else if** condition say **power > 0.01**.

~hint Tell me more!
- Right-click **power > 0.2** and click **Duplicate**. Drag the copy into the **else if**.
- Change **0.2** to **0.01**.
- The **else if** only runs when the first condition is false. So this means "**some** light, but not good light."
hint~

```blocks
// @hide
function calculatePower () {
    current_Amps = fwdSensors.current1.current() / 1000
    power = current_Amps * fwdSensors.voltage1.voltage()
}
basic.forever(function () {
    calculatePower()
    if (power > 0.2) {
        basic.showIcon(IconNames.Diamond)
    } else if (power > 0.01) {

    } else {
        basic.showIcon(IconNames.SmallDiamond)
        fwdMotors.setAngle(fwdBase.leftServo, fwdMotors.getAngle(fwdBase.leftServo) + 20)
        if (fwdMotors.getAngle(fwdBase.leftServo) > 120) {
            fwdMotors.setAngle(fwdBase.leftServo, 0)
        }
    }
})
```

## Challenge Step 3

The panel should only sweep when there is **some** light.

Move the sweeping blocks from **else** into **else if**.

```blocks
// @hide
function calculatePower () {
    current_Amps = fwdSensors.current1.current() / 1000
    power = current_Amps * fwdSensors.voltage1.voltage()
}
basic.forever(function () {
    calculatePower()
    if (power > 0.2) {
        basic.showIcon(IconNames.Diamond)
    } else if (power > 0.01) {
        // @highlight
        basic.showIcon(IconNames.SmallDiamond)
        // @highlight
        fwdMotors.setAngle(fwdBase.leftServo, fwdMotors.getAngle(fwdBase.leftServo) + 20)
        // @highlight
        if (fwdMotors.getAngle(fwdBase.leftServo) > 120) {
            fwdMotors.setAngle(fwdBase.leftServo, 0)
        }
    } else {

    }
})
```

## Challenge Step 4

Now the **else** is for when it's **dark**. Add these blocks to it:

- ``||fwdMotors:set leftServo to 0 °||``
- ``||basic:show icon||``. Pick an icon that means "sleep" to you.

Download and test. Cover the panel with your hand. Does it go to sleep?

```blocks
// @hide
function calculatePower () {
    current_Amps = fwdSensors.current1.current() / 1000
    power = current_Amps * fwdSensors.voltage1.voltage()
}
basic.forever(function () {
    calculatePower()
    if (power > 0.2) {
        basic.showIcon(IconNames.Diamond)
    } else if (power > 0.01) {
        basic.showIcon(IconNames.SmallDiamond)
        fwdMotors.setAngle(fwdBase.leftServo, fwdMotors.getAngle(fwdBase.leftServo) + 20)
        if (fwdMotors.getAngle(fwdBase.leftServo) > 120) {
            fwdMotors.setAngle(fwdBase.leftServo, 0)
        }
    } else {
        // @highlight
        fwdMotors.setAngle(fwdBase.leftServo, 0)
        // @highlight
        basic.showIcon(IconNames.Asleep)
    }
})
```

## Checkpoint: Great Work! @showdialog

Your solar panel now has three modes: found light, searching, and sleeping!

**Think:** Why is it important for a solar panel's motor not to waste energy?

You can stop here. Or click **Next** to go on to **Part 3: Create**.

## Part 3: Create @showdialog

Now it's your turn!

**Challenge:** How could your solar panel work even better? Add your own idea to the code.

There are no steps this time. Try your idea, test it, and change it. Click the lightbulb if you need ideas.

## Create

Add your own idea to the solar panel. Download and test it.

~hint Need ideas?
- Add a sound from ``||music:Music||`` for each mode. Tip: play it only once, when the mode changes.
- Press **B** to show the power on the micro:bit.
- Find the **brightest** spot: sweep the whole range, remember the angle with the most power, then go back to it.
- Make the panel sweep back and forth, instead of jumping back to 0°.
hint~

## Reflection @showdialog

Think about your project:

- What was one challenge? How did you solve it?
- What is one thing you want to learn more about?

## Finished! @showdialog

Great work! Click `|Done|` to finish the tutorial.
