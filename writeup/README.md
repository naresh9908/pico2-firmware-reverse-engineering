# FINAL-01 Answers: InfuSafe Pro Investigation

Name: Naresh Bashaboina
Course: ECE 506, Embedded Systems Reverse Engineering
Date: December 07 2026

---

## Task 1: Setup and Initial Analysis

### Ghidra project and import settings

I opened Ghidra 11.4.2 and created a Non-Shared Project called `InfuSafe_Pro_Investigation`. Then I imported `FINAL-01.bin` as a Raw Binary. A raw .bin has no header, so Ghidra can't work out the processor or load address on its own. I set both by hand:

- Language: ARM Cortex, 32-bit, little endian (`ARM:LE:32:Cortex`). The Pico 2 runs an ARM Cortex-M core, and it is little endian.
- Block name: `.text`
- Base address: `0x10000000`. The Pico maps its flash at this address, so the firmware must be loaded here for its pointers and branches to line up.

The Import Results Summary confirms the settings. The address range is `0x10000000` to `0x10004c33`, which is 19,508 bytes and matches the file size. The SHA256 of the file starts with `00d32e95`.

![Import dialog](task1_import_dialog.png)

![Import options](task1_import_options.png)

![Import Results Summary](task1_import_results_summary.png)

### Finding main()

After auto-analysis, I went to `0x10000000` to read the vector table. The chip is little endian, so I reversed the bytes in each 4-byte word:

- Word 0 is `0x20082000`. This is the initial stack pointer, at the top of RAM.
- Word 1 is `0x1000015b`. This is the reset vector. The lowest bit is the Thumb flag and not part of the address, so the reset handler is at `0x1000015a`.

At the end of the reset handler, the code calls three function pointers stored at `0x100001d4`, `0x100001d8` and `0x100001dc`. After those calls there is a breakpoint loop that should never run.

| Pointer | Value | Real address | Role |
|---|---|---|---|
| `0x100001d4` | `0x10003761` | `0x10003760` | runtime setup |
| `0x100001d8` | `0x100001e1` | `0x100001e0` | main() |
| `0x100001dc` | `0x10003759` | `0x10003758` | exit() |

The startup code runs setup first, then main(), then exit(). So main() is at `0x100001e0`. I renamed that function to `main` in Ghidra. It begins with `push {r7,r11,lr}` and then makes a series of `bl` calls, which fits a main().

![Vector table](task1_vector_table.png)

![main() listing](task1_main_listing.png)

### Main loop and function calls

At the end of one pass through the pump logic, main() has an unconditional branch at `0x10000374`: `b LAB_100002c2`. It jumps back to the restart label at `0x100002c2`, so everything between those two addresses repeats forever. Ghidra had not disassembled those two bytes (`a5 e7`) by itself, so I disassembled them with D. That only changes how Ghidra displays the bytes. The firmware bytes are not changed.

- Main loop start: `0x100002c2`
- Loop-closing branch: `0x10000374`

Three function calls inside main():

| Address | Instruction |
|---|---|
| `0x100001e6` | `bl FUN_100039b4` |
| `0x100001ea` | `bl FUN_10003f0c` |
| `0x100001f2` | `bl FUN_10000a4c` |

![Main loop branch](task1_loop_branch.png)

---

## Task 2: Bug #1, MAX_SINGLE_DOSE (150 should be 50)

### Where the bug is
Inside main(), right after the dose is calculated, the firmware limits it to a maximum. The limit is two instructions working together:

| Address | Original bytes | Original instruction | What it does |
|---|---|---|---|
| `0x10000398` | `96 2e` | `cmp r6,#0x96` | compares the calculated dose in r6 with 150 |
| `0x1000039c` | `28 bf` | `it cs` | makes the next instruction run only if r6 is greater than or equal to the limit |
| `0x1000039e` | `96 25` | `mov.cs r5,#0x96` | if so, sets the dose r5 to 150 |

So the instruction that compares against the maximum is `cmp r6,#0x96` at `0x10000398`, and the instruction that clamps the dose to the maximum is `mov.cs r5,#0x96` at `0x1000039e`. The value `0x96` is 150 in decimal. The correct limit is 50, which is `0x32`.

### Patch
I used the Bytes window method from the assignment, not Patch Instruction, because Patch Instruction can break the Thumb decoding of the `it cs` block. For each address I cleared the code bytes (C), changed the first byte from `96` to `32` in the Bytes window, and disassembled again (D).

