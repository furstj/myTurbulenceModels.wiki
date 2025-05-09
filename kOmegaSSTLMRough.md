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

> [!WARNING]
> This model is still highly experimental and you should prefer one of the Langel's models.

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

# Validation

## Feindt's rough flat plate flow

The validation has been performed for the case of transitional flows over a flat plate according to

* Feindt, E. G. (1957). Untersuchungen über die Abhängigkeit des Umschlages laminar- turbulent von der Oberflächenrauhigkeit und der Druckverteilung. Technische Hochschule Carolo-Wilhelmina zu Braunschweig,

> [!NOTE]
> The original report was not available and the experimental data were digitized from Langel's reports.

Four different cases were assumed:

* ZPG1 - case with zero pressure gradient
* APG2 - case with adverse pressure gradient $dp/dx = 0.4 q_1/L$
* APG3 - case with adverse pressure gradient $dp/dx = 0.8 q_1/L$
* APG3 - case with favorable pressure gradient $dp/dx = -0.4 q_1/L$

where $q_1 = 0.5 U_1^2$. 

The problem was solved with $U_1 = 20 m/s$, $L = 1m$ and viscosity $\nu = 1.5\cdot10^{-5} m^2/s$. The domain begins at $x=-0.005 m$ and ends at $x = 1.2 m$. The height of the domain at the inlet is $0.1495$. The shape of the upper wall is modified from $x=0$ to $x=1 m$ in order to match given pressure gradient.

| Case | ITU (%) | $\nu_t/\nu$ |
|------|---------|-------------|
| ZPG1 | 1.14    | 200         |
| APG1 | 1.20    | 200         |
| APG3 | 1.30    | 200         |
| FPG4 | 1.25    | 200         |

Position of the transition was evaluated as the point of minimal wall shear stress.

### Results for `Kozulovic2022` model

| ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Kozulovic2022/results/cf_ZPG1.png "ZPG1") | ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Kozulovic2022/results/cf_APG2.png "APG2") |
|:--:|:--:|
| ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Kozulovic2022/results/cf_APG3.png "APG3") | ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Kozulovic2022/results/cf_FPG4.png "FPG4") |
| $c_f$ for ZPG1 (top) and APG3 (down) | $c_f$ for APG2 (top) and FPG4 (down)|

| ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Kozulovic2022/results/Rext_ZPG1.png "ZPG1") | ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Kozulovic2022/results/Rext_APG2.png "APG2") |
|:--:|:--:|
| ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Kozulovic2022/results/Rext_APG3.png "APG3") | ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Kozulovic2022/results/Rext_FPG4.png "FPG4") |
| Transition position for ZPG1 (top) and APG3 (down) | Transition position for APG2 (top) and FPG4 (down)|

### Results for `Langel2017a` model

| ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Langel2017a/results/cf_ZPG1.png "ZPG1") | ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Langel2017a/results/cf_APG2.png "APG2") |
|:--:|:--:|
| ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Langel2017a/results/cf_APG3.png "APG3") | ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Langel2017a/results/cf_FPG4.png "FPG4") |
| $c_f$ for ZPG1 (top) and APG3 (down) | $c_f$ for APG2 (top) and FPG4 (down)|

| ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Langel2017a/results/Rext_ZPG1.png "ZPG1") | ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Langel2017a/results/Rext_APG2.png "APG2") |
|:--:|:--:|
| ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Langel2017a/results/Rext_APG3.png "APG3") | ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Langel2017a/results/Rext_FPG4.png "FPG4") |
| Transition position for ZPG1 (top) and APG3 (down) | Transition position for APG2 (top) and FPG4 (down)|

### Results for `Langel2017` model

| ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Langel2017/results/cf_ZPG1.png "ZPG1") | ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Langel2017/results/cf_APG2.png "APG2") |
|:--:|:--:|
| ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Langel2017/results/cf_APG3.png "APG3") | ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Langel2017/results/cf_FPG4.png "FPG4") |
| $c_f$ for ZPG1 (top) and APG3 (down) | $c_f$ for APG2 (top) and FPG4 (down)|

| ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Langel2017/results/Rext_ZPG1.png "ZPG1") | ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Langel2017/results/Rext_APG2.png "APG2") |
|:--:|:--:|
| ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Langel2017/results/Rext_APG3.png "APG3") | ![](https://github.com/furstj/myTurbulenceModels/blob/main/testCases/Feindt/kOmegaSSTLMRough.Langel2017/results/Rext_FPG4.png "FPG4") |
| Transition position for ZPG1 (top) and APG3 (down) | Transition position for APG2 (top) and FPG4 (down)|

