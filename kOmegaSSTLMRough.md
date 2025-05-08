# kOmegaSSTLMRough model

The model is a modification of the Langtry's and Menter's transition and turbulence model originally proposed by Dassler and others in

* Dassler, P., Kožulović, D., & Fiala, A. (2010). Modelling of Roughness-Induced Transition Using Local Variables. V European Conference on Computational Fluid Dynamics ECCOMAS CFD, July 2010, 1–17. http://www.aircraft-engines.com/en/technologies/engineering_news/others/Fiala_Modelling_of_roughness-induced_en.pdf

The package contains three variants of the model, see next sections

## `Kozulovic2022` 
The model is based on

* Kožulovič, D., Juchmann, N. A., Führing, A., & Bode, C. (2022, June). Transition Model Extension for Roughness Effects. Proceedings of ASME Turbo Expo 2022. http://asmedigitalcollection.asme.org/GT/proceedings-pdf/GT2022/86113/V10CT32A042/6937172/v10ct32a042-gt2022-83277.pdf

The $F_{Ar}$ term from the paper was replaced by $10 b F_{Ar}$ with $b$ defined as

```math
b = \left(\frac{1}{2}\sin\left(\pi \min\left(\frac{\tilde{Re}_{\thetat} - 97}{155}, \frac{1}{2}\right)\right) + \frac{1}{2}\right)^2
```

## `Langel2017`
## `Langel2017a`

