The goal of this laboratory session is to gain practical experience with model verification and with the semantics of modeling languages.

## 🎯 Learning Outcomes

By the end of this session, you will be able to:

- Write requirements of a statechart model as verification cases
- Read the trace of a failing requirement and fix the model
- Understand how a library defines the semantics of a modeling language

## Notation

> [!TIP]
> The guide is annotated using the following notation.

Regular text: Information related to the laboratory.

💡 Extra insights about the current topic.

✏️ You should perform some specific exercise.

📋 **CHECK:** You should check something and write down your experience.

🔍 You should do some research to continue.

## Supplementary Materials

 - https://live.semantifyr.org
 - https://semantifyr.org/learn/frontends/gamma/
 - https://semantifyr.org/learn/language/lessons/

## Running example

In this lab session, we will verify a lift. A controller closes the door, waits three seconds, runs the motor for three seconds, then stops it and opens the door. The lift is modeled in Gamma, a statechart language. The door is the following statechart:

```
interface DoorCommands {
    out event open
    out event close
}

statechart Door [
    port controller : requires DoorCommands
] {
    timeout closing

    region Main {
        initial MainInitial

        state Open
        state Closing {
            entry / set closing := 2 s;
        }
        state Closed
    }

    transition from MainInitial to Open
    transition from Open to Closing when controller.close
    transition from Closing to Closed when timeout closing
    transition from Closed to Open when controller.open
}
```

* An **interface** declares events.
* The door receives them on its **port** `controller`, which `requires` the interface; the controller sends them on a port that `provides` it.
* A **region** is in one **state** at a time. Entering `Closing` sets the **timeout** `closing`; a state sets the timeout it waits for, so another state may set the same one.
* A **transition** fires on an event or a timeout, and may raise events after a `/`.

The **synchronous composite** `Lift` contains the three statecharts:

```
sync Lift [
    port buttons : requires Buttons
] {
    component controller : Controller
    component door : Door
    component motor : Motor

    bind buttons -> controller.buttons

    channel [ controller.door ] -o)- [ door.controller ]
    channel [ controller.motor ] -o)- [ motor.controller ]
}
```

* A `bind` leads a port outside, where the **environment** raises events. Unlike the inputs of a program, these are not given: the environment may raise any of them in any step, and the model checker considers every choice.
* A `channel` connects the ports of two components.

The lift runs in steps of one second, and each region takes at most one transition in a step. An event sent over a channel arrives in the next step.

## Task 0 - Preparations

The model of the lift has already been prepared for you.

