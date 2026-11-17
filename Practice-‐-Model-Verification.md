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
* The door receives them on its **port** `controller`, which requires the interface; the controller sends them on a port that provides it.
* A **region** is in one **state** at a time. Entering Closing sets the **timeout** closing. Timeouts belong to the statechart, so several states can set and wait for the same one.
* A **transition** fires on an event or a timeout, and may raise events after a `/`.

The **synchronous composite** Lift contains the three statecharts:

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

* A **bind** leads a port outside, where the **environment** raises events. Unlike the inputs of a program, these are not given: the environment may raise any of them in any step, and the model checker considers every choice.
* A **channel** connects the ports of two components.

The lift runs in steps of one second, and each region takes at most one transition in a step. An event sent over a channel arrives in the next step.

## Task 0 - Preparations

The model of the lift has already been prepared for you. Open [the model](https://live.semantifyr.org/gamma#model=H4sIAAAAAAAAA6VVTY_TMBC951fMkZVoEXBrBQcKSCtRIbHHVQ_eZNK1SDzBcbtaof3v2GMndj4aKsip9bx5no_3kkbkP8UR4ZsszZ3B5m2WSWVQlyJH-HQyhlQLvzOwD50M4BmVgVxUVfaSpdDPRHpHdS1UMcVTg2pMUVGLjiNS7MkscLRGaDM5o8Zx2JjB_NECuA64Z1xD9n9OymiqKtSwAY2_TlJjO6g2O4S7jKzRcbvSpDpmfKjxKEnBXkgVYO6RShopKj6-9b-zPsjVwPeu53i088QJj3tsI_oZ3kCL_dWw-QDvoN32uJcZJiwyH_LFa6FaW4ittdRUp5WBoVjNGOcCDtDV9vRo_8ehrf2e5jK7jJCMhc8dT_FSqsWHuiZ3slyGa2Vt_H2vAwn1i_3nHd5ZfTVhzvH0x0mprrPrpp_yjKEh5mCBeDKPKP1xcpcR75hJnnhkF2eXTPQhmD0ZZ_D_6wgqnL020Gg6y2JkpARW87oS3PxiOq08CdvTfzvutqhw3nH8UrjsunC9c937JdftbTOL9l0muk4rfRdjnAskTuWeeNlhcWv3VraFaCFb5EV5826X3MssljS0NnBw101HyUv1YpznDCShievIqNmmFTvrb1muzyrnj9J1Eu0llVPdkOIvTPqGiJIfoYKg3RxGkU7DLF2_ugepir6I1cfUZuHU46zNlMIK7lME33SAFd2sbMDvJ5Z4uJzoC-kz_eQGqXZeZ9SylLngbeSi9V_0nVB2KQhU-ln6GX35Cq-8oj2XU-A6vEpuLNkfbwRhLxQIAAA) in Semantifyr Live. It contains one verification case:

```
verification case LiftCanMove of Lift {
    EF (state motor.Main.Running)
}
```

EF asks whether some execution reaches a state where the condition holds. Here it holds when region Main of the motor is in state Running. Run the case with the ▶ button (*Run this case*), shown at the end of its row in the *Verification cases* list when the row is hovered, and observe its trace in the *Gamma trace* view.

📋 **CHECK:** Check that LiftCanMove is Passed.

## Task 1 - Verifying the Lift

A model checker considers every execution of the model, so first we should know what can differ between two executions. Find the port of the lift that leads outside, and observe in the `act` blocks of the previous trace what the environment did through it.

📋 **CHECK:** The environment raises the call event. Why does the door start closing only in the next step?

The lift must not move with its door open. This is an "always" requirement: AG states that a condition holds in every reachable state. Conditions are combined with not, and and or, so "if a, then b" is written as "not a or b". Add a verification case `DoorClosedWhileMoving` stating that the door is closed whenever the motor runs, and run it.

💡 The editor closes a brace on its own when you type `{`. In the Semantifyr Language it also shows grey hints in the code, such as `[1]` after a type, which are not part of the model.

📋 **CHECK:** The case is Passed. Why is there no trace?

Your model should now look like [this one](https://live.semantifyr.org/gamma#model=H4sIAAAAAAAAA6VVTY_TMBC951fMcVeiRcCtFUhQPrQSFRJ74LDqwZtMWovEExy3qxXa_449dmI3TUO1m1PiefPm8zmNyH-LLcJ3WZpbg82bLJPKoC5FjvBpbwypFv5mYB_aG8ADKgO5qKrsKUuhn4n0iupaqOIUTw2qIUVFLTqOSLEmM8HRGqHNyRk1jsPaDOY7C-A84I5xDdnvnJTRVFWoYQEa_-ylxvYo22wTYhlZo-N2qUm1zfhQ41aSgrWQKsDcI5U0UlR8fOPfs97I2cCPruZ4tPLECY97bCH6EV5Di31oWLyHt9Aue9zTCBMWmTf55LVQrU3E5lpqqtPMwFDMZohzBgfocnvY2e_YtLmf05hn5xGcsfC-wy6ec7X4kNdJTF6X47Hybvx_rkcr1A_22TO8tfvVhD7H0597pbrKLut-yjOEBpuDBeKTfsTVHzp3HjHGiPOJRlaxd0lH74PYk3YG_b-KoMLJawGNpoMsBkJKYDWPK8GND6bblQdha3qx4m6KCscVx5fCedWF8E5176ZUt7bFTMp3muiyXemrGOKcIVEq18TDDoObu1vZJqKFbJEH5cW7nFIvs1jSUNqRgrtqOkoeql_Gcc5AEoq4jIyaZZqxk_6S1_VR5fxTumxF-5XKqW5I8R8mvSHiyg9QYaFdHwaWbod5df3o7qUq-iRmH1KZhVOPszJTCiu4SxEcaQMzup5Zg59PTHFz3tEn0nv6zh252n4dUMtS5oKnkYs2_JH5ov21kxWG4VDpu-q79fEbXCkyYb89s9vHeXex2MDexvmyyXNejwd13CuhbDAchPryFa7OhXFk_wAL2pRpiQgAAA).

A light curtain reopens the closing door on an obstacle from the environment.

- Add a `DoorSensor` interface with an `obstacle` event.
- Extend the door with a `sensor` port and a `Reopened` state, entered from Closing on an obstacle and left for Closing two seconds later.
- Lead the sensor outside the lift through a `doorSensor` port.

📋 **CHECK:** LiftCanMove is still Passed.

Your model should now look like [this one](https://live.semantifyr.org/gamma#model=H4sIAAAAAAAAA61WTW_bMAy9-1fo2AJLBnS3BhuwZR8osGDActih6EGxmUSYLXqykqIY-t9HUbKtyI4XdPOpMclHPvKRbi3zn3IH4qva2rWF-ibLlLZgtjIH8eFgLepG_M4EPXiwAo6grchlWWbPsedHRLMG3aAZOOOmsTIvYRiwxKqSuhjiYw06TVlik0Cs0E5gUFJjB--wdhhks5DvyYHrEPfsVyP9bjyJW2Hg10EZaCJqr3q3HLU1WJYwcG0Lyh5CSVZV4EpwDJTeZfzSwE6hFiupdHBzj9LKKlny6zv_d9YZuWjxrW1N_2rpgSMc9xBf8yReE6Eutbh9K25Es-j8nhOk7-A6D8V_gHJFQZF5k--DkbohTkR7a7CKSQqLPbHUzxmcQ0vzcU-_-_7PvTLGItuIEEy8ODYdyF9Cu6ZwsNfHvBP1WHAXkVZ9aWYfysRTtrwapxLmPYg1PC7Ok3Xp1PliIa5pl-ow4UhBB61bZpfNPcZJXYONp-CBB_3o13wwhRDR5xgJHtyDZd-7qKObcAijdobbGN2EAvlw1AaPqkiuQeRW8bgiv_HBtFp5lMTpn8_GXRG0OjgbfADP73tI7_b9zdS-r4jM5A2aBrpMKx2L1M8Zom1jTjzsMLi5-2JRIUaqBnhQ_mwsppafUQg0UDvZ4JZNC8lD9WIcxwwggcRlYFgv4ord6i9Yrk865w_2iyS6nvjCderLsapR84c3Pib9diReQfsOKbG0cmeV-ylvlC66emfv4o0Mb3u3qGLy5D74E-yhaGm1hlLcxyBczIOY4fWMDH7aPYuH84G-1i7Sz-EklLp_BKO2Kpc821w24X8ZPts_9qqEMGrc-hn5hr7_Iq402rAtHtmpe96eKUrsbVwvmzzm9XhSh72UmpJBkurTZ3F1Lo0D-wPOtv3W8wkAAA).

A new feature can break a requirement that held before. Run DoorClosedWhileMoving again, and observe its trace.

📋 **CHECK:** The case is Failed, and in the last step the motor runs while the door is not Closed. Is the model wrong, or the requirement?

A verification case can also ask whether something can happen at all. Add a verification case `CanSetOffWithDoorOpen` stating that the controller can be Moving while the door is not Closed, and run it.

📋 **CHECK:** The case is Passed. In which state is the door at the end of its trace?

Your model should now look like [this one](https://live.semantifyr.org/gamma#model=H4sIAAAAAAAAA61WTW_bMAy9-1fo2AJLBnS3BhuwZR8osKDAcuihyEGx6USYI3qykqIY-t9HUbKtyE4WdPOpkchHPvKRai3zn3ID4rsq7dJCfZNlSlswpcxBfNpbi7oRvzNBH-6tgANoK3JZVdlLbPkZ0SxBN2gGxrhurMwrGDrMcbeTuhjiYw06DVlhk0As0J7BoKDGDs6wdhh0ZyHfkgHnIR7Zrkb63XgSt8LAr70y0ETU3vRmOWprsKpgYNomlK1CSlbtwKXgGCi9yfjQwEahFgupdDBzn9LKKlnx8Z3_O-suOWlx35amP5p74AjHfcTXPIu3RKgLLW7fixvRzDq7lwTpB7jKQ_EfoFxSUGT-ytfBSN0QJ6JdGtzFJIXFnlhq5y6cQUvzaUu_-_pPvTLGPFuP4Ey82DdtyF9cu6Kws9fHtBP1mHPnkWZ9aWTvysRTtjwaxxLmOYg1PC7Oo3Hp1PlqIS5plurQ4UhBe61bZpf1PcZJTcMdd8EDD-rRj_mgC8GjjzHiPNgH8752UUXXYRFG5Qy7MdoJBfLiqA0eVJFsg8hsx-2K7MYb02rlSRKnf14bd0XQ6mBt8AI8Pe8hvJv3d-fmfUFkzu6g80CXaaVjkdq5i2jamBM3OzRu6l4sSsRI1QA3yq-N2bnhZxQCDdSOJrhl00JyU70YxzEDSCBxGRjWszhjN_ozluuzzvnBfpVEl2deuE59Oe5q1Pzwxsukn47EKmjfISU3rdxZ5b7La6WLLt_Jh3giw2lvFmVMllwHv4I9FA2t1lCJxxiEk1mJCV5P6MJ3u2exOu3oc-08fR-OXKn6BzCqVLnk3uayCf_L8Np-2KoKQqux9D3yBf34TVxptGFaPLJT97RdUxTY33G-fOUxr8eDOuy51BQMklBfvoqrU2FOgBHQEux9WT4ou3V0-O05BRtVjLEDYVpfoqc4RuMPibPEBG0KAAA).

To fix the model, we need one more element of Gamma. An `in` event is sent by the statechart that requires the interface. For example, a kettle reports to a cook that the water has boiled:

```
interface Kettle {
    out event boil
    in event boiled
}
```

The kettle raises it on its cook port:

```
    transition from Heating to Off when timeout heating / raise cook.boiled;
```

The cook waits for it on its kettle port:

```
    transition from Waiting to Pouring when kettle.boiled
```

The problem is somewhere in the `Controller`. Find and fix it! Then run the verification cases one by one.

📋 **CHECK:** DoorClosedWhileMoving and LiftCanMove are Passed, and CanSetOffWithDoorOpen is Failed. Why does LiftCanMove have to stay Passed?

Here is [one possible solution](https://live.semantifyr.org/gamma#model=H4sIAAAAAAAAA61WTW_bMAy9-1fo2AJLBmy3BhuwZh8osKDAcuih6EGx5USYLXqykqIY-t9HUbKkyE5WdMspEcknPvKRSsfLn3wr2HdZm6KQyghd81Kw670xoHr2u2D4gb1h4iCUYSVvmuI59fwMoNdC9aBHzrDpDS8bMQ5YQttyVY3xoRMqv7KBXtCZVOlRdQy7AnMGFxPRZnQGncVAmxHlDh0oN3ZPfh3g794Ru2Ja_NpLLfqE7pvoVoIyGppGjFyHhIoHn5KRrbApWApSbQs61GIrQbEVR4bOzdGVRvKGjm_c9yIYKWl2O5QrHi0dcIJjP8hXP7G3SChcza4-sHesXwS_5wzph7DdENV_gFq6hjmTq4PmqkdOSLvW0KYkmYFILPezBusw0Hzc4e9Y_3lUSx45RPhg5EWxWUOQmOayFyPMavE31FAvwnXSmYcZmAoOETmhXCWnbnahVJO8EDRJx-qmEUnlPa3bo0kKwn21Rtc4Zp1vfiKuvVIDs5dJIsXJXb2NuuCAR_WIG2DUBR8R75gIHq2KZaxdUtGN35tJOf0qTdZFBbRTOg0HWWWLInFrqV2J33RjBq08cuT0zxvlpvJaHW0Um2VmWWFiZ1eNz8nuh_fj_fCyvoeMcj9rSCaHdjc1zjdhbh-rMM-26G6Szw4yoSCop0Z4MbQKcNQcJ6ppPA_gCRyP9VCWHAy6RZqtHeEFye5JlfREv0pq6zOPWFBRCW0Hih7XdClElWdeXsNBFNEyyJbU6jq8kaoK-c4-ppPlT6NbkjF6Uh3cKnVQOHxKiYbdpyCUzAObweUMDa5dkcXD6UCXa4h0fTgKxeofhJa1LDn1tuS9_wtDerjbyUb4VkPteuQK-ukbu1Bg_KQ4ZKvs-bBu8GJno3zJ5DAvpy-12Euu8DKRXfXlK7s4dc0JMARaC3Nb13fS7CwdekNOwSYVI2xPGNcQixSnaPwBd2PZ6V8KAAA).

## Task 2 - The Semantifyr Language

What a Gamma statechart does in a step is defined by a library in the Semantifyr Language. We will learn the language from its lessons, and run their verification cases one by one.

### Modeling and Verification

Read the sections *Running example* to *Modeling the junction* of the lesson [Modeling and Verification](https://semantifyr.org/learn/language/lessons/modeling-and-verification/). Then open [the state](https://live.semantifyr.org/language#model=H4sIAAAAAAAC_52UT0vDQBDF7_kUz4toKXoPCGpRQcSDiOJx3Uya1e2ObLYtIv3uzu7SWmtaowMJ-TPzftk3OzkeDAoMcIaXqdPBsAPXCHOGZ1W1Q5DSDeYmNFAIXtW10bBm3AQoV8mzllzLHrUcc2WCcWNo5aVwwhVZSxUq40kH-w4j2o6grWrbowi9byihkl6LiuE4wDK_QoVM5tCQxzuFWHBcFOSmE9zE_BFbYX4UkLijapgungTJ83x95YncsFgURSLiernAXDNTXnA-NOW6XnmydleWIrxKJtWGvrlJeKT8Y7akxDOzjQW1si19k9yeldI8VVQbsU3MX356jEbNWB9scA43Xn_X_3qrGzaa1tRiiEfTCWVJnPxYG_b3sRUXIxdumJKasEpbYNWyPtRU3AOSu_5fSq7ugVk2eDcjer7Fvm3tiJHK_mleF7LDuy5Eb-u6GF3OdUF2GLco8lmm9PSBvJHfi4pDOlIyAHlub_Omc_dT79KqUG7O8pvntzVRT0FycXGJX_fVbjLNyJ_LL-hP2LMr7O3gLjfCLx_1CTD6CU-YBQAA) in which the junction is written and NeverBothGreen fails, and solve the rest of the lesson.

📋 **CHECK:** NeverBothGreen is Failed on the opened state and Passed with your guard, and at the end all three verification cases are Passed. What does a guard on "not green" let through?

### Semantic Libraries

In the first lesson the junction spelled out every step of both lights. A library describes once how a statechart runs, so a light only lists its states and transitions. Open the lesson [Semantic Libraries](https://semantifyr.org/learn/language/lessons/semantic-libraries/), and solve its tasks up to and including the pedestrian light.

📋 **CHECK:** LightCanTurnGreen and PedestriansCanWalk are Passed.

### Semantic Variants

Statechart languages disagree on how the parts of a system step. Open [the state](https://live.semantifyr.org/language#model=H4sIAAAAAAAC_61XW2_bNhR-1684fSnkYFC3VwEGmgZtgWHYhsVYMAx9oGUq0iaTAkknMFr_951DUhIpybfVeUgCnfv3nYv07u4ugTu4B71lTQPaMMOLiikDTb1WTO3BVMwAa7QEzfYaKvmKjzi0qKNBlsBA77XhW7TlbQ5SOBnUgkT47AerL_GX0vDKalOL54yCrvDxPztRmFqirthAjR4LJbV-Zc2_wBSHDTMMXaKELN4lCVtro1hhoGiY1vAgxaa29l8TwJ9e3CrZQq3v0fkLTxc5rKVskkOSOLtHLrRUkE8cvDAFG44YGO1sIF9CieXzxMoV3_CyphrnAngnTtHslOh82ceHID7hPBO-kMIwdK8IQy5M7jQdI7Jtpa7RzrKk_19Czm_GrJpLY7kEzZvS52j_IIhICemgQroI3MzY55F9X-MKfeiwOMVLaoFSya2vK3xs5MzD5x1TGx3g9PePWXb3xSX5HiMUPEbBJj5ki3nstjylkNmAzaKX16IhqxJ7IbWxqG1d0LDowJUVzvo6jL0amQ0QznaA4zWiXnt2PRiu3oF6B39sYHqg0WpA3UMVoFkLFLCmw7lv-IDM3Icn45--ELUCJxcndtRt5CoAyFfsA0zLPklSUcm64CO4A2a8PB3qJJaCqsdUhRz0WtkWwUoXkeJA2QEw0NcRlyFdbseNqbJrhLiy_wSI9yp2T4ZjHHbwGThtW3bL1DpazKNEsox8pItJCSehDwO5YiiUL2scrGIvsvBqmV9sJ9o_pO7iIkYkHWaWSlnWxS_1c2Ugn06R73SXZMdLKKEDpD9Z2TBfScwZouXFoHdrzU03lLHanjeNfL1E81lxLo4oxvzMTiosSWGa5Ep-do6DVdt5D8YjOgJxnGAX-yDHNPv1jHq2nEDTKhRMPbnjHp61Lh23U2HpmZkY09VH04eGMzVZ91MvHYvJ0CQx2Cv5l2fnRtiMaz6OjmuLucycZCX_oP66UV5BtHOJdfQG4_Q7quMbU83EuYla74yRYm6ijBvJR4NHqh-cZHzTZHvJoNCL33fNCQWaib2ST9bzjUC3US6BnOoZ93qruNYE1IkpcWiPLT3S4yGZmseUzLUiJbaSj5aWG4EyqvU4KD16QSP-3H0H5EdOrZDKVI_RWh86xN2r2IAzba7Rb3e6-hA1-UR_JqM8vkidhfs6Oo5cfJ9gGZY3Zt0WEg1XH6Zbg-iAtDI1TzbJbpXoAOs4T1fC2UStWhafGjcX_S7S570EylnQTzGjg04-2XSXAhDvPYrc98nxZp_biFOOsPnf_8lVjaqMev-B4VemG4dfCaQHJlb4yWZvPM5FPyIuWfu9N_m8-_jJA2zvVfCdckFM_sLVB3zbvyrg_Wd4k86HhLdvXcljweJCAGwiv4lm_1TVDf-IrvByXpFY-uZIYt--9Vxcl9bQRRrZoZtyBTFhz9KyvIodivVdUJyIfhaP_wCOFujgJhIAAA) of the lesson [Semantic Variants](https://semantifyr.org/learn/language/lessons/semantic-variants/) in which `System` steps one part at a time. Its init starts every part with `inline for`. Change System so that every part steps in every step, one after the other, and run the verification cases.

📋 **CHECK:** Every verification case is Passed. Why are the lights never green together?

Then open [the final state](https://live.semantifyr.org/language#model=H4sIAAAAAAAC_71Y3W_bNhB_119xfSnsIFC3VwEGmgZpgWHYhsVYUAx9oGXKYiuTAkk7CNr87zt-SCJFObZTY3lIYvHufne_-6L87uoqgyu4AbUlTQNKE03LmkgNDVtJIp9AcHisWVkD3VP82JozUQEB9aQ03aIKbRUw7s_Nx2swtgjK8ZJeAyWoLfG3ZnwDWoCuqUOCFa2EpP4BbXPjyxI_fN1xlEZowtfAtIJSCqUeSfMNCMqviSbGMaavASVrwjd0bZTfZRlZKS0RC8qGKAW3gq-ZNfU9A_zpj1spWmDqBnH2dDYvYCVEkz1nmdO7p1wJCUViYE8krCmypJXTgWIBFWkUzey5pGtaMU6nAbwRJ6h3kne27OPnAN_yk8KXgmuC5qXJBOW6cJIuZ6JthWLas6te55CzmxMr5txYLEDRpvI-2j9IImbHyKDAbB6YmdAvIv0-xiXaUGFwklZUKqik2Pq4wsdaTDzc7Ihcq4Cnf3_J86svoZNK7bb0jpNVQ9eRp-5kZuDygZd5f854Y3jDEoWZxTFl7gBDM4Epezhp6zkk7z1GXtLBxYrJmEOPrEU-UBwa6HNq1RO9UchJQBZusuJcHUWlpnw1efIdv0OpuXTHCrpPLGoNWfapCbLHOB6Qpstr32BB8RQe3ij_-sWUEhe6xknSC5e1UJQXIWoqHNNmcFPavDdnco7wrKSjeghKx5_PBvdMGQXOjmspLIBeKt8is0Eqh5qy_wECfZ8uNusuOoEkRTXmaBsT-j9GdKhKUwcHpdfGvxX7JPrLx-ingHd8ETo-P4GQoC-PhjgJ5xOZTp2hyd3SHje4XXamw-0_QZ_2Imbvq3DZhHP2SF_ZAWovDow7Q_Np4s1ZbmzMDgzOI3PPArlgDJQPawxWk70ovVju1-8Y79Xed412KXuucA8nFKdrVbHyd7apNRTpEPeD1kXbJTg8eSR4v_poz4bxnsXJR9r9MajdSlHd7YRY7Ik2jXg8RXIjqZnYk4JxoicXBSyMQOrkUnxyhoObRWc9aN3ozhPjBFcPD3JIsr-NoJwNJ5C0AiWRD8gt9mN4i-vccdcIWPjMJMrmvouqtw0lMrndpFa6LGZDkcRkL8Vnn50LcTOO-TA7riymPHMnS_G3qa8L-RWgHXOsS2_QTn-hOL4gMMKPddRqp7XgUx2lXUvea7wj9Y2Tja9Uoj2lUcwrz0_1iQGawF6KB2v5QqRblFMoN_GMa72VVClD1Atd4tgea3qmx02SqscpmSpF49hS3Nu0XIiUUayHSenZCwrxt-4NuDiws7mQur6PxvpQIW7xxQqUKH2OfLtT9YeoyBP5CY-KeCN1GnbPvcBcvJ9gEYY3zroNJGquHqYbg2jASOVyOtnm7FKODrSO_XQhHHXUiuXxqnF90c8iddxKIJwH9RRndJApkkl3KgHx3DPIfZ0cLvapiZjmCIv__T9UMhQlpvZviaK-Hf4wJN0SvtxJbnc89kXfIs5Z-_VG8m3G3UdPsN1Xwav5CZjmG60PeKU-C_DmE7yZTUPC27cu5PHB_EQCrCN_8ubpoWYNvUNTuDnPcGz25oBjP370uTjPraGKFGbH7JQzEhPWrBmWZ2XHYP0UFS-gH-XjP3tVGQM3FQAA) where all parts choose their transitions, then move at once, and run its verification cases.

📋 **CHECK:** NeverBothGreen, NorthGreenOnlyWhileEastRed and WalkOnlyWhileEastRed are Failed, and NorthCanTurnGreen and PedestriansCanWalk are Passed. The two states differ only in the classes of the library: why do the requirements fail now?

## Optional Tasks

- Solve the rest of [Semantic Libraries](https://semantifyr.org/learn/language/lessons/semantic-libraries/).
- Build the synchronous composition yourself, as [Semantic Variants](https://semantifyr.org/learn/language/lessons/semantic-variants/) describes.
- Solve the tasks of [Extending the Library](https://semantifyr.org/learn/language/lessons/extending-the-library/).
- In the fixed lift, add a verification case `MotorRunsOnlyWhileMoving`: the motor runs only while the controller is Moving. Check that it is Failed. Is the model wrong, or the requirement?
