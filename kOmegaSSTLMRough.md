# kOmegaSSTLMRough model

The model is a modification of the Langtry's and Menter's transition and turbulence model originally proposed by Dassler and others in

* Dassler, P., Kožulović, D., & Fiala, A. (2010). Modelling of Roughness-Induced Transition Using Local Variables. V European Conference on Computational Fluid Dynamics ECCOMAS CFD, July 2010, 1–17. http://www.aircraft-engines.com/en/technologies/engineering_news/others/Fiala_Modelling_of_roughness-induced_en.pdf

The package contains three variants of the model, see next sections

## `Kozulovic2022` 
The model is based on

* Kožulovič, D., Juchmann, N. A., Führing, A., & Bode, C. (2022, June). Transition Model Extension for Roughness Effects. Proceedings of ASME Turbo Expo 2022. http://asmedigitalcollection.asme.org/GT/proceedings-pdf/GT2022/86113/V10CT32A042/6937172/v10ct32a042-gt2022-83277.pdf

The $F_{Ar}$ term from the paper was replaced by $10 b F_{Ar}$ with $b$ defined as

```math
b = \left(\frac{1}{2}\sin\left(\pi \min\left(\frac{\tilde{Re}_{\theta t} - 97}{155}, \frac{1}{2}\right)\right) + \frac{1}{2}\right)^2
```

The model is activated by setting `roughnessModel` to `Kozulovic2022` inside the `constant/turbulenceProperties`.

Note that the boundary condition for `Ar` at the wall is the `roughnessAmplification`. For `omega` one should use `omegaWilcoxRoughWallFunction`.

Note: this model is still highly experimental and you should prefer one of the Langel's models.

## `Langel2017`
The model is based on 

* Langel, C. M., Chow, R., Dam, C. P. van, & Maniaci, D. C. (2017). RANS Based Methodology for Predicting the Influence of Leading Edge Erosion on Airfoil Performance (Issue October). https://doi.org/10.2172/1404827

Note that the function $b$ was modified by adding $min$ into the argument of $sin$ (see above). 

The model is activated by setting `roughnessModel` to `Langel2017` inside the `constant/turbulenceProperties`.

Note that the boundary condition for `Ar` at the wall is the `roughnessAmplificationLangel`. For `omega` one should use `omegaWilcoxRoughWallFunction`.

## `Langel2017a`
The model is based on

* Langel, C. M., Chow, R., van Dam, C. P., & Maniaci, D. C. (2017). A Transport Equation Approach to Modeling the Influence o f Surface Roughness on Boundary Layer Transition. https://energy.sandia.gov/wp-content/uploads/2017/10/LEE_Langel1_SAND2017-10670.pdf

Note that the function $b$ was modified by adding $min$ into the argument of $sin$ (see above). 

The model is activated by setting `roughnessModel` to `Langel2017a` inside the `constant/turbulenceProperties`.

Note that the boundary condition for `Ar` at the wall is the `roughnessAmplification`. For `omega` one should use `omegaWilcoxRoughWallFunction`.
