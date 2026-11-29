# Uebung_154_AX: Bumpless manual/auto switching CTRL_PID_AR, simulated PT1 plant

This article describes the 4diac IDE sub-application Uebung_154_AX (Bumpless manual/auto switching CTRL_PID_AR, simulated PT1 plant).

----

![Uebung_154_AX_network](./Uebung_154_AX_network.svg)

## Objective of the Exercise

The main objective of this exercise is to implement the following requirement: **Bumpless manual/auto switching CTRL_PID_AR, simulated PT1 plant**

-----

## Description and Components

The exercise consists of the sub-application Uebung_154_AX.SUB, which uses the following function block structure:

### Instantiated Function Blocks (FBs)

- **CTRL_PID**: Instance of type OSCAT_adapter::Control::CTRL_PID_AR.
- **LIT_SET**: Instance of type adapter::types::unidirectional::AR::initval::initval_AR.
  - Parameter INIT_VAL = 50.0
- **LIT_SUP**: Instance of type adapter::types::unidirectional::AR::initval::initval_AR.
  - Parameter INIT_VAL = 0.0
- **LIT_OFS**: Instance of type adapter::types::unidirectional::AR::initval::initval_AR.
  - Parameter INIT_VAL = 0.0
- **LIT_KP**: Instance of type adapter::types::unidirectional::AR::initval::initval_AR.
  - Parameter INIT_VAL = 1.0
- **LIT_TN**: Instance of type adapter::types::unidirectional::AR::initval::initval_AR.
  - Parameter INIT_VAL = 2.0
- **LIT_TV**: Instance of type adapter::types::unidirectional::AR::initval::initval_AR.
  - Parameter INIT_VAL = 0.0
- **LIT_LL**: Instance of type adapter::types::unidirectional::AR::initval::initval_AR.
  - Parameter INIT_VAL = 0.0
- **LIT_LH**: Instance of type adapter::types::unidirectional::AR::initval::initval_AR.
  - Parameter INIT_VAL = 100.0
- **E_RESTART**: Instance of type events::init::INIT.
- **SPERRE**: Instance of type iec61499::events::E_T_FF.
- **MAN**: Instance of type adapter::events::unidirectional::AX_T_FF.
- **Y**: Instance of type adapter::conversion::unidirectional::AR_R_TO_REAL.
- **DIFF**: Instance of type adapter::conversion::unidirectional::AR_R_TO_REAL.
- **LIM_TO_AX**: Instance of type adapter::conversion::unidirectional::AB_TO_AX.
- **LIM**: Instance of type adapter::conversion::unidirectional::AX_X_TO_BOOL.
- **DigitalInput_MAN_I1**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I1
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **DigitalInput_RST_I2**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I2
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **DigitalInput_SPERRE_I3**: Instance of type logiBUS::io::DI::logiBUS_IE.
  - Parameter QI = TRUE
  - Parameter Input = Input_I3
  - Parameter InputEvent = BUTTON_SINGLE_CLICK
- **E_CYCLE**: Instance of type iec61499::events::E_CYCLE.
  - Parameter DT = T#100ms
- **STRECKE_SPERRE**: Instance of type iec61131::selection::F_SEL.
  - Parameter IN1 = REAL#0.0
- **STRECKE_PT1**: Instance of type OSCAT::Basic::POUs::Engineering::Control::FT_PT1.
  - Parameter TM = T#5s
  - Parameter K = 1.0
- **ACT_TO_AR**: Instance of type adapter::conversion::unidirectional::AR_REAL_TO_R.
- **LIT_M_I**: Instance of type adapter::types::unidirectional::AR::initval::initval_AR.
  - Parameter INIT_VAL = 40.0

-----

## Sequence and expected behavior (from the comment in the network)

- Test of bumpless manual/auto switching (CTRL_PID_AR, OSCAT fix #385)
- Simulated plant: PT1 (5 s) from Y, clock 100 ms, starts by itself.
- I1 = manual/auto (start: auto), I2 = RST integrator, I3 = block output (the plant gets 0).
- Manual value M_I: 40 (fixed, LIT_M_I). Watch: Y.IN, STRECKE_PT1.out (actual value), DIFF.IN, LIM.IN.
- (1) I1 manual: Y = M_I. I1 auto: Y does not jump, the control continues from M_I.
- (2) Start in auto: Y starts at 50 (KP*DIFF), it does not first ramp up to LH.
- (3) Counter-check: press I2 in auto -> integrator 0, Y jumps to KP*DIFF.
- (4) Windup: block with I3 -> actual value falls, Y runs up to LH (100), LIM = TRUE. Solution in the project: RST on rising enable.

Note: The exercise has not been tested on hardware yet. The description comes from the sub-application and its comment, the behavior is to be read as expected.

-----

## Summary

Exercise Uebung_154_AX demonstrates the modular IEC 61499 architecture in 4diac IDE.