- Open the model in Semantifyr Live: [▷Live](https://live.semantifyr.org/gamma#model=H4sIAAAAAAAAA6VVTY_TMBC951fMkZVoEXBrBQcKSCtRIbHHVQ_eZNK1SDzBcbtaof3v2GMndj4aKsip9bx5no_3kkbkP8UR4ZsszZ3B5m2WSWVQlyJH-HQyhlQLvzOwD50M4BmVgVxUVfaSpdDPRHpHdS1UMcVTg2pMUVGLjiNS7MkscLRGaDM5o8Zx2JjB_NECuA64Z1xD9n9OymiqKtSwAY2_TlJjO6g2O4S7jKzRcbvSpDpmfKjxKEnBXkgVYO6RShopKj6-9b-zPsjVwPeu53i088QJj3tsI_oZ3kCL_dWw-QDvoN32uJcZJiwyH_LFa6FaW4ittdRUp5WBoVjNGOcCDtDV9vRo_8ehrf2e5jK7jJCMhc8dT_FSqsWHuiZ3slyGa2Vt_H2vAwn1i_3nHd5ZfTVhzvH0x0mprrPrpp_yjKEh5mCBeDKPKP1xcpcR75hJnnhkF2eXTPQhmD0ZZ_D_6wgqnL020Gg6y2JkpARW87oS3PxiOq08CdvTfzvutqhw3nH8UrjsunC9c937JdftbTOL9l0muk4rfRdjnAskTuWeeNlhcWv3VraFaCFb5EV5826X3MssljS0NnBw101HyUv1YpznDCShievIqNmmFTvrb1muzyrnj9J1Eu0llVPdkOIvTPqGiJIfoYKg3RxGkU7DLF2_ugepir6I1cfUZuHU46zNlMIK7lME33SAFd2sbMDvJ5Z4uJzoC-kz_eQGqXZeZ9SylLngbeSi9V_0nVB2KQhU-ln6GX35Cq-8oj2XU-A6vEpuLNkfbwRhLxQIAAA).
- The model contains one verification case:
```
verification case LiftCanMove of Lift {
    EF (state motor.Main.Running)
}
```
- `EF` asks whether some execution reaches a state where the condition holds. `state motor.Main.Running` holds when region `Main` of component `motor` is in state `Running`.
- Run it with the ▶ button (*Run this case*) at the end of its row in the *Verification cases* list, shown when the row is hovered. Observe its trace in the *Gamma trace* view.

📋 **CHECK:** Check that `LiftCanMove` is Passed.

## Task 1 - Verifying the Lift

### ✏️ The environment

- Find the port of the `Lift` that leads outside, and its events.
- Observe in the `act` blocks of the trace of `LiftCanMove` what the environment did.

📋 **CHECK:** Check that the environment raises `call`. Why does the door start closing only in the next step?

### ✏️ An "always" requirement

`AG` states that a condition holds in every reachable state. Conditions are combined with `not`, `and` and `or`; `not a or b` reads "if a, then b".

- Add a verification case `DoorClosedWhileMoving` for the requirement that the door is closed whenever the motor runs, and run it.

💡 The editor closes a brace on its own when you type `{`. In the Semantifyr Language it also shows grey hints in the code, such as `[1]` after a type, which are not part of the model.

📋 **CHECK:** Check that `DoorClosedWhileMoving` is Passed. Why is there no trace?

- The model should look like this: [▷Live](https://live.semantifyr.org/gamma#model=H4sIAAAAAAAAA6VVTY_TMBC951fMcVeiRcCtFUhQPrQSFRJ74LDqwZtMWovEExy3qxXa_449dmI3TUO1m1PiefPm8zmNyH-LLcJ3WZpbg82bLJPKoC5FjvBpbwypFv5mYB_aG8ADKgO5qKrsKUuhn4n0iupaqOIUTw2qIUVFLTqOSLEmM8HRGqHNyRk1jsPaDOY7C-A84I5xDdnvnJTRVFWoYQEa_-ylxvYo22wTYhlZo-N2qUm1zfhQ41aSgrWQKsDcI5U0UlR8fOPfs97I2cCPruZ4tPLECY97bCH6EV5Di31oWLyHt9Aue9zTCBMWmTf55LVQrU3E5lpqqtPMwFDMZohzBgfocnvY2e_YtLmf05hn5xGcsfC-wy6ec7X4kNdJTF6X47Hybvx_rkcr1A_22TO8tfvVhD7H0597pbrKLut-yjOEBpuDBeKTfsTVHzp3HjHGiPOJRlaxd0lH74PYk3YG_b-KoMLJawGNpoMsBkJKYDWPK8GND6bblQdha3qx4m6KCscVx5fCedWF8E5176ZUt7bFTMp3muiyXemrGOKcIVEq18TDDoObu1vZJqKFbJEH5cW7nFIvs1jSUNqRgrtqOkoeql_Gcc5AEoq4jIyaZZqxk_6S1_VR5fxTumxF-5XKqW5I8R8mvSHiyg9QYaFdHwaWbod5df3o7qUq-iRmH1KZhVOPszJTCiu4SxEcaQMzup5Zg59PTHFz3tEn0nv6zh252n4dUMtS5oKnkYs2_JH5ov21kxWG4VDpu-q79fEbXCkyYb89s9vHeXex2MDexvmyyXNejwd13CuhbDAchPryFa7OhXFk_wAL2pRpiQgAAA).

### ✏️ The light curtain

A light curtain reopens the closing door on an obstacle from the environment.

- Add a `DoorSensor` interface with an `obstacle` event.
- Extend the `Door` with a `sensor` port and a `Reopened` state, entered from `Closing` on an obstacle and left for `Closing` two seconds later.
- Lead the sensor outside the `Lift` through a `doorSensor` port.

📋 **CHECK:** Check that `LiftCanMove` is still Passed.

- The model should look like this: [▷Live](https://live.semantifyr.org/gamma#model=H4sIAAAAAAAAA61WTW_bMAy9-1fo2AJLBnS3BhuwZR8osGDActih6EGxmUSYLXqykqIY-t9HUbKtyI4XdPOpMclHPvKRbi3zn3IH4qva2rWF-ibLlLZgtjIH8eFgLepG_M4EPXiwAo6grchlWWbPsedHRLMG3aAZOOOmsTIvYRiwxKqSuhjiYw06TVlik0Cs0E5gUFJjB--wdhhks5DvyYHrEPfsVyP9bjyJW2Hg10EZaCJqr3q3HLU1WJYwcG0Lyh5CSVZV4EpwDJTeZfzSwE6hFiupdHBzj9LKKlny6zv_d9YZuWjxrW1N_2rpgSMc9xBf8yReE6Eutbh9K25Es-j8nhOk7-A6D8V_gHJFQZF5k--DkbohTkR7a7CKSQqLPbHUzxmcQ0vzcU-_-_7PvTLGItuIEEy8ODYdyF9Cu6ZwsNfHvBP1WHAXkVZ9aWYfysRTtrwapxLmPYg1PC7Ok3Xp1PliIa5pl-ow4UhBB61bZpfNPcZJXYONp-CBB_3o13wwhRDR5xgJHtyDZd-7qKObcAijdobbGN2EAvlw1AaPqkiuQeRW8bgiv_HBtFp5lMTpn8_GXRG0OjgbfADP73tI7_b9zdS-r4jM5A2aBrpMKx2L1M8Zom1jTjzsMLi5-2JRIUaqBnhQ_mwsppafUQg0UDvZ4JZNC8lD9WIcxwwggcRlYFgv4ord6i9Yrk865w_2iyS6nvjCderLsapR84c3Pib9diReQfsOKbG0cmeV-ylvlC66emfv4o0Mb3u3qGLy5D74E-yhaGm1hlLcxyBczIOY4fWMDH7aPYuH84G-1i7Sz-EklLp_BKO2Kpc821w24X8ZPts_9qqEMGrc-hn5hr7_Iq402rAtHtmpe96eKUrsbVwvmzzm9XhSh72UmpJBkurTZ3F1Lo0D-wPOtv3W8wkAAA).

### ✏️ The trace

- Run `DoorClosedWhileMoving` again, and observe its trace in the *Gamma trace* view.

📋 **CHECK:** Check that `DoorClosedWhileMoving` is Failed, and in the last step the motor runs while the door is not `Closed`. Is the model wrong, or the requirement?

### ✏️ Can it ever happen?

- Add a verification case `CanSetOffWithDoorOpen`: the controller can be `Moving` while the door is not `Closed`.
- Run it.

📋 **CHECK:** Check that `CanSetOffWithDoorOpen` is Passed. In which state is the door at the end of its trace?

- The model should look like this: [▷Live](https://live.semantifyr.org/gamma#model=H4sIAAAAAAAAA61WTW_bMAy9-1fo2AJLBnS3BhuwZR8osKDAcuihyEGx6USYI3qykqIY-t9HUbKtyE4WdPOpkchHPvKRai3zn3ID4rsq7dJCfZNlSlswpcxBfNpbi7oRvzNBH-6tgANoK3JZVdlLbPkZ0SxBN2gGxrhurMwrGDrMcbeTuhjiYw06DVlhk0As0J7BoKDGDs6wdhh0ZyHfkgHnIR7Zrkb63XgSt8LAr70y0ETU3vRmOWprsKpgYNomlK1CSlbtwKXgGCi9yfjQwEahFgupdDBzn9LKKlnx8Z3_O-suOWlx35amP5p74AjHfcTXPIu3RKgLLW7fixvRzDq7lwTpB7jKQ_EfoFxSUGT-ytfBSN0QJ6JdGtzFJIXFnlhq5y6cQUvzaUu_-_pPvTLGPFuP4Ey82DdtyF9cu6Kws9fHtBP1mHPnkWZ9aWTvysRTtjwaxxLmOYg1PC7Oo3Hp1PlqIS5plurQ4UhBe61bZpf1PcZJTcMdd8EDD-rRj_mgC8GjjzHiPNgH8752UUXXYRFG5Qy7MdoJBfLiqA0eVJFsg8hsx-2K7MYb02rlSRKnf14bd0XQ6mBt8AI8Pe8hvJv3d-fmfUFkzu6g80CXaaVjkdq5i2jamBM3OzRu6l4sSsRI1QA3yq-N2bnhZxQCDdSOJrhl00JyU70YxzEDSCBxGRjWszhjN_ozluuzzvnBfpVEl2deuE59Oe5q1Pzwxsukn47EKmjfISU3rdxZ5b7La6WLLt_Jh3giw2lvFmVMllwHv4I9FA2t1lCJxxiEk1mJCV5P6MJ3u2exOu3oc-08fR-OXKn6BzCqVLnk3uayCf_L8Np-2KoKQqux9D3yBf34TVxptGFaPLJT97RdUxTY33G-fOUxr8eDOuy51BQMklBfvoqrU2FOgBHQEux9WT4ou3V0-O05BRtVjLEDYVpfoqc4RuMPibPEBG0KAAA).

### ✏️ The fix

An `in` event is sent by the statechart that `requires` the interface. For example, a kettle reports to a cook that the water has boiled:

```
interface Kettle {
    out event boil
    in event boiled
}
```

The kettle raises it on its `cook` port:

```
    transition from Heating to Off when timeout heating / raise cook.boiled;
```

The cook waits for it on its `kettle` port:

```
    transition from Waiting to Pouring when kettle.boiled
```

The problem is somewhere in the `Controller`. Find and fix it!

- Run the verification cases one by one.

📋 **CHECK:** Check that `DoorClosedWhileMoving` and `LiftCanMove` are Passed, and `CanSetOffWithDoorOpen` is Failed. Why does `LiftCanMove` have to stay Passed?

- One possible solution: [▷Live](https://live.semantifyr.org/gamma#model=H4sIAAAAAAAAA61WTW_bMAy9-1fo2AJLBmy3BhuwZh8osKDAcuih6EGx5USYLXqykqIY-t9HUbKkyE5WdMspEcknPvKRSsfLn3wr2HdZm6KQyghd81Kw670xoHr2u2D4gb1h4iCUYSVvmuI59fwMoNdC9aBHzrDpDS8bMQ5YQttyVY3xoRMqv7KBXtCZVOlRdQy7AnMGFxPRZnQGncVAmxHlDh0oN3ZPfh3g794Ru2Ja_NpLLfqE7pvoVoIyGppGjFyHhIoHn5KRrbApWApSbQs61GIrQbEVR4bOzdGVRvKGjm_c9yIYKWl2O5QrHi0dcIJjP8hXP7G3SChcza4-sHesXwS_5wzph7DdENV_gFq6hjmTq4PmqkdOSLvW0KYkmYFILPezBusw0Hzc4e9Y_3lUSx45RPhg5EWxWUOQmOayFyPMavE31FAvwnXSmYcZmAoOETmhXCWnbnahVJO8EDRJx-qmEUnlPa3bo0kKwn21Rtc4Zp1vfiKuvVIDs5dJIsXJXb2NuuCAR_WIG2DUBR8R75gIHq2KZaxdUtGN35tJOf0qTdZFBbRTOg0HWWWLInFrqV2J33RjBq08cuT0zxvlpvJaHW0Um2VmWWFiZ1eNz8nuh_fj_fCyvoeMcj9rSCaHdjc1zjdhbh-rMM-26G6Szw4yoSCop0Z4MbQKcNQcJ6ppPA_gCRyP9VCWHAy6RZqtHeEFye5JlfREv0pq6zOPWFBRCW0Hih7XdClElWdeXsNBFNEyyJbU6jq8kaoK-c4-ppPlT6NbkjF6Uh3cKnVQOHxKiYbdpyCUzAObweUMDa5dkcXD6UCXa4h0fTgKxeofhJa1LDn1tuS9_wtDerjbyUb4VkPteuQK-ukbu1Bg_KQ4ZKvs-bBu8GJno3zJ5DAvpy-12Euu8DKRXfXlK7s4dc0JMARaC3Nb13fS7CwdekNOwSYVI2xPGNcQixSnaPwBd2PZ6V8KAAA).

## Task 2 - The Semantifyr Language

What a Gamma statechart does in a step is defined by a library in the Semantifyr Language. We will learn the language from its lessons, and run their verification cases one by one.

### ✏️ Modeling and Verification

- Read the sections *Running example* to *Modeling the junction* of the lesson [Modeling and Verification](https://semantifyr.org/learn/language/lessons/modeling-and-verification/).
- Open the state of the lesson in which the junction is written and `NeverBothGreen` fails: [▷Live](https://live.semantifyr.org/language/modeling-and-verification-step3).
- Solve the rest of the lesson.

📋 **CHECK:** Check that `NeverBothGreen` is Failed on the opened state and Passed with your guard, and that at the end all three verification cases are Passed. What does a guard on "not green" let through?

### ✏️ Semantic Libraries

- Open the lesson [Semantic Libraries](https://semantifyr.org/learn/language/lessons/semantic-libraries/), and solve its tasks up to and including the pedestrian light.

📋 **CHECK:** Check that `LightCanTurnGreen` and `PedestriansCanWalk` are Passed.

### ✏️ Semantic Variants

- Open the state of the lesson [Semantic Variants](https://semantifyr.org/learn/language/lessons/semantic-variants/) in which `System` steps one part at a time: [▷Live](https://live.semantifyr.org/language/semantic-variants-step1). Its `init` starts every part with `inline for`.
- Change `System` so that every part steps in every step, one after the other, and run the verification cases.

📋 **CHECK:** Check that every verification case is Passed. Why are the lights never green together?

- Open the final state of the lesson, where all parts choose their transitions, then move at once: [▷Live](https://live.semantifyr.org/language/semantic-variants). Run its verification cases.

📋 **CHECK:** Check that `NeverBothGreen`, `NorthGreenOnlyWhileEastRed` and `WalkOnlyWhileEastRed` are Failed, and `NorthCanTurnGreen` and `PedestriansCanWalk` are Passed. The two states differ only in the classes of the library: why do the requirements fail now?

## Optional Tasks

- Solve the rest of [Semantic Libraries](https://semantifyr.org/learn/language/lessons/semantic-libraries/).
- Build the synchronous composition yourself, as [Semantic Variants](https://semantifyr.org/learn/language/lessons/semantic-variants/) describes.
- Solve the tasks of [Extending the Library](https://semantifyr.org/learn/language/lessons/extending-the-library/).
- In the fixed lift, add a verification case `MotorRunsOnlyWhileMoving`: the motor runs only while the controller is `Moving`. Check that it is Failed. Is the model wrong, or the requirement?
