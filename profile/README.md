# FeFET Voltage Division, Gate Scaling, and Electric Field Enhancement

## (a) Voltage Division Between V_Fe and V_MOS

In a FeFET, the gate stack is electrically equivalent to two capacitors in series: the ferroelectric capacitance C_Fe (here, the CIPS dielectric capacitance) and the MOS capacitance C_MOS (representing the series combination of the h-BN dielectric capacitance and the MoS₂ semiconductor capacitance).

The operating gate voltage V_GS of a FeFET is divided into a MOS voltage drop V_MOS and a ferroelectric voltage drop V_Fe, expressed as:

$$V_{GS} = V_{Fe} \times \left(1 + \frac{C_{Fe}}{C_{MOS}}\right)$$

This equation has a critical physical implication. Rearranging for the voltage dividing ratio:

$$\frac{V_{Fe}}{V_{GS}} = \frac{1}{1 + C_{Fe}/C_{MOS}}$$

When C_Fe ≫ C_MOS, the ratio C_Fe/C_MOS becomes large, the denominator grows, and V_Fe/V_GS shrinks toward zero — meaning that the vast majority of the applied gate voltage drops across the MOS stack and is completely wasted from the perspective of polarization switching. Only a small fraction actually appears across the ferroelectric CIPS layer to drive polarization reversal.

This is why conventional FeFETs require gate voltages far in excess of the intrinsic ferroelectric coercive voltage. All reported FeFETs have large operating voltages limited to larger than 1.5 V, which is far higher than that of state-of-the-art logic ICs (0.7 V). The charge pump circuits that must bridge this gap between the logic supply rail and the memory operating voltage introduce both area overhead and latency penalties.

The voltage efficiency η formalizes this inefficiency:

$$\eta = \frac{\text{Nominal coercive voltage}}{\text{Gate voltage}}$$

Conventionally, the operating voltage applied to the gate must be greater than the coercive voltage to enable the ferroelectric polarization to be flipped. Other FeFET devices have voltage efficiencies of less than 53%, resulting in much higher operating voltages and excess energy loss in a normal FeFET. A device operating at 53% efficiency is wasting nearly half of every applied volt just to overcome the unfavorable capacitive divider — energy that goes into heating the dielectric stack rather than performing any useful switching work.

---

## (b) How Gate Scaling from 50 nm to 1 nm Improves the Voltage Dividing Ratio

Gate length scaling acts on the capacitance ratio C_Fe/C_MOS through a geometric argument. As the gate length L_G decreases, the area of the ferroelectric capacitor under the gate electrode shrinks proportionally. Since C_Fe ∝ ε_CIPS × Area / t_CIPS and C_MOS is dominated by the channel electrostatics (which extend laterally beyond the gate footprint), reducing L_G selectively reduces C_Fe while C_MOS remains comparatively less affected. This progressively drives C_Fe/C_MOS downward, improving V_Fe/V_GS toward unity.

Scaling the ferroelectric gate length is an effective way to reduce C_Fe/C_MOS and thus to improve the voltage dividing ratio (V_Fe/V_GS), thereby reducing the operating voltage of FeFETs, and this trend is also consistent with other previous reports on FeFETs.

The TCAD simulations in Figure 3G of the paper make this progression explicit. When reducing the gate length from 50 to 1 nm, the electric field of CIPS is effectively enhanced (from dark brown line to orange line in Fig. 3G). Each step toward shorter gate length delivers a progressively larger fraction of V_GS across the ferroelectric layer, raising the electric field seen by CIPS and bringing it closer to the coercive field threshold needed for polarization switching.

The Gibbs free energy picture in Figure 3H gives the thermodynamic interpretation of this same scaling trend. When scaling the gate lengths from 50 to 1 nm, with a gate voltage fixed at 0.6 V, the Gibbs free energy landscape of CIPS shows that the CIPS gradually tends to flip, but the Gibbs free energy still maintains two energy minima (yellow lines), which implies that the CIPS does not gain enough energy to overcome the energy barrier. So even with full benefit of the improved capacitive coupling alone, the 1 nm gate operating at 0.6 V sits at the edge of — but does not yet cross — the polarization switching threshold. A second mechanism is needed to push it over, which leads directly to the NEFE correction.

---

## (c) Why the Flat-Plate Model Underestimates Field Enhancement at 1 nm — and the NEFE Factor of 2.6

The flat-plate (parallel-plate) capacitor model treats the gate electrode as a uniform planar conductor of area A = L_G × W. The electric field inside the ferroelectric is then simply:

$$\tilde{E}_{Fe} = \frac{V_{Fe}}{t_{CIPS}}$$

This model is appropriate when the lateral dimensions of the gate are much larger than the dielectric thickness, so fringing fields are negligible and the field is purely vertical and spatially uniform. However, when the gate electrode shrinks to 1 nm in diameter — comparable to or smaller than the CIPS layer thickness of 6–47 nm — this assumption breaks down entirely.

This first-order flat plate capacitor model is oversimplified to treat the actual ferroelectric capacitance of nanogate, and the calculated electric field around the 1 nm nanogate is underestimated, appearing not to exceed the coercive field value of CIPS.

