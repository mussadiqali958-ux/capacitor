# JULY HT line-loss formulas

The simple demo and the JULY workbook compare the original formula with the installed-bank calculation at the same meter reading. Their default inputs are 260 A, 11 kV, lagging PowerFactor 0.90 and LoadFactor 0.60. The sample counts 300 kVAR at pole 180072 as ON and the 150 kVAR bank at pole 180038 as OFF. Confirm bank status at the time of the meter reading before using field data.

| Output | Original | With Capacitor |
| --- | --- | --- |
| SectionCurrent | `(Demand Factor × CummLoad) ÷ (√3 × BusVoltage)` | `√(Section kW² + adjusted section kVAR²) ÷ (√3 × BusVoltage)` |
| PercentLoading | `[(Demand Factor × CummLoad) ÷ (√3 × BusVoltage)] ÷ capacity × 100` | `SectionCurrent ÷ capacity × 100` |
| VoltDropPercent | `(Demand Factor × CummLoad) × [resistance × PowerFactor + reactance × SIN(ACOS(PowerFactor))] × Len_KM ÷ Wire Factor ÷ 1000` | `[resistance × Section kW + reactance × adjusted section kVAR] × Len_KM ÷ Wire Factor ÷ 1000` |

**Demand Factor** is Total Feeder Demand with Growth divided by the maximum CummLoad. **Section kW** is `Demand Factor × CummLoad × PowerFactor`. The original kVAR term is `Demand Factor × CummLoad × SIN(ACOS(PowerFactor))` for lagging PF. The capacitor calculation adds `(CummLoad ÷ maximum CummLoad) × total bank kVAR ON at meter time` to this original kVAR term and then subtracts the ON bank kVAR at or downstream of the row's ToNode. The ratio is written directly in the formula.

Compute `CummVD` by adding each section's drop to the CummVD at FromNode. Compute `LossKW = 3 × SectionCurrent² × resistance × Len_KM ÷ 1000`. LL is the sum of LossKW. Use BusVoltage in line-to-line kV and per-phase resistance/reactance in ohms per km. Wire Factor equals BusVoltage squared divided by 100 in the original JULY exact-square-root convention.

With zero installed bank kVAR, the existing and updated calculations agree. With the recorded banks applied, the first section reproduces 260 A for the sample. A longer-term study should evaluate losses at different loads and switching states.

The location screen reports one surveyed receiving pole using the sum of resistance × Len_KM × signed section kVAR along its source path. The largest positive result indicates the greatest initial reduction in LL for a small increase in capacitor kVAR. Use the pole as the starting point for sizing and electrical checks.

## Planning references

- USAID Power Distribution Program Planning Guide, sections 4.4–4.4.1, printed pages 38–40. Use feeder modelling or measured load data to study capacitor placement. The half-to-two-thirds rule applies as an initial estimate for uniformly loaded feeders.
- WAPDA Distribution Rehabilitation Guidelines, September 2003, printed page 34. The legacy Loss Factor is 0.3 × LoadFactor + 0.7 × LoadFactor². Fixed and switched banks are evaluated at different load conditions.
- [NEPRA Distribution Planning Code](https://nepra.org.pk/Legislation/6-Codes/6.1%20Distribution%20Code%20%202005/Distribution%20Code%202005.pdf#page=140), Appendix I. The shunt capacitor voltage-rise expression checks the reactance term and voltage units.