| Address | Original bytes | Patched bytes | Patched instruction |
|---|---|---|---|
| `0x10000398` | `96 2e` | `32 2e` | `cmp r6,#0x32` |
| `0x1000039e` | `96 25` | `32 25` | `mov.cs r5,#0x32` |

After both patches, `it cs` at `0x1000039c` is still intact, and the code after it disassembles correctly.

![Before patch](task2_before_cmp.png)

![Bytes window after the first edit](task2_bytes_edited_398.png)

![After both patches](task2_after_both_patches.png)

### Why 150 units is dangerous
The 50-unit limit is a safety cap on a single dose, so the pump can never deliver more than that in one go, even if the sensor reading is wrong. The buggy firmware set that cap to 150, which is three times the limit it was supposed to have. Too much insulin pushes blood sugar down too far (hypoglycemia), and a patient can go from shaking and confusion to a seizure, a coma or even death if no one treats it quickly.


## Task 3: Bug #2, GLUCOSE_CONVERSION (18.5 should be 18.0182)

### Where the constant is
I converted 18.5 to IEEE 754 by hand and got `0x41940000`. In the file it is stored little endian as `00 00 94 41`. I searched memory for those bytes (Search, Memory, hex) and found exactly one match, at `0x100003f0`, labelled `DAT_100003f0`. In the decompiled main(), the code loads this constant and multiplies the raw sensor value by it, so every glucose reading depends on it.

![Search result](task3_search_18_5.png)

### IEEE 754 math for 18.5
1. Binary: 18 = `10010`, 0.5 = `.1`, so 18.5 = `10010.1`.
2. Normalize: `1.00101 x 2^4`.
3. Sign = 0, because the number is positive.
4. Exponent = 4 + 127 = 131 = `10000011`.
5. Mantissa (23 bits) = `00101` followed by zeros.
6. Bits: `0 10000011 00101000000000000000000` = `0100 0001 1001 0100 0000 0000 0000 0000` = `0x41940000`.

### IEEE 754 math for 18.0182
1. Whole part: 18 = `10010`.
2. Fraction 0.0182, by repeated doubling (digit is the part before the point):

| Step | Calculation | Digit |
|---|---|---|
| 1 | 0.0182 x 2 = 0.0364 | 0 |
| 2 | 0.0364 x 2 = 0.0728 | 0 |
| 3 | 0.0728 x 2 = 0.1456 | 0 |
| 4 | 0.1456 x 2 = 0.2912 | 0 |
| 5 | 0.2912 x 2 = 0.5824 | 0 |
| 6 | 0.5824 x 2 = 1.1648 | 1 |
| 7 | 0.1648 x 2 = 0.3296 | 0 |
| 8 | 0.3296 x 2 = 0.6592 | 0 |
| 9 | 0.6592 x 2 = 1.3184 | 1 |
| 10 | 0.3184 x 2 = 0.6368 | 0 |
| 11 | 0.6368 x 2 = 1.2736 | 1 |
| 12 | 0.2736 x 2 = 0.5472 | 0 |
| 13 | 0.5472 x 2 = 1.0944 | 1 |
| 14 | 0.0944 x 2 = 0.1888 | 0 |
| 15 | 0.1888 x 2 = 0.3776 | 0 |
| 16 | 0.3776 x 2 = 0.7552 | 0 |
| 17 | 0.7552 x 2 = 1.5104 | 1 |
| 18 | 0.5104 x 2 = 1.0208 | 1 |
| 19 | 0.0208 x 2 = 0.0416 | 0 |

3. Fraction digits (19 bits): `0000010010101000110`.
4. Normalize: `1.0010 0000010010101000110 x 2^4`.
5. Sign = 0, exponent = 131 = `10000011`.
6. Mantissa (23 bits) = `0010` + `0000010010101000110` = `00100000010010101000110`.
7. Bits: `0 10000011 00100000010010101000110` = `0100 0001 1001 0000 0010 0101 0100 0110` = `0x41902546`.

### Original and patched bytes (little endian)

| Address | Original | Patched |
|---|---|---|
| `0x100003f0` | `00 00 94 41` (18.5) | `46 25 90 41` (18.0182) |

