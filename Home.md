## What is the DEHP-ECOSIMPRO

The DEHP-ECOSIMPRO is a WPF C# application.
The DEHP-ECOSIMPRO is the RHEA Group data adapter for sharing data between the software [EcosimPro](https://www.ecosimpro.com/) and an [ECSS-E-TM-10-25A](#ecss-e-tm-10-25a) data source. 

The EcosimPro adapter is a stand-alone application. It provides a way to exchange data between an ECSS-E-TM-10-25 hub data source and an OPC-UA server built from EcosimPro software. 
By means of providing connection to an OPC-UA server, the EcosimPro adapter allows the user to run or reset the experiment, which lives in the OPC-UA server and reading data updates on the fly as the variables affected by the experiment server change. 

The adapter is capable of writing values that have been selected from a value set from the hub model to any OPC-UA variable that has write access. 

Since the experiment generates time tagged values for its variable, the adapter keeps track of them, and allows to transfer the whole set or a selection to a hub Parameter of type SampledFunctionParameterType. 

Between the setting up of the mapping and the transfer, the adapter provides a preview of mapped things by Highlighting changes in the relevant data trees and displaying representation of things that have been mapped. It is also possible to filter the preview by selection. 

The adapter keeps track of the mapping and saves in the ExternalIdentifierMap of the open Iteration. 

The EcosimPro Adapter eases the way engineer will use EcosimPro and COMET®, by providing easy data exchange and by allowing the run of experiment. 


### ECSS-E-TM-10-25A

The DEHP-ECOSIMPRO Makes use of the [DEHP Common library](https://github.com/RHEAGROUP/DEH-Common) which is it self an implementation of the [COMET SDK Community Edition](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition) which extends the [ECSS-E-TM-10-25A](https://ecss.nl/hbstms/ecss-e-tm-10-25a-engineering-design-model-data-exchange-cdf-20-october-2010/), including [ECSS E TM 10 25A Annex A](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/wiki/ECSS-E-TM-10-25A-Annex-A) and [Annex C](https://github.com/RHEAGROUP/COMET-SDK-Community-Edition/wiki/Annex-C). ECSS-E-TM-10-25A is a Technical Memorandum under the E-10 System engineering branch in the [[ECSS|http://ecss.nl/]] series of standards, handbooks and technical memoranda. ECSS-E-TM-10-25 facilitates and promotes common data definitions and exchange among organisations, which are interested to collaborate on concurrent design, sharing analysis and design outputs and related reviews. This comprises a system decomposition up to equipment level and related standard lists of parameters and disciplines. Further it provides the starting point of the space system life cycle defining the parameter sets required to cover all project phases, although the present Technical Memorandum only addresses Phases 0, A and B1.

### License

The DEHP-ECOSIMPRO application is provided to the community under the [GNU General Public License](https://github.com/RHEAGROUP/DEH-ECOSIMPRO/blob/master/LICENSE).

## Documentation

[[Documentation]]

## Contributing

* [[CLA|Contributing and Licensing]]
* [How to contribute](https://github.com/RHEAGROUP/DEH-ECOSIMPRO/blob/master/.github/CONTRIBUTING.md)

## Other Links

* [[RHEA Group|https://www.rheagroup.com/services-solutions/system-engineering/concurrent-design/]]
* [[ECSS-E-TM-10-25 on Wikipedia|https://en.wikipedia.org/wiki/ECSS-E-TM-10-25A]]