The physical reason is that a 1 nm cylindrical SWCNT electrode acts as a nanotip rather than a plate. Electric field lines from a nanotip converge radially toward the tip, concentrating the field in a small volume of the surrounding dielectric. This is the same principle exploited in vacuum field-emission devices, where CNT cathodes create enormous local fields at their tips. The nanotip field enhancement mechanism is introduced in the FeFETs, and a metallic single-walled carbon nanotube (m-SWCNT) is used as the gate electrode to enhance the electric field around the nanogate and to reduce the operating voltage.

The NEFE (Nanotip-Induced Electric Field Enhancement) factor was measured experimentally through a dedicated two-terminal ferroelectric tunnel junction (FTJ) comparison. A typical CNT-nanotip FTJ can be switched from the on state to the off state by applying a smaller operation voltage, which is 2.6-fold lower than that of normal FTJ. This is consistent with TCAD theoretical calculations, confirming the electric field enhancement effect of the 1-nm SWCNT electrode.

Analytically, the nanotip field for a cylindrical geometry scales as:

$$\tilde{E} \propto \frac{t_{CIPS}}{r_{CNT}} \times \frac{1}{\ln(t_{CIPS}/r_{CNT})} \times \tilde{E}_0$$

where r_CNT is the nanotube radius (~0.5 nm). This logarithmic suppression of the denominator means the enhancement is large but finite — the 2.6× factor is the experimentally and theoretically validated result for the specific geometry of a 1 nm SWCNT on 14 nm CIPS.

A more reasonably evaluated electric field (red line in Fig. 3G) in the CIPS layer is corrected with the enhancement factor (e.g., 2.6) of the nanogate, which exceeds the intrinsic coercive field within a certain CIPS thickness range (from 6 to 47 nm). This demonstrates that nanogate can reduce the operation voltage of FeFETs to below 0.6 V, which is consistent with experimental results and TCAD simulation results.

Thermodynamically, applying the NEFE correction transforms the Gibbs free energy landscape qualitatively: By considering the nanogate-induced electric field enhancement, the electric field can be further enhanced to surpass the critical coercive field, and the Gibbs free energy landscape evolves into having one energy minimum (red line), which proves that the ultralow 0.6-V gate voltage can provide enough energy to overcome the energy barrier of polarization flip.

The two boosters therefore work in sequence: capacitive coupling improvement from gate scaling pushes voltage efficiency close to 100%, and then NEFE pushes it past the 100% limit. The voltage efficiency of the nanogate FeFETs reaches as high as 125% and is the highest among all reported FeFETs. Strong Fe-to-MOS capacitance coupling pushes the voltage efficiency close to 100% in the first stage, and then, the nanogate electric field focusing effect further promotes the voltage efficiency exceeding the 100% limit and even reaching 125%.

---

## (d) How the MFMIS Structure and Graphene Floating Gate Stabilize Polarization

A standard MIS (metal-insulator-semiconductor) FeFET places the ferroelectric in direct contact with the semiconductor channel. This creates a serious problem: the bound polarization charge at the ferroelectric/semiconductor interface generates a depolarization field — an internal electric field that opposes the remnant polarization. If this depolarization field is large enough, it can cause spontaneous back-switching of the polarization over time, causing the device to lose its stored state and degrading retention.

The MFMIS structure inserts a metallic intermediate layer — here, multilayer graphene — between the ferroelectric CIPS and the dielectric h-BN/MoS₂ stack. The choice of an MFMIS structure with CNT-gate, CIPS, Gr, h-BN, and MoS₂ can effectively reduce the depolarization field and stabilize the polarization charge of CIPS, resulting in better and more stable device performance for nanogate FeFETs.

The graphene floating gate accomplishes this through two coupled mechanisms. First, as a metallic conductor, the graphene layer screens the polarization-bound charge: free carriers in the graphene redistribute to compensate the surface charge at the CIPS/Gr interface, reducing the net depolarization field inside the CIPS layer. This is analogous to the metal electrode in a standard metal-ferroelectric-metal capacitor, where screening by the metal electrodes stabilizes the polarization far better than a direct ferroelectric/semiconductor contact.

Second, the Gr layer plays a role in averaging the nonuniformity of potential due to the domain distribution in the ferroelectric layer. The ferroelectric polarization in CIPS is not perfectly uniform — it exists as a mosaic of domains with different orientations. A direct contact between this non-uniform polarization surface and the semiconductor channel would create a spatially varying electrostatic potential along the channel, degrading subthreshold swing and creating anomalous hysteresis from charge trapping rather than true ferroelectric switching. The metallic graphene layer, having uniform equipotential everywhere along its plane, effectively integrates this non-uniform polarization pattern into a single mean-field voltage that it applies uniformly to the channel beneath it. This enables the 1D Landau-Khalatnikov formalism to be applied analytically to a device that in reality has a quasi-1D nanotube gate — a major simplification that is only justified because of the graphene layer's potential-averaging action.

The practical consequence is excellent long-term memory stability: with 70 nm CIPS, the nanogate FeFETs exhibit excellent nonvolatile memory characteristics: a high current on/off ratio above 2 × 10⁶, a large MW of 2.8 V, and long data retention time and high endurance. The channel current of on and off states shows negligible degradation, and the current on/off ratio remains above 8 × 10⁵ after more than 10⁴ s of retention time. This stability is a direct result of the depolarization field suppression provided by the MFMIS architecture.