I patched with the Bytes window. After patching, I cleared the leftover instruction bytes and set the data type to float. Ghidra now shows `FLOAT_100003f0` as `18.0182`.

![After patch](task3_after_patch_float.png)

### Percentage error
(18.5 - 18.0182) / 18.0182 x 100 = 0.4818 / 18.0182 x 100 = about 2.67%.

### Clinical impact
The firmware multiplies the raw sensor value by this constant to get glucose in mg/dL. Because 18.5 is larger than 18.0182, every reading comes out about 2.67% too high. A higher reading makes the pump calculate a larger dose than the patient needs. Extra insulin pushes blood sugar down further than intended, which can cause hypoglycemia, and in severe cases seizures, coma or death. The error is small on each dose, but it repeats every time the pump calculates a dose, so the effect adds up.

### Handwritten IEEE 754 work

Here is my handwritten math in my notebook. The first page is 18.5, the second is 18.0182 (I converted the fraction by multiplying by 2 until I had 23 mantissa bits), and the third shows the little-endian bytes and the percentage error.

![Handwritten math for 18.5](task3_handwork_18_5.jpg)

![Handwritten math for 18.0182](task3_handwork_18_0182.jpg)

![Little-endian bytes and percentage error](task3_handwork_bytes_error.jpg)

## Task 4: Bug #3, wrong display string ("SAFE Dose:" should be "WARN Dose:")

### Where the string is
I found the string `"SAFE Dose:      "` at `0x10004108`, labelled `s_SAFE_Dose:_10004108`. It is used by main() at `0x100003a4` (`ldr r0,[...]`), right after the dose check `cmp r6,#0x19` (25 units) at `0x100003a0`. So when the dose is over 25 units, the LCD shows this text. The next string, `"OK   Dose:"`, starts at `0x1000411c`, so the replacement text has to be exactly the same length, otherwise it would overwrite the neighboring data.

![Before patch](task4_safe_string_before.png)

### Byte changes
Each character is one ASCII byte. Only three of the four letters change, because both words have an A in the second place.

| Address | Original byte | Original char | Patched byte | Patched char |
|---|---|---|---|---|
| `0x10004108` | `53` | S | `57` | W |
| `0x10004109` | `41` | A | `41` | A |
| `0x1000410a` | `46` | F | `52` | R |
| `0x1000410b` | `45` | E | `4e` | N |

The rest of the string (` Dose:` and the padding) is unchanged. Original bytes: `53 41 46 45`. Patched bytes: `57 41 52 4e`.

I used the Bytes window to edit the bytes (after clearing the code bytes with C), and then set the data type back to string. Ghidra now shows `s_WARN_Dose:_10004108` as `"WARN Dose:      "`.

![Bytes patched](task4_bytes_patched.png)

![After patch](task4_after_string.png)

### Patient safety risk
The display tells the patient and caregiver whether a dose is safe. Showing "SAFE" for a dose above the warning threshold tells them everything is fine when it is not. A patient who trusts it will not question the dose or get help, and a large insulin dose can lead to severe hypoglycemia. The wrong word removes the last human check on the other bugs, such as the 150-unit dose limit.

## Task 5: Bug #4, inverted emergency stop (GPIO 15)

### How the firmware reads GPIO 15
main() reads the emergency button directly from the hardware instead of calling a function:

| Address | Bytes | Instruction | What it does |
|---|---|---|---|
| `0x10000342` | `4f f0 50 43` | `mov.w r3,#0xd0000000` | r3 = base address of the SIO block |
| `0x10000346` | `5e 68` | `ldr r6,[r3,#4]` | reads the register at `0xD0000004`, GPIO_IN, which holds the level of every input pin |
| `0x10000348` | `16 f4 00 46` | `ands r6,r6,#0x8000` | keeps only bit 15; the mask `0x8000` is \(2^{15}\), so it isolates GPIO 15 |
| `0x1000034c` | `33 d0` | `beq LAB_100003b6` | branches if the result is zero, that is, if GP15 is low |

![Before patch](task5_gpio_read_before.png)

![Branch before patch](task5_beq_before.png)

### Pull-up logic
GP15 uses the internal pull-up and the button connects the pin to ground. So when the button is not pressed, the pin is pulled up to 3.3 V and reads 1. When the button is pressed, the pin is connected to ground and reads 0.

