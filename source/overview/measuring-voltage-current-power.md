# Measuring Voltage, Current, and Power

Before you can [display a result on a _Diagram_](/overview/displaying-results), it must be saved to the _Dataset_. This page describes how to choose what gets saved: by labeling nodes, by placing probes, or by reading device currents directly.

```{note}
The variable names and equations on this page are for the ngspice backend, unless stated otherwise.
```

## Choosing a Method

| **To measure...** | **Use** | **Variable in a transient simulation** |
|---|---|---|
| Voltage from a node to ground | Node label, e.g. ``out`` | ``tran.v(out)`` |
| Voltage between any two nodes | _Voltage Probe_, e.g. ``Pr2`` | ``tran.v(pr2)`` |
| Current through a wire | _Current Probe_, e.g. ``Pr1`` | ``tran.i(pr1)`` |
| Current through a device, without a probe | ``savecurrents`` option and a _Nutmeg Equation_ | ``tran.i(i_r2)``, for an equation named ``I_R2`` |
| Power | _Nutmeg Equation_ multiplying voltage by current | ``tran.p_r1``, for an equation named ``P_R1`` |

**In most cases, use node labels for voltages and _Current Probes_ for currents.** Both work without any equations.

The circuit below uses all of these methods.

```{figure} /overview/images/measuring-voltage-current-power.png
---
class: with-border
---

A resistive divider measured with node labels, probes, and equations. Top: ``tran.v(out)`` (blue) and ``tran.v(pr2)`` (red). Middle: ``tran.i(pr1)`` and ``tran.i(i_r2)``, which overlap because R1 and R2 are in series. Bottom: ``tran.p_r2`` (blue) and ``tran.p_r1`` (red).
```

## Measuring Voltage

### Node Labels

Label a wire to save the voltage between that node and ground. Nodes without a label are _not_ saved to the ngspice _Dataset_.

### Voltage Probe

A _Voltage Probe_ saves the voltage at its ``+`` pin minus the voltage at its ``-`` pin. Connect it in _parallel_ with the part of the circuit you want to measure. It is most useful when neither node is grounded, such as across R1 in the example.

With ngspice, the probe adds a 100 MΩ resistance between its pins. This is negligible in most circuits, but may matter at very high-impedance nodes.

## Measuring Current

### Current Probe

Connect a _Current Probe_ in _series_ with the branch you want to measure. Current flowing in the direction of the arrow on its symbol is positive. With ngspice, the probe is a 0 V voltage source, so it does not disturb the circuit.

Both probes can be found under the _probes_ category of the [Components Tab](/overview/interface-overview.md#components-tab).

### Device Currents

ngspice can also report the current through a device without a probe:

1. Place an _.OPTIONS Section_ component (under the _SPICE netlist sections_ category), and add an option named ``savecurrents`` with the value ``1``.
2. Place a [_Nutmeg Equation_](#equations-in-ngspice), and assign the device current to a new variable. For resistor R2, add a variable named ``I_R2`` with the value ``@R2[i]``.
3. Run the simulation, then select ``tran.i(i_r2)`` in your _Diagram_.

The sign depends on the order of the device's pins. If the current has the opposite sign to what you expect, rotate the device by 180 degrees or negate the equation.

```{warning}
Do not use ``savecurrents`` with an AC simulation. ngspice leaves the device current vectors empty, and an equation which refers to one can leave you with an empty _Dataset_. Use a _Current Probe_ instead.
```

## Measuring Power

There is no power probe. Instead, multiply voltage by current in a _Nutmeg Equation_. In equations, the current through a _Current Probe_ named ``Pr1`` is written ``i(VPr1)``, with an additional ``V`` before the name.

The example circuit calculates the power dissipated in each resistor:

```text
P_R1 = v(Pr2)*i(VPr1)
P_R2 = v(out)*@R2[i]
```

The first equation only needs the two probes. The second needs the ``savecurrents`` option described above.

These equations give the _instantaneous_ power in a transient simulation, or the DC power in a DC simulation. They do not give the average power in an AC simulation, where voltages and currents are complex.

```{tip}
ngspice also has a ``@R2[p]`` power parameter, but in a transient simulation it only returns a single value, _not_ a waveform. To graph power over time, multiply voltage by current instead.
```

## Using QucsatorRF

Node labels and both probes also work with QucsatorRF, but the variables are named differently. In a transient simulation, the example variables are ``out.Vt``, ``Pr2.Vt``, and ``Pr1.It``. For calculations, see [Using Equations in QucsatorRF](/overview/equations-and-parameters/equations-params-qucsator). The ``savecurrents`` option and ``@R2[i]`` syntax do not apply to QucsatorRF.
