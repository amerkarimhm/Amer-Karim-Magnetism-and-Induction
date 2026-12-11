# Amer Karim - Magnetism and Induction Calculator

The Thanawiya magnetism chapter as a working page: the force on a current-carrying wire, the force on a
moving charge, the field of a long straight wire, the field inside a solenoid, Faraday's law, motional
emf and an ideal transformer. Every number on the page comes from `lib.js`, the file the test suite
runs.

Built by **Amer Karim**.

- Live page: https://amerkarim114-hab.github.io/Amer-Karim-Magnetism-Calculator/
- Source: https://github.com/amerkarim114-hab/Amer-Karim-Magnetism-Calculator

## The formulas

```
μ₀ = 4π×10⁻⁷ T m/A
F = B I L sin θ            F = q v B sin θ
B = μ₀ I / (2π r)          B = μ₀ (N/L) I
emf = −N dΦ/dt             emf = B L v
Vs/Vp = Ns/Np              Is/Ip = Np/Ns        Vp Ip = Vs Is (ideal)
```

## Worked examples the tests assert

- **Wire of 2 m carrying 4 A in 0.5 T:** **4 N** perpendicular, **2 N** at 30°, **0** along the field.
- **Charge of 1 µC at 100 m/s in 0.5 T:** **5×10⁻⁵ N** perpendicular, half at 30°, and the sign
  follows the charge.
- **Long straight wire, 10 A at 5 cm:** B = μ₀I/2πr, and twice the distance halves the field.
- **Solenoid of 1000 turns over 0.5 m carrying 2 A:** B = μ₀ n I, doubling with the turns.
- **Faraday:** 200 turns with 0.01 Wb changing in 0.5 s gives **−4 V**, and a falling flux reverses
  the sign. Motional: 0.5 T, 1 m, 3 m/s gives **1.5 V**.
- **Transformer 100 → 500 turns at 12 V and 4 A:** 60 V out, 0.8 A out, and **48 W in equals 48 W
  out**.

## What the tests also check

- 200 seeded cases where no angle gives a bigger force than 90° and every angle matches BIL sin θ.
- 200 seeded transformers where the power is conserved and the voltage and current ratios follow the
  turns.
- Refusals: a zero length, radius, turns, time or flux interval, a non-number, and an angle outside 0
  to 180 degrees.

This repo needed no bug fix in the library: the suite passed against the shipped code.

## Tests

```bash
npm test          # node --test, 10 groups
```

## Layout

```
index.html   the page: one panel per topic
lib.js       the library (browser global MagCore, or require in Node)
test/        node:test suite against lib.js
```

## Limits

- The straight-wire and solenoid formulas are the long-wire and ideal-solenoid results.
- Faraday's law is applied to a given flux change, not to a full circuit with self-inductance.
- The transformer is ideal: no losses, no magnetising current.

## License

MIT, Copyright (c) 2026 Amer Karim. See [LICENSE](LICENSE).