### What the original code does
`beq` jumps when the masked value is 0, which means the button is pressed. The jump goes to `0x100003b6`, which sets the yellow LED (GPIO 18) high, waits, then sets it low again. That is the normal delivery cycle. When the button is not pressed, the value is not zero, the branch is not taken, and the code at `0x1000034e` sets the yellow LED low, so the pump does not deliver. So the original firmware delivers insulin while the emergency button is pressed, and stops when the button is released. That is exactly backwards.

### Patch
I inverted the condition by changing `beq` to `bne`. In Thumb, the conditional branch is `D` plus the condition code, and only the opcode byte changes.

| Address | Original bytes | Patched bytes | Original instruction | Patched instruction |
|---|---|---|---|---|
| `0x1000034c` | `33 d0` | `33 d1` | `beq LAB_100003b6` | `bne LAB_100003b6` |

I used the Bytes window method (C, edit the byte, D). After patching, the Listing shows `bne LAB_100003b6`. Now, when the button is released (pin = 1), the branch is taken and the pump delivers. When the button is pressed (pin = 0), the code falls through and the pump stops.

![After patch](task5_bne_after.png)

### How the bug killed patients
The emergency stop did the opposite of what it was built for. The firmware treated the button as active-high, but with the pull-up resistor the pin reads 1 when the button is not pressed and 0 when it is pressed. So when a caregiver pressed the button to stop an overdose, the pump kept running. When nobody touched it, the pump stopped delivering when it should have been running normally. On its own that is bad, but together with the other bugs it was deadly. The 150-unit cap allowed a dose three times too big, the wrong glucose constant made the reading look higher than it was, and the screen said "SAFE" for a dangerous dose. The patient had no warning, the caregiver had no way to stop the pump, and the emergency stop worked backwards.

## Task 6: Export, UF2 Conversion and Hardware Verification

### Export and conversion
I exported the patched program from Ghidra with File, Export Program, format Raw Bytes, to `C:\InfuSafe\FINAL-01_fixed.bin`. The file is 19,508 bytes, the same size as the original. I checked the patched locations with a short Python command, and they match the table below.

![Patched bytes check](task6_bin_verify.png)

Then I converted the file to UF2:

```
python uf2conv.py FINAL-01_fixed.bin --base 0x10000000 --family 0xe48bff59 --output FINAL-01_fixed.uf2
```

The first run failed because `uf2families.json` was missing next to `uf2conv.py`. I downloaded it from the Microsoft UF2 repository, ran the command again, and it wrote `FINAL-01_fixed.uf2` (39,424 bytes, start address `0x10000000`). That size is 77 blocks of 512 bytes, which holds the 19,508 bytes of firmware in 256-byte pieces.

![UF2 conversion](task6_uf2_conversion.png)

### Summary of all patches

| # | Bug | Address | Original bytes | Patched bytes | Original instruction or data | Patched instruction or data |
|---|---|---|---|---|---|---|
| 1a | MAX_SINGLE_DOSE compare | `0x10000398` | `96 2e` | `32 2e` | `cmp r6,#0x96` | `cmp r6,#0x32` |
| 1b | MAX_SINGLE_DOSE clamp | `0x1000039e` | `96 25` | `32 25` | `mov.cs r5,#0x96` | `mov.cs r5,#0x32` |
| 2 | GLUCOSE_CONVERSION | `0x100003f0` | `00 00 94 41` | `46 25 90 41` | float 18.5 | float 18.0182 |
| 3 | Display string | `0x10004108` | `53 41 46 45` | `57 41 52 4e` | `SAFE` | `WARN` |
| 4 | Emergency stop branch | `0x1000034c` | `33 d0` | `33 d1` | `beq LAB_100003b6` | `bne LAB_100003b6` |

### Hardware verification
I flashed `FINAL-01_fixed.uf2` by holding BOOTSEL, plugging in the Pico 2 and dropping the file onto the RP2350 drive. GP26 was left floating, as the assignment says.

![Test setup](hw_setup.jpeg)

Before (original firmware):

![Before](hw_before.jpeg)

After (patched firmware):

| Observation | Before | After | Bug |
|---|---|---|---|
| LCD status word | `SAFE Dose:` | `WARN Dose:` | #3 |
| LCD dose | 128 units | 50 units | #1 |
| Red LED | on | on, steady | expected, since 50 is above the 25-unit threshold |
| Yellow LED, button released | off | cycles on and off | #4 |
| Yellow LED, button pressed | cycles | stops (off) | #4 |

![Yellow LED on](hw_after_yellow_on.jpeg)

![Yellow LED off](hw_after_yellow_off.jpeg)

![Button held, yellow off](hw_after_button_pressed.jpeg)

I also recorded a video of the button test (not included in this repository). While I held the GP15 button, the yellow LED stayed off. When I released it, the yellow LED started cycling again.

Serial output (PuTTY, COM5, 115200):

Before, the dose was 128 to 133 units for glucose readings around 1,400 mg/dL:

![Serial before](hw_before_serial.png)

After, every reading prints `Dose: 50 units` and `Daily Total: 50`, so the clamp works:

![Serial after](hw_after_serial.png)

## Task 7: ARM Calling Convention (AAPCS)

AAPCS is the rulebook that ARM compilers follow when one function calls another. Knowing the rules let me read the code without any source or symbol names. These are the rules I used:

- The first four arguments go in registers r0, r1, r2 and r3. Anything after that goes on the stack.
- The return value comes back in r0.
- The registers r4 to r11 are callee-saved. A function that uses them has to save them with `push` first and restore them with `pop` at the end.
- `bl` puts the return address in lr, and a function returns with `bx lr` or by popping pc.

In Ghidra, this helped me in three ways:

1. When I looked at the calls in `main()`, I checked which of r0 to r3 were set just before each `bl`. A `movs r0,#...` or `movs r1,#...` right before a `bl` meant those values were the function's parameters. That told me roughly what each call was doing, for example setting up the LCD or the GPIO pins.
2. The value in r0 after a `bl` is the result. This helped me follow the glucose reading and the dose calculation. The dose value was kept in a callee-saved register (r5 and r6 in my listing), so it survived across the function calls in the loop.
3. Seeing `push {r4, r5, r6, lr}` at the top of a function told me it was a real function. It also told me which registers held its local variables, so I knew where to look for the dose compare (`cmp r6,#0x96`).

Without AAPCS, the registers would just look like random numbers. With it, I could tell parameters, return values and saved variables apart.

## Task 8: "The AI Wrote Bad Code" Defense

Saying "the AI wrote bad code" is not a valid defense, because the company shipped the product. Under FDA rules and ordinary product liability, the manufacturer is responsible for the safety of its device, whoever or whatever wrote the code. An AI code generator is a tool, just like a compiler or a library. A company can't blame a tool for a failure it was supposed to catch. It also can't blame the tool for a failure it chose not to test for.

Several human processes failed here. Nobody reviewed the code line by line. Requirements were not traced to the code, so a dose limit of 150 units, when the limit should have been 50, was never questioned. Unit tests did not check the glucose constant of 18.5 against the correct value of 18.0182. Nobody tested the warning text against a high dose, so "SAFE" was shown for a dangerous dose. Nobody tested the emergency stop on real hardware, so an inverted button check went out. A risk analysis should have identified an overdose as the worst hazard and demanded tests for it. Management also approved the release without that evidence.

The AI made mistakes, but people accepted them. The company is accountable for every one of those mistakes, and for each of the 23 deaths.

## Task 9: Secure Development Lifecycle

If I were designing the lifecycle for a medical device, I would add these three checks. Each one would have caught these bugs before release.

1. **Requirements-based testing with boundary values.** Every safety limit, such as the 50-unit maximum dose and the 25-unit warning threshold, would get its own automated test. The tests would feed in very high glucose values and check that the dose never goes above 50 and that the display says WARN. This would have caught Bug #1 (150 instead of 50) and Bug #3 (SAFE shown for a high dose).
2. **Independent code review plus static analysis.** A second engineer would review all AI-generated code against the specification, and a static analysis tool would flag suspicious constants and logic. A reviewer who checked the glucose formula would have seen 18.5 where the standard conversion factor is 18.0182 (Bug #2). A reviewer who checked the pull-up wiring would have seen that the button is active-low, so the stop logic was inverted (Bug #4).
3. **Hardware-in-the-loop testing and fault injection before release.** The final firmware would run on real hardware. Testers would press the emergency stop, disconnect the sensor and force extreme readings, and a documented sign-off would be needed before shipping. This is exactly what I did in Task 6, and it would have caught Bug #4 right away.
